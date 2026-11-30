# Tickets and Pull Requests

This page covers working with tickets as a person: what you see on the issue and in the console, how priority and dependencies are decided, how to talk to a running agent, what to do when a ticket stops, how duplicates and imported issues are handled, and how the **Pull requests** page reviews and merges pull requests that tasklane did not open. For the machine's side of the same flow, see [How It Works](How-It-Works).

## What you see on the issue

Everyone who watches an issue is emailed for every comment tasklane writes, so tasklane writes few. Each ticket has **one status comment**, written when tasklane takes the ticket on and then **edited in place** as it moves: where it is now ("waiting for CI on pull request #4"), the plan, and the last twelve steps. An edit notifies nobody.

A **new** comment is written only when a person is needed or the work ends:

- approval of the plan or of the exact change;
- a duplicate to confirm;
- a question for the reporter;
- a reviewer who wants a person to decide;
- a stop ("needs a person", with the reason left in the console because the issue may be public);
- the merge.

So a ticket that goes all the way says two things on the issue, however many steps and retries it took; one that needs a person says one more. A comment you delete is written again; a ticket source whose plug-in cannot edit comments keeps the first text and never falls back to a comment per step. Text that came from an issue or a model never mentions a person by `@name`: every `@` is followed by a zero-width space, so a status can never notify anyone.

## Working a ticket in the console

| You want to | Do this |
|---|---|
| See what needs you | **Overview**, **Needs you**, or **Tickets**, tab **Needs you** |
| Approve or reject a plan or an exact change | The **Your decision** card on the ticket page: **Approve** or **Reject** (rejecting closes the ticket). Within your role |
| Answer a question the agent asked | The card **Answer the agent's question** at the top of the ticket page (it appears by itself), or reply on the issue. **Send the answers** puts the answer on the issue and the agent plans again at once |
| Give the agent a hint | **Message to the agent** (see below) |
| Change the order | **Order in the queue** (owners and team approvers) |
| Put a failed ticket back to work | **Try again**, or **Close it** |
| Close an issue whose work already exists | **It is done: close the issue** |
| See what the agent is doing | **Live agent log** on the ticket page, or the Office view of the live map |

### Priority and what goes first

Every ticket has a priority from 0 to 100 (normal is 50), worked out at triage by plain rules on the labels and the title, never by the model. A word counts only as a whole word:

| Words in a label or the title | Points |
|---|---|
| `urgent`, `critical`, `p0`, `blocker`, `outage`, `hotfix`, `sev1` | +40 |
| `high`, `p1`, `important`, `security` | +20 |
| `bug`, `defect`, `regression` | +10 |
| `low`, `p3`, `minor`, `nice to have` | -20 |
| A ticket made from a security alert | +30 |

Words that push equally hard count once ("p0" and "critical" are one signal). The result is clamped to 0 to 100. The ticket page shows the number and where it came from in **Order in the queue**, where an owner or team approver can **Set** another number or go **Back to the rules**. The job queue always hands out the highest priority first, so an urgent issue that arrives later goes ahead of older ones; a run that has already started is never interrupted. Every 12 hours of waiting counts as one extra point (up to 20), so a low-priority ticket is never left forever.

### Tickets that wait for other tickets

If the title or body of an issue says one of these phrases followed by one or more issue numbers, the ticket does not start **development** until those tickets of the same repository are merged (it is still triaged and can still be approved):

```text
blocked by #12 · blocked on #12 · depends on #12 · depend on #12 · waiting for #12 · requires #12 · needs #12 · after #12
menunggu #12 · setelah #12 · bergantung pada #12
```

Several numbers may follow (`#12, #13 and #14`), and a word that names the number is allowed (`depends on issue #12`). Only a plain `#12` counts (not `org/other#12`), only the title and body count (not comments, which anyone can write), and at most 10 numbers are read. The ticket page says what it is waiting for, and tasklane comments once on the issue. The check is repeated every two minutes.

Nothing waits for something that will not come: an issue that was never a ticket, or a ticket that was closed as a duplicate, rejected or stale, is not waited for, and two tickets that wait for each other do not hold each other up. A ticket that **failed** or stopped does hold up the ones waiting for it, because a person may retry it: the page says "stopped and needs a person".

### Messages to an agent that is working

Every unfinished ticket has a **Message to the agent** box (owners and team approvers). **Send** keeps the message with your name and gives it to the **next run** on the ticket (triage, development or review) as a team message the agent follows in addition to the issue. **Stop and restart now** (shown while a run may be going on) ends the run and starts it again at once with the message; the stopped run's unsaved work is dropped and no attempt is used up. The agent cannot be spoken to in the middle of a run: a run is one request to the model, so a message always takes effect at the start of a run. The message never overrides the safety rules, and the agent is told who wrote it. Messages can be up to 10,000 characters. On a ticket that waits for an answer, a message sent from the ticket page or from **Ask the AI** is taken as the answer.

### When a ticket stops

