# Autonomy and Approvals

tasklane can run fully on its own, always ask a person, or anything in between, and you choose per repository. Three modes set the dial, a few fixed rules decide per ticket, and an approval is always tied to the exact plan or diff a person was shown. The model never decides how much freedom it gets: fixed rules set the risk, and the model can only raise it. This page is written from the code; where the repository docs differ, the notes at the end say so.

> **Warning:** in release 0.1.0-alpha.5, `full` means **hands-off**: a ticket goes from issue to merged pull request with nobody asked, and a person is needed only when something fails. Before this release `full` stopped at risky tickets. If you relied on that, tick **Ask a person about risky tickets** on those repositories after upgrading (see [Releases](Releases)).

## The dial: three modes per repository

Set on **Repositories**, one repository at a time. New repositories start in `triage`; archived ones start in `watch`.

| Mode | What tasklane does | When a person is needed |
|---|---|---|
| `watch` | Nothing. Issues are ignored and no model runs | Never: it is off |
| `triage` | Reads the issue and the code, posts a plan and **waits**. After a person approves, the agent writes the change and it goes on through review, CI and merge. An approval never changes the mode, so the next ticket asks again | Every ticket waits for approval of its plan |
| `full` | Plans, develops, opens the pull request, has a second agent review it, checks CI and merges to your target branch by itself | Only when something fails, or when the repository chose to be asked about risk |

## What happens after triage

```mermaid
flowchart TD
    A["Triage finished"] --> B{"Did the agent ask questions?"}
    B -- "yes" --> C["needs_info: wait for the reporter"]
    B -- "no" --> D{"Repository mode"}
    D -- "triage" --> W["awaiting_approval: a person approves the plan"]
    D -- "full" --> E{"always_ask, or a ticket from an alert, an app or an AI tool?"}
    E -- "yes" --> W
    E -- "no" --> F{"Ask a person about risky tickets ticked?"}
    F -- "no" --> Q["queued: develops by itself"]
    F -- "yes" --> G{"Level 2 or 3, or an author who is not a collaborator?"}
    G -- "yes" --> W
    G -- "no" --> Q
```

Later steps can ask again, but only where the repository is not hands-off: after development and again at review, a diff that touches a **protected path** or is **very big** returns the ticket to `awaiting_approval`, bound to the hash of that exact diff; and a reviewer that answers "escalate" does the same. In a hands-off `full` repository a reviewer who is merely unsure is treated like one who asks for changes: the work goes back to the developer and nobody is asked.

## When a ticket runs on its own

In a hands-off `full` repository the risk level, the author, the paths touched and the size of the change are still worked out and written on the ticket, so you can see them, but they **do not hold the ticket back**. What does stop it is a failure:

1. CI is red after the allowed number of runs (2).
2. The reviewer keeps asking for changes until its rounds are used up and a bug, a security problem or a ticket mismatch is still there.
3. The developer fails (3 attempts), changes nothing when sent back, or the ticket runs out of its token budget.
4. The branch rules on the server refuse the merge.

Then the ticket is `failed` and a person can **Try again** or **Close it**. tasklane merges **only the reviewed commit**, into the target branch. Production is never touched.

## When a person is needed

