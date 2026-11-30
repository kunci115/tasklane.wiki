# Writing a Plugin

tasklane talks to everything outside itself through plug-ins: a **ticket source** (GitHub today, GitLab experimental), an **agent engine** (Claude today, any command-line agent through a generic engine) and a **chat channel** (Telegram). A plug-in is a separate program in any language. The core starts it, writes one JSON request per line to its standard input, and reads one JSON response per line from its standard output. This page covers the protocol, the rules every plug-in follows, the operations of each role, how to start from the tested template, how to register your program and how to test it.

```text
-> {"id": 1, "op": "describe"}
<- {"id": 1, "ok": true, "result": {"name": "file", "role": "ticket_source", "protocol_major": 1, "version": "0.1.0"}}
-> {"id": 2, "op": "get_item", "params": {"service": "acme/storefront", "ref": "1"}}
<- {"id": 2, "ok": false, "error": {"kind": "permanent", "message": "unknown ticket"}}
```

## The rules every plug-in follows

1. **`describe`** always works and returns `name`, `role`, `protocol_major` and `version`. The core refuses a plug-in that declares a `protocol_major` it does not know (it is `1`; the check is made once, before the first other call, and a plug-in that declares none is accepted).
2. Every response echoes the request's `id`. Responses may come in any order, and calls may overlap.
3. Errors carry a `kind`: `transient` (try again later), `permanent`, `unauthorized` or `rate_limited`. The core decides about retries, not the plug-in. A `rate_limited` error may carry `retry_after_secs`: the core waits that long (kept between 60 and 3600 seconds; 900 when none is given) and runs the job again without counting an attempt.
4. **Expected business outcomes are results, not errors.** A merge refused because the head moved is `{"merged": false, "reason": "head_moved"}`.
5. **Tokens and keys passed in `params` are secrets.** Never log them and never put them in error messages. Tests should check for that; the GitHub plug-in's tests have a leak check to copy.
6. Never crash the read loop. Catch every exception and answer with an error. A line that is not JSON is ignored.
7. The core gives a plug-in **only the environment variables listed for it** (`TASKLANE_SOURCE_ENV`, `TASKLANE_ENGINE_ENV`, `TASKLANE_CHAT_ENV`) and `PATH`, nothing else.
8. **Logs go to standard error.** It is passed straight through to the daemon's log and never parsed.
9. A call has a timeout (120 seconds for most source calls; the development run has its own, 30 minutes by default). When it passes, that call fails. If the process has exited, the next call starts it again and the log says `plug-in <program> stopped; starting it again`.
10. **Events.** While a request is in flight the plug-in may send lines `{"id": 2, "event": {...}}` for it (progress, or pieces of an answer being written). They ask for no reply. A core that does not ask for them ignores them.

> **Note:** a call that gets no answer within its timeout fails with a timeout error. tasklane starts a plug-in again when its process has exited, but it does not kill a process that is still running, so keep your read loop alive and answer every request.