A ticket that cannot continue moves to `failed` and shows under **Needs you** as "Stopped and needs a person". The public issue only says that a person is needed; the reason (git output, the agent's words) is shown only on the ticket page.

| Button | What it does |
|---|---|
| **Try again** | Puts the ticket back to work. The attempt, CI and reviewer counters start again and the ticket gets a fresh token budget. The work continues from where it was, or, if the branch settings changed, starts over on a new branch. A retry never skips review |
| **Close it** | Closes the ticket as rejected |
| **It is done: close the issue** | For "Nothing needed changing" (the developer found nothing to do because the work exists) and "Merged, but not finished": closes the issue with a note and moves the ticket to Done |
| **Close the ticket only** | Closes the ticket and leaves the issue |

Closing the issue on the ticket source does the same: a ticket whose issue was closed ends as "Closed by a person" (or as done, if its change was already merged). Nothing retries forever. Also, a failed ticket is watched: if a person merged its pull request, the ticket is done; if a person pushed a fix and every check on that head is green, a ticket that failed on CI goes back to work, and the reviewer and CI still look at the new commit.

If a person pushes to a ticket's branch themselves, tasklane takes their commit as the work, never cleans their branch away, and still reviews and tests it before any merge.

### Duplicates

When a new ticket's title closely matches an earlier ticket of the same repository (the same significant words, not just a similar topic), it is held as **Possible duplicate** before any model run. The ticket page asks **Is this a duplicate?**: **Yes, close it as a duplicate** or **No, handle it as a new ticket**. The model never decides this; with `TASKLANE_DUPLICATE_MODEL=1` it may suggest one among the 30 most recent tickets and a person still answers.

### Where a ticket comes from

| Route | What happens |
|---|---|
| An issue on the source | The normal route. In `triage` a person approves the plan |
| **Import open issues** | Turns issues that were open before you connected GitHub into tickets (the first poll only sets a baseline) |
| **Ask the AI**, **Create the issue** | Opens an issue after a conversation; counts against the person's daily ticket limit (`TASKLANE_USER_DAILY_LIMIT`, default 10). Because such a ticket has no chat group and no GitHub author to tell, the owners on Telegram get one message for each round of questions |
| **New project** | Creates a repository and opens its first tickets from a brief |
| `/task` in a Telegram group | Opens a ticket; the group is told how it ends |
| The report button, an alert, an AI tool | Always wait for a person to approve the plan: [Reports from Your Apps](Reports-from-Your-Apps), [Security Pipeline](Security-Pipeline), [MCP for Developers](MCP-for-Developers) |

### After the merge

**Where it goes** on the ticket page shows the branch the change merged into (with the commit), whether it reached the default branch, and the release tag that holds it. tasklane never makes tags and never deploys; it stops at the merge. If a **Promote workflow** is set on the repository, the card offers **Release to production** (see [Repositories and Settings](Repositories-and-Settings)); otherwise it lists the clicks to do it by hand.

### Credit in the GitHub history

The agent works on behalf of a person, so the person it answers to gets the credit. On the **People** page each person has a GitHub login and a **credit me** box, off by default because it is a claim on their public contribution graph. For a change, the **author** of the commit is the last person who approved it and turned credit on, or, if nobody had to approve, the person who opened the issue (if they turned it on); `tasklane` stays the **committer**. Other opted-in people who took part are credited with co-author trailers. Trailers `Requested-by` and `Approved-by` name who asked and who approved whatever anyone chose, and the pull request says the same in one line, as plain names with no `@mention`. GitHub counts commits only on a repository's default branch, so a repository that merges into `dev` shows the squares once `dev` reaches the default branch. `TASKLANE_ATTRIBUTION=off` turns all of it off.

## The Pull requests page

![The Overview, for orientation; the Pull requests page is a table of open pull requests with an AI column](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/overview.png)

*The console menu has **Pull requests** next to **Repositories**; this screenshot is the Overview, shown here only to point at the menu entry. The page itself is a table described below.*

**Pull requests** lists the open pull requests in your repositories, whoever opened them (draft, author, bot, branch, and which are tasklane's), read from the ticket source and cached for about a minute (**Refresh** forces a new read). Up to 40 repositories are asked per page load. The column **AI** holds the review controls.

### Review with AI

**Review with AI** (or **Review again**) has a read-only reviewer read the pull request's diff, compared with the branch the pull request goes into (not always the default branch), forks included, and post its opinion as a comment on the pull request. The row shows `reviewing…`, then a verdict:

| Verdict shown | Meaning |
|---|---|
| `no changes needed` | The AI found nothing to change. A person can merge it |
| `changes asked` | Ask the author to fix what is listed, then press **Review again** |
| `needs a person` | A person should look at it first |
| `failed` | The review did not finish; press again |

The row's **read the review** folds out the notes and a Big-O analysis of the changed code. The reviewer never approves, merges or pushes; it refuses repositories in `watch` mode and closed pull requests; at most three reviews run at once per server; and each press is a model run, so it costs tokens. Every review is in the audit log (`pull.reviewed`).

### The Merge button

A **Merge** button appears only when **all** of these hold, and the orchestrator checks them again when you press it:

1. The AI approved the **latest commit** of the pull request. A change after the review shows "changed since review".
2. The repository is in **`full`** mode and **Merging from here** is switched `on` for it. It is off for every repository until an owner switches it on, and it cannot be switched on for a repository that is not in `full` mode.
3. The pull request does **not** go into the repository's default branch. Merging into the default branch stays a person's job on GitHub.
4. The pull request is not from a **fork** and its author has a role in the repository.
5. The diff touches no protected path and is not large.
6. The repository is not owned by another tasklane install.

GitHub then merges only if the pull request still ends at that commit and its checks pass. Every press is in the audit log (`pull.merged` or `pull.merge_refused`). When the AI approved but there is no button, the row says why under "No Merge button" and links to the switch.

## See also

- [How It Works](How-It-Works) for every state and limit
- [Autonomy and Approvals](Autonomy-and-Approvals) for who may approve
- [Chat and Telegram](Chat-and-Telegram) for approvals from a phone

Source of truth in the repository: [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-core/src/order.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/order.rs), [crates/tasklane-orchestrator/src/deps.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/deps.rs), [crates/tasklane-orchestrator/src/pulls.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/pulls.rs), [crates/tasklane-server/src/console/pulls.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/console/pulls.rs), [docs/design/10-quiet-notifications.md](https://github.com/kunci115/tasklane/blob/main/docs/design/10-quiet-notifications.md).