| Situation | What happens | Who can approve |
|---|---|---|
| The repository is in `triage` mode | Every ticket waits for approval of its plan. After development, a change that touches a protected path or is very big waits again for that exact diff | Team approver or owner, up to the level; L3 owner only |
| `.tasklane.yml` in the repository says `always_ask: true` | Every ticket waits, in any mode | As above |
| The ticket came from a **security alert**, an **app's report button** or a **developer's AI tool (MCP)** | The plan always waits for a person, whatever the mode or the level. The reason on the ticket says which of the three it was | As above (an alert's severity is a floor on the level) |
| **Ask a person about risky tickets** is ticked (Settings, off by default) | In `full` mode a ticket waits for a person when its text matches a risk rule at L2 or L3, when its author is not a collaborator, when the change touches a protected path or is big, or when the reviewer escalates. It waits for that exact plan or diff | L2: team approver or owner; L3: owner |
| `full` mode, nothing ticked | Nobody is asked | not applicable |

> **Note:** for the three always-asking sources, the approval covers the **plan**. Whether the diff is asked about again depends on the repository: in `triage` mode, in `full` mode with **Ask a person about risky tickets**, or with `always_ask`, a protected-path or very big diff waits again. In a hands-off `full` repository it does not. Nothing is ever merged without the reviewer's approval of the exact commit and a passing CI.

## Risk levels

| Level | Meaning | Who decides |
|---|---|---|
| **L1** | Runs without a person (where the mode allows) | Nobody |
| **L2** | Needs approval | Team approver or owner |
| **L3** | Needs approval | Owner only |

The final level is the **highest** of three inputs: the fixed text rules on the ticket's title and body, the floor a security alert gives, and the level the model suggests. The model can raise a level, never lower it. The level is shown as a pill (`L1`, `L2`, `L3`) on the ticket and the reasons are listed on it ("Why a person is needed").

### The text rules

The match is a case-insensitive substring search on the title and body, deliberately broad, so it errs on the side of raising the level. The table also holds keywords in another language, so a report written in that language raises the level as its English twin does. These are starting defaults in `crates/tasklane-core/src/floor.rs`.

| Rule name | Level | Example English keywords |
|---|---|---|
| database migration | L2 | `migration`, `alter table`, `schema change` |
| login or permissions | L2 | `login`, `password`, `permission`, `authentication`, `roles` |
| secrets | L3 | `secret`, `api key`, `credential` |
| deploy or infrastructure | L2 | `deploy`, `infrastructure`, `dockerfile`, `terraform` |
| payments | L3 | `payment`, `invoice`, `refund` |
| payroll | L2 | `payroll`, `salary` |
| message templates | L2 | `template`, `bot wording` |
| deleting or altering data | L3 | `delete data`, `drop table`, `truncate`, `purge` |
| personal data | L3 | `personal data`, `gdpr`, `passport` |
| security or outage | L2 | `leak`, `vulnerab`, `outage`, `security` |

### The path and size rules on the real diff

A change is "protected" when it touches any of the built-in paths below, a file with a secret-looking extension (`.pem`, `.key`, `.p12`, `.pfx`, `.kdbx`), or a path the repository adds. The built-in list always applies, even when a repository's own list is empty. Moving a protected file away counts as touching it.

- Directories matched anywhere in the tree: `.github/`, `.circleci/`, `migrations/`, `migrate/`, `terraform/`, `.git/`, `.tasklane/`.
- File names or name prefixes: `.gitlab-ci.yml`, `Jenkinsfile`, `Dockerfile`, `docker-compose`, `compose.`, `.env`, `.gitmodules`, `.gitattributes`, `CODEOWNERS`, `.tasklane.yml`.
- Detected by the GitHub plug-in when a repository is first registered: `.github/workflows/`, `Dockerfile`, `migrations/`, `db/migrate/`, `terraform/`, and every pattern in a `CODEOWNERS` file.
- A diff with more than **800 changed lines**, or larger than **200,000 bytes**, also needs a person. A repository can set a smaller line limit (`max_diff_lines`, 10 to 100000, never larger than 800 in effect).

A diff that needs a person is raised to at least L2. The **Protected paths** list on a repository's card shows the paths tasklane detected; it is not editable in the console. Extra paths come from `.tasklane.yml` (see [Repositories and Settings](Repositories-and-Settings)).

## Who may approve what

| Role | Approves | Also may |
|---|---|---|
| **owner** | Any level, including L3 (secrets, payments, deleting data, personal data) | Everything: settings, people, connections, pause all work |
| **team approver** | Up to L2 | Retry or close failed tickets, answer duplicate proposals, set a ticket's priority, send messages to the agent |
| **member** | Nothing | Look at the work, ask the AI, manage their own account and AI tool tokens |

Only a person pressing a button counts. The routes:

- **The console**: the **Approve** and **Reject** buttons on the ticket page (the **Your decision** card). A signed-in person approves as themselves, within their role.
- **Telegram**: buttons on an approval card. A press counts only when the pressing person is on the **People** page with channel `telegram`, their numeric Telegram user id and a role high enough for the level. See [Chat and Telegram](Chat-and-Telegram).

An approval is stored with who, which level, which route and the **hash of the exact plan or diff** shown. If the text changes after the approval was requested (a new plan, a rescored diff), the old button is refused: "the plan changed since this approval was requested". Typed replies in a chat and comments on the issue never approve, and a timer never approves.

When a person approves the exact diff of a pull request that is already open, that counts as its review: CI is looked at next, or, if CI already passed on that head, the merge goes on.

## When tasklane stops and hands over

| Situation | Result |
|---|---|
| CI fails twice | `failed` for a person (they can retry or close) |
| The developer fails three times, or the reviewer keeps asking for changes until its rounds are used up | `failed` |
| The ticket uses more model tokens than its budget (`TASKLANE_MAX_TOKENS_PER_TICKET`) | `failed` before another model run |
| The agent changes nothing, or CI never reports | `failed` with the reason |
| A step needs a permission tasklane does not have (for example a push that changes workflow files) | `failed` with a clear reason |
| Nobody answers the reporter for 14 days, or nobody approves for 30 days | Closed as stale. The timer only closes, it never approves |

The comment on a public issue only says that a person is needed; the reason (git output, the agent's words) is shown only in the console. A retry never skips review.

## Turning the dial

| You want | Do this |
|---|---|
| Everything on its own, a person only when something fails | Mode `full` |
| Mostly on its own, but ask about risky tickets | Mode `full` and tick **Ask a person about risky tickets** in the repository's Settings |
| Always ask a person | Mode `triage`, or `always_ask: true` in `.tasklane.yml` |
| More protected areas (they matter in `triage`, or in `full` with the careful setting) | `protected_paths` in `.tasklane.yml` |
| Smaller changes only (same) | `max_diff_lines` in `.tasklane.yml` |
| A cap on how far a repository may be set | `mode_cap: triage` (or `watch`) in `.tasklane.yml` |
| A hard stop | Mode `watch`, or **Pause all work** in the console (running steps finish, nothing new starts) |
| Limit cost | `TASKLANE_MAX_TOKENS_PER_TICKET`, `TASKLANE_MAX_DEV` for parallel runs |
| The agents to ask instead of assuming | Tick **Ask instead of assuming** in Settings (changes what the agents are told, adds no check) |

A repository's own `.tasklane.yml` can only tighten these settings; it can never loosen them. Tightening means: it can lower the mode (`mode_cap`), add protected paths, lower the diff limit, or make every ticket ask.

## See also

- [How It Works](How-It-Works) for the whole sequence and the limits
- [Repositories and Settings](Repositories-and-Settings) for every per-repository switch
- [Safety Model](Safety-Model) for what a model can still get wrong

Source of truth in the repository: [docs/autonomy.md](https://github.com/kunci115/tasklane/blob/main/docs/autonomy.md), [crates/tasklane-orchestrator/src/steps/triage.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/steps/triage.rs), [crates/tasklane-orchestrator/src/approval.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/approval.rs), [crates/tasklane-core/src/paths.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/paths.rs), [crates/tasklane-core/src/floor.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/floor.rs).
