# Concepts

This page defines the words tasklane uses, in the order you meet them. Each entry says what the thing is, where you see it in the console, and which page has the details. Read it once and the rest of the wiki gets easier.

## The work

| Term | Meaning |
|---|---|
| **Ticket** | tasklane's record of one issue on the ticket source. One issue is one ticket. It holds the title, the state, the risk level, the plan, the diff, the branch and pull request, counters and a timeline. You open a ticket from **Tickets**, from the Overview, or from a link in a chat. The ticket source (GitHub) stays the source of truth for the issue itself; tasklane stores what the source cannot: queue, approvals, audit, registry |
| **Ticket state** | Where a ticket stands: `new`, `needs_info`, `duplicate_proposed`, `triaged`, `awaiting_approval`, `queued`, `developing`, `rescoring`, `pr_open`, `ci_running`, `reviewing`, `merge_ready`, `merged`, `failed`, `stopped`, and four closed states. The console shows friendlier names ("Needs you", "In review"). All of them are in [How It Works](How-It-Works) |
| **Repository** (a *service* in the database) | A repository the GitHub App can see. Each has a **mode** (`watch`, `triage`, `full`), settings, notes, and optional per-repository rules. Archived repositories (no longer listed by the source) and hidden ones stay out of the lists |
| **Mode** | How far tasklane may go in one repository. `watch`: nothing. `triage`: plan and wait for a person on every ticket. `full`: hands-off, a person is needed only when something fails (or about risky tickets, if you ask). See [Autonomy and Approvals](Autonomy-and-Approvals) |
| **Job** | One unit of work in the queue. Kinds: `triage`, `develop`, `pr`, `ci`, `review`, `merge` and `gc` (a disk cleanup). A worker claims a job, holds a lease while it works, and gives it back or finishes it. Statuses: `queued`, `running`, `done`, `failed`, `stopped` |
| **Run** | One execution of a model, recorded when it finishes well: which role (`triage`, `dev`, `reviewer`, ...), how long it took, how many tokens it used and which model ran. The ticket page shows the tokens and the model; the Health page shows the last 24 hours |
| **Plan** | The text the triage agent writes: what it will change and why. Its SHA-256 hash is what an approval is bound to |
| **Diff** | The real change the developer agent made, as a unified diff against the branch the pull request goes into. tasklane scores it again with the fixed rules before it opens a pull request |
| **Pull request** | Opened by tasklane, never by the agent. A second agent reviews it, then your CI runs, then tasklane merges the reviewed commit |
| **Status comment** | The one comment tasklane keeps on each issue. It is written when tasklane takes the ticket on and then edited in place, so an email goes out only when a person is needed or the work ends. See [Operations](Operations) |

## People and decisions