The exact JSON for every operation is in [docs/design/06-plugin-operations.md](https://github.com/kunci115/tasklane/blob/main/docs/design/06-plugin-operations.md); the contracts are in [docs/design/03-plugin-interfaces.md](https://github.com/kunci115/tasklane/blob/main/docs/design/03-plugin-interfaces.md).

## Roles and operations

### Ticket source

| Group | Operations |
|---|---|
| Enough to read tickets and plan (`triage` mode) | `describe`, `list_services`, `list_changes`, `get_item`, `comment`, `edit_comment` |
| Needed so tasklane can write code in that tracker | `repo_url`, `mint_run_token`, `open_pr`, `get_checks`, `merge_pr`, and `verify_webhook` for webhooks |
| Optional, each unlocks one feature | `create_item`, `detect_facts`, `create_repo` (New project), `get_pull`, `branch_exists`, `in_branch`, `close_item`, `list_open_issues` (Import open issues), `fetch_attachments`, `list_pulls` (Pull requests page), `release_of`, `close_pr`, `get_user` (credit in the history) |

Rules that matter:

- `merge_pr` must refuse with `head_moved` when the pull request's head is not the commit that was reviewed (`expected_head_sha`).
- `edit_comment` (`{service, ref, id, body}`, `id` from `comment`) lets tasklane keep one status comment per ticket up to date without a new comment, and so without an email, at every step. A comment that is gone is a permanent error with `not_found` in its message. Without it, the status is written once and not updated.
- `repo_url` may also return `host` (the host the repository is on, such as `github.com`). The environment builder sends a token made by `mint_run_token` to `github.com` only, so a source whose repositories are not on `github.com` must not say it is.
- `mint_run_token` returns a token limited to one repository that expires in minutes. Intake and runner credentials are separate: reading and creating issues must not need write access to code.
- `get_checks` may add `output` (why it failed, plain text) to a failed check, and `logs_refused: true` when it was not allowed to read the CI logs. It answers `no_ci` only when the repository has no workflow at all and the pull request has no check or status.
- `close_pr` must refuse a pull request of a person or from a fork, and closing twice must be fine.

The GitHub plug-in implements more operations than the guide lists, because the core uses them for the console and for two installs on one repository. Their shapes are in `plugins/source-github/source_github.py` (the table `OPS`), not in the design documents:

| Operation | Called from |
|---|---|
| `claim_repo`, `release_repo`, `takeover_repo` | `ownership.rs` (the claim between two installs) |
| `read_overrides` | `ctx.rs` (the repository's `.tasklane.yml`) |
| `list_pr_feedback` | `feedback.rs` (people's comments on a pull request) |
| `finish_pr` | `sync.rs` (clean-up of an ended ticket) |
| `dispatch_workflow` | `pulls.rs` (the Release to production button) |
| `list_installations`, `app_manifest_convert` | the console's Connections page |

### Agent engine

The documented operations are `describe`, `capabilities` and `run`. The two shipped engines also answer `check` (the console's test button, 150 second limit) and `sweep` (housekeeping asks it to remove sandbox containers a crashed daemon left, older than the longest run). The Claude engine adds `accounts`, `account`, `tool_test`, `tool_discover` and `reference` for the Model accounts and Knowledge pages.

`run` takes a `role`, the ticket, an optional `profile`, a `workspace` (for the roles that read or write code), a `budget` and, by role, a `diff`, a `question` or `feedback`. The roles in the Claude engine are `triage`, `dev`, `reviewer`, `ask`, `duplicate`, `planner`, `steward` and `device`. The results by role:

| Role | Result fields |
|---|---|
| `triage` | `level` (1 to 3), `plan`, `questions` |
| `dev` | `summary` (the core reads the diff from the workspace with `git`; the engine never pushes) |
| `reviewer` | `verdict` (`approve`, `changes` or `escalate`) and `notes` |
| `ask` | `answer` |

Every result also carries `usage` (`tokens_in`, `tokens_out`, `secs`) and `exit_reason` (`ok`, `budget` or `error`). The engine must run `triage`, `reviewer` and `ask` read-only, and `dev` may write only inside `workspace`. It receives no secret except its own model credential, read from its own environment. Budget exhaustion is a normal result, not a crash. The shipped engines also send events for an `ask` run that asks for `"stream": true`, so the console can write the answer as it arrives.

### Chat channel

| Operation | What it does |
|---|---|
| `receive` | A long poll: `{timeout_secs}` returns `{events: [...]}` of kind `message`, `command`, `button`, `joined` or `left`, empty on timeout |
| `send` | `{group, text, html?, buttons?}` returns `{message_id}`. `text` is required and says everything; a plug-in that cannot show `html` ignores it |
| `edit` | Optional. Changes a message `send` made; without `buttons` the message loses its buttons. The core uses it to show an answer where the question was and to answer a button press in place |
| `leave` | `{group}` |

A chat plug-in may serve requests at the same time and answer each by its `id` in any order: `receive` is a long poll, and a reply must not wait for it. Unregistered groups are ignored and left, a button press carries the pressing user's id (the core maps it to a role), and free-text replies never count as approvals.

> **Note:** the design documents also describe a notifier, a device adapter and a memory interface. None of them is started by this release's core. The roadmap says the device tool broker and managed shared memory are not part of the free Community edition.

## Start from the template

[`plugins/_template`](https://github.com/kunci115/tasklane/tree/main/plugins/_template) is a complete, tested ticket source whose tickets live in one JSON file (`FILE_SOURCE_PATH`). It implements the operations that let tasklane read tickets and comment, which is enough to run a repository in `triage` mode.

1. Copy the directory to `plugins/source-yours/` and rename the files.
2. Replace the file access with calls to your tracker's API. Keep the structure: a table of operations, one function each, and a `handle` that turns every failure into an error response.
3. Add the operations a real source needs (the groups above).
4. Write tests that talk to the program over standard input and output with a fake of your tracker's API; see `plugins/source-github/test_source_github.py`. CI runs `python -m unittest discover` in every directory under `plugins/`.

A first check by hand needs no tasklane at all:

```bash
echo '{"id": 1, "op": "describe"}' | python3 plugins/source-yours/source_yours.py
```

## Register it

```bash
export TASKLANE_SOURCE_CMD="python3 -I /opt/tasklane/plugins/source-yours/source_yours.py"
export TASKLANE_SOURCE_ENV=YOURS_TOKEN,YOURS_URL      # the only variables it will see
export TASKLANE_SOURCE_NAME=yours                     # how repositories are labelled in the database
```

The command is split on whitespace, with no quoting. An engine or a chat plug-in is registered the same way with `TASKLANE_ENGINE_*` and `TASKLANE_CHAT_*`. Then run `tasklane doctor`: it starts the plug-in, calls `describe` and says if it does not answer. `/readyz` also answers 503 while a plug-in does not answer `describe`.

> **Warning:** setting `TASKLANE_SOURCE_ENV` or `TASKLANE_ENGINE_ENV` replaces the default list. Write the default names out again and add yours (see [Configuration Reference](Configuration-Reference)).

## What a good plug-in does

- **Conditional requests** where the source allows them, so an unchanged source costs almost nothing: `list_changes` returns the same cursor and no items.
- **Short-lived, narrow credentials.** `mint_run_token` returns a token for one repository that expires in minutes.
- **Atomic writes** for anything it stores, so a crash never leaves a half-written file.
- **Stays within its limits:** size limits on the text it accepts, timeouts on every call it makes, and no following of redirects to other hosts.
- **The standard library only**, if you can. The shipped plug-ins use only the Python standard library.

## Contributing one

A new ticket source (Gitea, Jira, ...) or agent engine is the most useful contribution. Open an issue first to say which one so work is not duplicated, include tests, and add a short section to the operations guide on what to set and what you verified against the real service ([Development](Development), [Support and Community](Support-and-Community)).

## See also

- [Architecture](Architecture) for where plug-ins sit in the process
- [Agents and Sandbox](Agents-and-Sandbox) for the Claude and generic engines
- [Chat and Telegram](Chat-and-Telegram) for the chat plug-in in use

Source of truth in the repository: [docs/plugins.md](https://github.com/kunci115/tasklane/blob/main/docs/plugins.md), [docs/design/05-plugin-protocol.md](https://github.com/kunci115/tasklane/blob/main/docs/design/05-plugin-protocol.md), [docs/design/06-plugin-operations.md](https://github.com/kunci115/tasklane/blob/main/docs/design/06-plugin-operations.md), [plugins/_template](https://github.com/kunci115/tasklane/tree/main/plugins/_template), [crates/tasklane-orchestrator/src/host.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/host.rs).
