# Architecture

tasklane is one Rust daemon, one Postgres database and three kinds of plug-in. The daemon serves the console and the APIs, runs the workers that move tickets through their steps, and starts the plug-ins as child processes that speak JSON lines over standard input and output. Postgres holds the queue, the tickets, the approvals and the audit log; there is no Redis and no message broker. This page describes the crates, the runtime picture, the process model, the job queue, the schema, the HTTP surface and where to read the design documents.

## The crates

| Crate | What it holds |
|---|---|
| `tasklane-core` | Pure domain rules with no I/O: the ticket states and who may move a ticket along each edge (`state.rs`), risk levels (`level.rs`), the text risk floor (`floor.rs`), protected paths (`paths.rs`), priority and dependency parsing (`order.rs`), and the reviewer's finding categories (`review.rs`) |
| `tasklane-queue` | The Postgres job queue: claim with `SKIP LOCKED`, leases, heartbeats, fencing tokens, checkpoints, the reaper, `defer` |
| `tasklane-plugin` | The wire protocol types: requests, responses, error kinds, `PROTOCOL_MAJOR` (1) |
| `tasklane-orchestrator` | The worker side: the steps (triage, develop, pr, review, ci, merge), approvals, source sync, pull-request feedback, status comments, the disk cleaner, prepared environments, the steward, the plug-in host that starts and talks to plug-ins |
| `tasklane-server` | The daemon `tasklane`: configuration, the console, the HTTP APIs, MCP, the chat bridge, `/metrics`, `tasklane doctor`, leader election |

Plug-ins live outside the workspace in `plugins/` (Python, standard library only): `source-github`, `source-gitlab`, `engine-claude`, `engine-cli`, `chat-telegram` and the `_template`. The sandbox helpers are in `docker/` (the egress proxy and the preview tools) and the optional pieces in `contrib/` (watchdog, GBrain gateway, live evals).

## The runtime picture

```mermaid
flowchart TD
    people["People: browser console, Telegram approvers, developers' AI tools over MCP"]
    apps["Your apps (report button) and a SIEM (alerts in, audit out)"]
    gh["GitHub: webhooks and API"]
    subgraph daemon["tasklane daemon (role all, web or worker)"]
        web["Console, APIs, webhooks, MCP, health, metrics"]
        workers["Workers: claim a job, run one step"]
        leader["Leader only: sync, PR feedback, housekeeping, status comments, chat bridge"]
    end
    pg[("Postgres: queue, tickets, approvals, audit, settings")]
    src["Ticket-source plug-in"]
    eng["Agent-engine plug-in"]
    chat["Chat plug-in"]
    box["Docker sandbox: the agent, no secrets"]
    proxy["Egress proxy: allowlist"]
    model["Model API"]
    people --> web
    apps --> web
    gh --> web
    web --> pg
    workers --> pg
    leader --> pg
    workers --> src
    leader --> src
    leader --> chat
    workers --> eng
    src --> gh
    eng --> box
    box --> proxy
    proxy --> model
```

The daemon pushes and merges through the ticket-source plug-in with short-lived tokens; the agent in the sandbox never holds one. The plug-ins are started with only the environment variables named for them.

## The process model

`TASKLANE_ROLE` is `all` (default), `web` or `worker`. Every process that runs jobs starts workers (`TASKLANE_WORKERS`, default 2) and the reaper. The loops that must run once (source sync, pull-request feedback, hourly housekeeping, status comments, the chat bridge) run only in the **leader**, the process that holds a Postgres advisory lock on a connection of its own. The lock belongs to the session, so a crash never leaves a stale flag: Postgres releases it, and another process takes over within seconds (it tries every 3 seconds; the leader checks its connection every 5). A `web` process claims no job and takes no lock, which is why it restarts in seconds. Details and the split compose file are in [Operations](Operations).

## The queue

A job is one row in `jobs`: a ticket, a `kind` (`triage`, `develop`, `pr`, `ci`, `review`, `merge` or `gc`), a priority, `run_after`, an attempt count, a lease, a fence and a checkpoint. The rules:

- **Claim.** One `UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)` takes the best runnable job, so two workers never get the same one and nobody waits for a lock. Every claim adds 1 to `fence` and to `attempts`.
- **Order.** Highest `priority` first, plus a small bonus for waiting (one point per 12 hours, up to 20), then `run_after` and id. Jobs of a repository in `watch` mode (or capped at it by its `.tasklane.yml`) are not picked up and put back; they wait.
- **Lease and heartbeat.** A claimed job has a lease of 60 seconds that its worker renews every 20 seconds. Every later write (heartbeat, checkpoint, complete, fail) must present the fence it was given; a stale worker's write changes nothing and returns `LeaseLost`.
- **Reaper.** Every 30 seconds, jobs whose lease ran out go back to `queued` with a backoff of 10 seconds doubling up to one hour, or to `failed` when attempts (3) are used up.
- **Defer.** Waiting (CI pending, no free development slot, a repository short of memory, every model account used up) uses `defer`: the job goes back to `queued` and the attempt it just used is given back.
- **Checkpoint.** A step can store progress in the job so a retry after a crash picks up where it was.

```mermaid
stateDiagram-v2
    state "queued" as queued
    state "running" as running
    state "done" as done
    state "failed" as failed
    [*] --> queued
    queued --> running: claim
    running --> done: complete
    running --> queued: lease expired or fail, with attempts left
    running --> queued: defer
    running --> failed: attempts used up
    done --> [*]
    failed --> [*]
```

