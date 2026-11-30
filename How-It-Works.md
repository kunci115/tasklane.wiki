# How It Works

This page follows one issue from the moment tasklane sees it to the merge: every step, every ticket state, who may move a ticket from one state to the next, and what limits keep the loop finite. It is written from the code (`crates/tasklane-core/src/state.rs` and the orchestrator steps), which is newer than the design notes in places; where they differ, this page follows the code.

## The principles

1. **The ticket source stays the source of truth** for the issue. tasklane keeps what the source cannot: the queue, approvals, audit log and registry.
2. **Agents think, tasklane acts.** Agents produce text and diffs inside a sandbox. Only tasklane pushes, opens pull requests and merges, with short-lived tokens limited to one repository.
3. **People approve, never time.** No state advances because a timer ran out. A timer can only close a ticket as not done (stale).
4. **Every step can be resumed.** State is written before work starts; a crashed worker's job is picked up again.
5. **The level is computed, not asked.** Fixed rules set the risk; a model may raise it, never lower it.

## The sequence, step by step

### 1. Intake

The ticket source's webhook (`POST /api/v1/webhook/source`) is the fast path; a poll every `TASKLANE_SYNC_SECS` (default 60) is the backstop. The loop that polls runs in one process only (the leader). For each repository that is not in `watch` mode:

- A new **open issue** becomes a ticket in state `new` with a `triage` job. Pull requests and closed issues are skipped. The first poll only sets a baseline, so old issues are not imported on their own (use **Import open issues**).
- At most 25 triage jobs wait at once. More issues are held and picked up as the queue drains, so a flood of issues cannot queue unlimited model runs.
- If another tasklane install owns the repository (see [Operations](Operations)), the issue is skipped.

Tickets also arrive by other routes, each of which makes an issue on the source first: **Ask the AI** (**Create the issue**), a Telegram `/task`, the report button of an app, a signed alert, or a developer's AI tool over MCP. Those from an alert, an app or an AI tool always wait for a person to approve the plan.

### 2. Duplicate check

Before any model run, tasklane compares the new title with earlier tickets of the same repository by plain word overlap. A close match moves the ticket to `duplicate_proposed` and comments "This looks like a duplicate of #N". A person answers on the ticket page: **Yes, close it as a duplicate** or **No, handle it as a new ticket** (never proposed again). With `TASKLANE_DUPLICATE_MODEL=1` a model may also suggest a duplicate among the 30 most recent tickets; it can only name one of them, and a person still decides.

### 3. Triage

A **read-only** agent reads the issue and a read-only checkout of the base branch, and answers with a risk level, a plan and optional questions. It has no shell and no network. The text of the issue and of comments is passed inside delimited blocks that the rules call data; a stranger's comment is marked untrusted.

- If the agent has **questions**, the ticket goes to `needs_info` and tasklane comments them on the issue. A person's reply on the issue (or the answer box on the ticket page) puts it back to `new` for another triage. Nobody answers for 14 days: closed as stale.
- Otherwise tasklane works out the level (below), the priority and the dependencies, and moves the ticket on.

### 4. The level and the gate

The final **level** is the highest of: the fixed text rules on the title and body, the floor a security alert gives, and the model's suggestion. The ticket then goes to one of two places:

| Ticket goes to | When |
|---|---|
| `awaiting_approval` ("Needs you") | The repository is in `triage` mode; or the repository's `.tasklane.yml` says `always_ask: true`; or the ticket came from an alert, an app's report or an AI tool; or the repository ticked **Ask a person about risky tickets** and the level is 2 or 3 or the author is not a collaborator |
| `queued`, with a `develop` job | Everything else: a `full` repository with nothing ticked, whatever the level |

[Autonomy and Approvals](Autonomy-and-Approvals) has the full table.

### 5. Approval

On **Approve**, the stored plan hash must equal the hash the person was shown, and the person's role must allow the level (owner: any; team approver: up to L2). Otherwise the answer is "the plan changed since this approval was requested". On success the ticket becomes `queued` and the job that resumes the work is enqueued. **Reject** closes the ticket (`closed_rejected`). A person closing the issue on the source ends any live ticket that is not yet merged.