| Term | Meaning |
|---|---|
| **Approval** | A person pressing **Approve** or **Reject** on a ticket that is waiting. It is stored with who decided, at which level, via which route (console or chat) and the **hash** of what they were shown. If the plan or the diff changes, the old approval no longer applies and the person is asked again. A timer, a comment, or typing "ok" never approves anything |
| **Risk level (L1, L2, L3)** | L1 runs without a person. L2 needs a team approver or an owner. L3 needs an owner. The level is **computed**: the fixed rules give a floor, the model may suggest a level, and the result is the higher of the two. The model can raise a level, never lower it |
| **Risk rules** | Fixed rules, not a model: keyword rules on the ticket text (database migration, login or permissions, secrets, deploy or infrastructure, payments, payroll, message templates, deleting or altering data, personal data, security or an outage), rules on the paths a change touches, and a size limit on the diff. See [Autonomy and Approvals](Autonomy-and-Approvals) |
| **Protected path** | A path that always needs a person to approve the exact diff when a change touches it (in `triage` mode, or in `full` mode with **Ask a person about risky tickets**): CI and deploy config, Dockerfiles and compose files, `migrations/`, `.env`, key files, `CODEOWNERS`, `.tasklane.yml`, and more |
| **Roles** | `owner` (approves anything, manages settings), `team_approver` (approves up to L2, retries failed tickets, answers duplicate proposals, sets a ticket's priority and sends messages to the agent), `member` (listed for reference, cannot approve, sees the work and their own account). The admin token acts as an owner. Roles are set under **People** |
| **Principal** | A person known to tasklane by a channel and an id: a Telegram user id, a GitHub login, or the console admin. A role belongs to a principal |
| **Escalation** | When a ticket needs a person: the plan or the exact diff waits in **Needs you**, and the approver gets a Telegram card with buttons |
| **Pause all work** | The switch at the bottom left of the console (owners only). While it is on, no job is claimed; running jobs finish their current step. **Resume work** starts again |

## Agents and their surroundings

| Term | Meaning |
|---|---|
| **Agent** | A model run with one role: **triage** (reads, plans, sets a level, may ask questions), **developer** (edits files in a workspace), **reviewer** (reads the diff and the code), plus **ask** (answers questions in the console), **planner** (plans a new project), **duplicate** (suggests a duplicate, optional) and **steward** (reviews disk-cleanup plans, optional). Agents never push, merge, or hold your keys |
| **Engine** | The plug-in that runs agents. Claude through the Claude Code CLI is built in; any command-line coding agent works through the generic engine plug-in |
| **Plug-in** | A separate program that tasklane starts and talks to with one JSON object per line on stdin and stdout. Three roles: **ticket source** (GitHub, GitLab experimental), **agent engine** (Claude, generic CLI) and **chat channel** (Telegram). See [Writing a Plugin](Writing-a-Plugin) |
| **Sandbox** | A locked-down Docker container the agent runs in: read-only root, no capabilities, process, memory and CPU limits, only the checkout mounted, and a network whose only way out is an allowlist proxy to the model API. See [Agents and Sandbox](Agents-and-Sandbox) |
| **Workspace** | A bare git mirror of each repository under the data directory, plus one throwaway git worktree per run. The developer edits the worktree; tasklane commits, pushes and merges |
| **Run token** | A short-lived token the daemon asks the GitHub App for, limited to one repository, used for one push or merge. The agent never sees it |
| **Model account** | A credential the Claude engine uses: an API key or a Claude subscription token. Several can be listed; when one runs out of usage the next takes over. A person can add their own. See [Agents and Sandbox](Agents-and-Sandbox) |
| **Token budget** | The model tokens one ticket may use across all its runs (`TASKLANE_MAX_TOKENS_PER_TICKET`, default 3,000,000). Cached input counts at a cost-weighted rate. Past the budget the ticket fails with that reason |

## Knowledge, tools and environments

| Term | Meaning |
|---|---|
| **Note** | A short fact (up to 1000 characters) that every agent is told, for every repository or for one. Only people write notes. See [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools) |
| **Document the agents read** | Either a path inside the repository (agents are told to read it first) or an address tasklane fetches itself and gives to the agents as background data |
| **Tool** | A read-only lookup an agent may make while it works: a `GET` below an address an owner granted, through a broker on the host. The agent has no network and never sees the credential |
| **Knowledge** | The console page where owners keep notes, documents and tools. Also a word for what an optional GBrain holds (see [GBrain Optional Memory](GBrain-Optional-Memory)) |
| **Prepared environment** | An image built for one repository, from its lock files and without running package scripts, so the developer can run the same checks CI runs. Off until an owner presses **Prepare environment**. See [Prepared Environments](Prepared-Environments) |
| **`.tasklane.yml`** | An optional file on a repository's default branch that can only make tasklane **stricter** there: extra protected paths, a smaller diff limit, a mode cap, `always_ask`. See [Repositories and Settings](Repositories-and-Settings) |

## Running it

| Term | Meaning |
|---|---|
| **Daemon** | The `tasklane` process: console, API, workers, plug-in hosts. One binary, one Postgres |
| **Role of a process** | `all` (default: console, API and jobs in one process), `web` (console, API and webhooks only) or `worker` (jobs and the background loops). Set with `TASKLANE_ROLE`. See [Operations](Operations) |
| **Leader** | The one process that holds a Postgres advisory lock and runs the loops that must run once: ticket-source sync, pull-request feedback, hourly housekeeping, status comments and the chat bridge |
| **Lease and fence** | A worker that claims a job gets a lease and a fencing number. A write from a worker whose lease expired is refused, so a job never runs twice |
| **Audit log** | An append-only table of what tasklane and people did. Shown on **Activity**, exportable as JSON lines, CEF or syslog, hash-chained. See [Security Pipeline](Security-Pipeline) |
| **Ownership claim** | When two tasklane installs watch one repository, the first to claim it on the ticket source (an atomic ref) owns it; the other stays out of the way. See [Operations](Operations) |
| **Disk cleaner** | A pass that plans, and with `TASKLANE_GC=on` deletes, old Docker images, build cache and leftover volumes. It ships in dry-run mode: it plans and deletes nothing until you switch it on. See [Operations](Operations) |

## How the terms fit together

An issue becomes a **ticket** in a **repository**. A **job** of kind `triage` runs the **triage agent** in a **sandbox**; its **plan** gets a hash and the **risk rules** set a **level**. In `triage` mode a person records an **approval** bound to that hash; the `develop` job then runs the **developer agent** in a **workspace** and produces a **diff**, which the rules score again. tasklane opens the **pull request**, the **reviewer** reads it, CI runs, and the `merge` job merges only the reviewed commit.

## See also

- [How It Works](How-It-Works) for the sequence and every state
- [Autonomy and Approvals](Autonomy-and-Approvals) for the dial that sets how much a person approves

Source of truth in the repository: [docs/design/01-flow-and-state-machine.md](https://github.com/kunci115/tasklane/blob/main/docs/design/01-flow-and-state-machine.md), [crates/tasklane-core/src/state.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/state.rs), [crates/tasklane-core/src/floor.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-core/src/floor.rs), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md).