Job rows older than 30 days that are `done` or `failed` are deleted by the hourly housekeeping.

## From job to ticket state

A job is not a ticket state. The state machine lives in `tasklane-core`: a function says whether an actor (the orchestrator, an approver, the sync, an admin) may move a ticket from one of the 19 states to another. The orchestrator checks every move against it, and the update applies only if the ticket is still in the state the step started from. A step ends by moving the ticket and queueing the job for the next step in the same transaction (develop queues `pr`, `pr` queues `review`, `review` queues `ci`). [How It Works](How-It-Works) has the states and the order of the steps.

## The plug-in host

`host.rs` starts a plug-in with `env_clear()` and only `PATH` plus the names listed for it, pipes standard input and output, ignores lines that are not JSON, matches responses to requests by `id` (so calls overlap), hands `event` lines to a caller that asked, checks `protocol_major` once, and starts the process again on the next call if it has exited. Standard error goes straight to the daemon's log. [Writing a Plugin](Writing-a-Plugin) is the contract.

## The HTTP surface

| Path | What |
|---|---|
| Console pages (`/`, `/tickets`, `/services`, `/map`, `/ask`, ...) and `/static/*` | Server-rendered HTML with plain CSS and JavaScript embedded in the binary; no frontend framework and no build step. Sessions are server-side |
| `POST /api/v1/webhook/source` | Webhooks from the ticket source, verified by the plug-in |
| `POST /api/v1/report`, `GET /api/v1/report` | The report button for apps (signed token) |
| `POST /api/v1/alerts`, `GET /api/v1/audit` | Alerts in and audit export out (both off until a secret is set) |
| `POST /mcp` | MCP for developers' AI tools (personal tokens) |
| `/healthz`, `/readyz`, `/metrics` | Health and Prometheus text (`/metrics` off until a token is set) |

## The schema

The 45 migrations in `migrations/` are applied when the daemon starts (or by `tasklane migrate`) and are meant to be expand-only. The tables, by what they hold:

| Group | Tables |
|---|---|
| Work | `jobs` (the queue), `runs` (one row per agent or runner execution, for cost and audit) |
| Repositories and tickets | `services` (a repository: mode, facts, overrides, agent profile, archived), `tickets`, `ticket_messages`, `approvals` (bound to the plan hash), `alerts` |
| People and access | `principals` (users and roles), `console_sessions`, `api_tokens` (personal MCP tokens, only the hash kept), `chat_groups` |
| Knowledge | `memory_notes`, `reference_sources`, `agent_tools`, `conversations`, `conversation_messages`, `repo_envs` |
| Audit | `audit_events`, `audit_chain` (each entry holds a hash of the one before) |
| Settings | `settings` (connection settings made in the console; the secrets themselves are files under the data directory), `setup_states`, `sync_state` |
| Operations | `gc_runs`, `gc_items`, `ops_reports`, `ops_followups` |

`devices` and `device_actions` are created by the first migration, but no code in this release reads or writes them: the device tool broker is not part of this repository.

## Where to read more

| Document | Content |
|---|---|
| [docs/design/01-flow-and-state-machine.md](https://github.com/kunci115/tasklane/blob/main/docs/design/01-flow-and-state-machine.md) | Ticket flow, states, retries and budgets, claim table and leases |
| [docs/design/02-schema.md](https://github.com/kunci115/tasklane/blob/main/docs/design/02-schema.md) | The first schema draft |
| [docs/design/03-plugin-interfaces.md](https://github.com/kunci115/tasklane/blob/main/docs/design/03-plugin-interfaces.md) | Plug-in contracts |
| [docs/design/04-threat-model.md](https://github.com/kunci115/tasklane/blob/main/docs/design/04-threat-model.md) | Assets, trust boundaries, threats, controls ([Safety Model](Safety-Model)) |
| `docs/design/05` to `07` | Plug-in protocol, operations and agent tools |
| `docs/design/08` to `15` | Restart and disk, prepared environments, quiet notifications, weekly outcomes, the office view, operations numbers, app reports, MCP |

> **Note:** the design documents are status "draft 1" and were written before the code. Where they disagree with the code, the code is right. Known cases: the design gives the lease as 120 seconds with a heartbeat every 30 and a reaper every minute (the code: 60, 20 and 30 seconds), and puts CI before review (the code reviews first). The C4 diagram sources in `docs/architecture` were drawn at the design stage: they still show a ticket gateway, a device tool broker and a memory service that the roadmap says are not part of this repository, and tag components "to build". Treat them as design history.

## Cost, in the code

Functions state their cost in a doc comment (`Cost: O(...)`), and the newer design notes carry a table of what each part costs. A loop over a ticket's events, a poll of the source and a render of the console each say what they scale with.

## See also

- [How It Works](How-It-Works) for the pipeline steps and states
- [Operations](Operations) for running the processes
- [Development](Development) for building and testing the crates

Source of truth in the repository: [crates](https://github.com/kunci115/tasklane/tree/main/crates), [migrations](https://github.com/kunci115/tasklane/tree/main/migrations), [crates/tasklane-queue/src/lib.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-queue/src/lib.rs), [crates/tasklane-server/src/leader.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/leader.rs), [docs/design/README.md](https://github.com/kunci115/tasklane/blob/main/docs/design/README.md), [docs/architecture](https://github.com/kunci115/tasklane/tree/main/docs/architecture).