### 6. Admission

A `develop` job does not start (it is put back and tried again later, and **no attempt is used**) while any of these holds:

| Condition | Setting |
|---|---|
| The ticket waits for other tickets (`blocked by #12`) that are not merged yet | the issue text; see [Tickets and Pull Requests](Tickets-and-Pull-Requests) |
| As many development runs are going as allowed | `TASKLANE_MAX_DEV`, default 1 |
| The host has less available memory or free disk than the floor | `TASKLANE_MIN_FREE_MEM_MB` (default 8192) and `TASKLANE_MIN_FREE_DISK_GB` (default 20); 0 turns a check off |
| That many pull requests already wait for CI | `TASKLANE_MAX_IN_CI`, default 5 |
| The disk cleaner is at its hard watermark | `TASKLANE_GC_HARD_GB`, default 50 GB |

The queue hands out the highest priority first; every 12 hours of waiting adds a point (up to 20), so nothing starves.

### 7. Develop

The ticket moves to `developing` and the attempt counter goes up (the limit is 3). Before the agent runs:

- The ticket text, comments and what people asked for on the pull request are scored again by the fixed text rules. If that raises the level above what was approved, the ticket goes back to `awaiting_approval` ("The ticket text changed since it was approved..."). This applies unless the repository runs hands-off.
- A branch is chosen (`tasklane/<ticket id>` or the repository's **Branch name pattern**) and a throwaway git worktree is cut from the target branch.
- If a pull request no longer merges cleanly, the base branch is merged into the branch first; a clean merge needs no agent, and conflicts are left in the files for the developer to resolve.
- If a person pushed to the branch since, their commit is the work now and the agent is not run for it.

The developer agent edits files in the worktree, inside the Docker sandbox, and can run only `git status`, `git diff`, `git log`, `chmod +x` or `chmod -x`, and one test command an owner set. It cannot commit, push or reach the network. tasklane commits what it did. If it changed nothing, the ticket fails at once with "Nothing to change", and the page offers **It is done: close the issue**.

### 8. Re-check the real diff

The state `rescoring` ("Checking the change") scores the actual diff with the same fixed rules. A diff that touches a **protected path**, has more than **800 changed lines**, or is larger than **200,000 bytes** needs a person: the level becomes at least 2 and the ticket returns to `awaiting_approval`, now bound to the hash of that exact diff. A repository can lower the line limit in `.tasklane.yml` but never raise it. In a hands-off `full` repository this check is recorded but does not stop anything.

### 9. Pull request

tasklane asks the ticket source for a token limited to this one repository, pushes the branch, and opens the pull request (title ends with `(#N)`). A pull request from an earlier branch that is being replaced is closed with a note.

### 10. Review, before CI

The reviewer agent runs first, so a change it sends back does not wait for a slow CI run on code that is about to change.

1. If the branch fell behind its base, the base is merged into it (only when that is clean and nobody else worked on the branch).
2. The diff is scored again; a diff that needs a person and was not approved as this exact diff returns to `awaiting_approval`.
3. The reviewer reads the diff and a read-only checkout of the head under review. It may hold the change back for **seven reasons only**: `ticket_mismatch`, `bug`, `security`, `missing_tests`, `breaks_existing`, `repo_rules`, `performance`, and only in the lines the change adds or edits. Everything else (style, names, another design, extra scope) is a note on the issue.
4. **Approve** moves the ticket to `ci_running` and records the reviewed commit. **Changes** sends it back to the developer with only the blocking findings.

The loop always ends: the work can be sent back **twice**; in round two the reviewer checks what it asked for and bugs only; the third review cannot send the work back for anything except `bug`, `security` or `ticket_mismatch`, which stops the ticket as `failed` for a person. Setting up the reviewer's rules per repository is in [Repositories and Settings](Repositories-and-Settings).

### 11. CI

tasklane looks at the pull request's checks every 30 seconds. Pending means wait (no attempt is used), up to `TASKLANE_CI_TIMEOUT_SECS` (default 3600), then the ticket fails. A pull request with **no checks at all** counts as pending unless `TASKLANE_ALLOW_NO_CHECKS=1` or the source says the repository has no CI workflow at all (then the history says "No CI in this repository: nothing ran the tests"). A **red** CI sends the work back to the developer with what the failed checks said (the first red run), and the second red run fails the ticket. A **green** run records the commit that passed.

### 12. Merge

The merge job refuses unless the head is **both** the commit the reviewer approved **and** the commit CI passed. It asks the source to merge with the expected head; the source merges only if the head is unchanged and its own branch rules pass.

| Answer | What tasklane does |
|---|---|
| Merged | State `merged`; the audit log records the merge commit |
| Conflict | The base is merged into the branch and the developer resolves it, then review and CI run again. Two tries, then a person |
| Head moved or checks failing | Back to `ci_running`; a new head is reviewed first. Once three refusals are recorded, the next one fails the ticket |
| Merge queue | Fails with a clear message: tasklane does not drive GitHub's merge queue yet |

### 13. After the merge

The ticket stays `merged` until the change is in the repository's default branch. If pull requests go to the default branch, the issue is closed with a note at the next sync pass. If they go to another branch such as `dev`, the issue stays open and tasklane closes it once the merged commit is part of the default branch (a squash merge of `dev` hides the commit; close those issues by hand). If the developer ended its summary with a `REMAINING:` line, the issue stays open and the ticket shows "Merged, not finished" until a person presses **It is done: close the issue**. Ten minutes after a ticket ends, its pull request is closed if still open and its branch removed, only when tasklane made them and nobody pushed to them. tasklane never makes release tags and never deploys.

## The ticket states

| State | Console label | Meaning |
|---|---|---|
| `new` | New | Seen, no run yet |
| `needs_info` | Waiting for the reporter | Triage asked a question |
| `duplicate_proposed` | Possible duplicate | A person must confirm |
| `triaged` | Planned | Plan and level computed (moves on in the same step) |
| `awaiting_approval` | Needs you | Waiting for a person with the right role |
| `queued` | Queued | Approved or hands-off, waiting for a worker and for admission |
| `developing` | Developing | The developer agent is working |
| `rescoring` | Checking the change | The real diff is being scored |
| `pr_open` | Pull request opened | Branch pushed (moves on in the same step) |
| `reviewing` | In review | The reviewer is reading |
| `ci_running` | CI running | Waiting for the checks |
| `merge_ready` | Ready to merge | Reviewed and green, waiting for the merge job |
| `merged` | Merged (or "Merged, not finished") | Merged into the target branch |
| `failed` | Failed | Retries used up or a step cannot continue; a person decides |
| `stopped` | Stopped | Defined in the state machine; nothing in this release moves a ticket here |
| `closed_done`, `closed_rejected`, `closed_duplicate`, `closed_stale` | Closed: done, Closed by a person, Closed: duplicate, Closed: nobody answered | Terminal |

```mermaid
stateDiagram-v2
    state "new" as new
    state "needs_info" as needs_info
    state "duplicate_proposed" as dup
    state "awaiting_approval (Needs you)" as await
    state "queued" as queued
    state "developing" as developing
    state "rescoring" as rescoring
    state "reviewing" as reviewing
    state "ci_running" as ci
    state "merge_ready" as ready
    state "merged" as merged
    state "failed" as failed
    state "closed_stale" as stale
    state "closed_duplicate" as closed_dup
    state "closed_rejected" as rejected
    state "closed_done" as done
    [*] --> new
    new --> needs_info
    needs_info --> new
    needs_info --> stale
    new --> dup
    dup --> closed_dup
    dup --> new
    new --> await
    new --> queued
    await --> queued
    await --> rejected
    await --> stale
    queued --> developing
    developing --> rescoring
    rescoring --> await
    rescoring --> reviewing
    reviewing --> ci
    reviewing --> developing
    reviewing --> await
    ci --> ready
    ci --> developing
    ready --> merged
    merged --> done
    developing --> failed
    ci --> failed
    failed --> queued
    failed --> rejected
```

*The diagram merges `triaged` (a moment inside triage) and `pr_open` (a moment inside the pull request step) into the arrows around them. A person closing the issue sends any live ticket that is not merged to `closed_rejected`, and the orchestrator may move any live ticket to `failed`.*

### Who may move a ticket

The state machine names the actor of every edge, and a test fails if a timer can do anything except close as stale.

| Actor | May |
|---|---|
| **Orchestrator** | Triage results, admission, develop, CI results, reviewer results, `failed` for any live ticket whose retries ran out |
| **Runner** (pull request and merge steps) | `rescoring` to `pr_open`, `pr_open` to `reviewing`, `merge_ready` to `merged`, a moved head back to CI |
| **Approver** (a person with a role) | `awaiting_approval` to `queued` or closed; a duplicate answer; `failed` to `queued` (**Try again**) or closed; `merged` to `closed_done`; closing the issue ends any live unmerged ticket |
| **Reporter** | `needs_info` back to `new` by answering |
| **Timer** | Only `needs_info` or `awaiting_approval` to `closed_stale` (14 and 30 days). **Never an approval** |

## Retries and budgets

| Limit | Default | When it is used up |
|---|---|---|
| Development attempts per ticket | 3 | `failed`: "development was tried 3 times without a mergeable result" |
| Red CI runs per ticket | 2 (a green run clears the count) | `failed` with the failed check names |
| Reviewer rounds per ticket | 2 sent back (counted again after **Try again**) | The next review can stop the ticket only for a bug, a security problem or a ticket mismatch |
| Merge refusals (head moved, checks failing) | 3 recorded | The next refusal makes it `failed` |
| Merge conflicts | 2 tries | `failed` |
| Job attempts after a plug-in error | 3, with a wait of 10 s doubling up to 1 hour | `failed`: "the worker died or hung on every attempt" or the error |
| Model tokens per ticket | `TASKLANE_MAX_TOKENS_PER_TICKET`, 3,000,000 | `failed` before the next model run |
| One development run | `TASKLANE_DEV_TIMEOUT_SECS`, 1800 s (60 to 86,400) | The run is stopped and counts as an attempt |
| Pending CI | `TASKLANE_CI_TIMEOUT_SECS`, 3600 s | `failed` |
| Waiting for the reporter / for an approval | 14 / 30 days | `closed_stale` |

A person pressing **Try again** resets the attempt, CI and reviewer counters and gives the ticket a fresh token budget. A retry never skips review: only a commit a reviewer approved can go straight to the merge. A failed ticket is also watched: if a person merged its pull request, the ticket is done; if a person pushed a fix and every check of that head is green, a ticket that failed on CI goes back to work (`TASKLANE_AUTO_RESUME=off` turns that off).

## What never happens

- tasklane never deploys, tags or touches production. The **Release to production** button on a merged ticket only presses the repository's own promote workflow, and only when an owner set one.
- An agent never pushes, merges, or holds a credential for the ticket source.
- A timer, a comment or free text never approves.
- A commit that was not both reviewed and green never merges.
- A pull request from a fork or from someone without a role is never merged from the console.

## See also

- [Autonomy and Approvals](Autonomy-and-Approvals) for who has to approve what
- [Tickets and Pull Requests](Tickets-and-Pull-Requests) for the same flow from a person's side
- [Architecture](Architecture) for the queue and the process model

Source of truth in the repository: [docs/design/01-flow-and-state-machine.md](https://github.com/kunci115/tasklane/blob/main/docs/design/01-flow-and-state-machine.md) (draft: it still shows CI before review), [crates/tasklane-core/src/state.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/state.rs), [crates/tasklane-orchestrator/src/steps/](https://github.com/kunci115/tasklane/tree/main/crates/tasklane-orchestrator/src/steps), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md).
