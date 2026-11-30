# Troubleshooting

This page lists the problems people meet first and what to do about each. Start with the three places that hold the facts: `tasklane doctor` (checks an installation without starting it), the daemon log, and the ticket page in the console (its timeline and the reason a ticket stopped). Messages quoted here are the ones the code prints; if yours differs, search the log for the first line that mentions a setting name.

## Where to look first

| Place | What it tells you | How |
|---|---|---|
| `tasklane doctor` | Database, migrations, `git`, data directory, both plug-ins, Docker, public address | `docker compose -f docker-compose.prod.yml exec tasklane tasklane doctor` |
| The daemon log | Start-up lines, `sync:`, `reaper:`, `develop: ticket N waits, ...`, plug-in errors. It holds ticket and job ids, not secrets | `docker compose -f docker-compose.prod.yml logs tasklane` |
| **Health & setup** page | The connection checks, the work queue, the Results table, the disk card | Console |
| The ticket page | The timeline, the reason a ticket stopped (shown only here, never on the public issue), the **Live agent log** | Console |
| **Activity** page | The audit log: who approved, retried, stopped, changed a setting | Console |

## What `tasklane doctor` checks

Each line starts with `ok`, `warn` or `FAIL`. Any `FAIL` makes the command exit with code 1 and print "Fix the lines marked FAIL, then run this again."; otherwise it prints "No problems that stop tasklane from starting."

| Check | A `FAIL` or `warn` means |
|---|---|
| `database` | The URL does not connect: check `TASKLANE_DATABASE_URL` and that Postgres is running |
| `migrations` | `warn`: none applied yet. They are applied when the daemon starts, or run `tasklane migrate` |
| `git` | `git` is not on `PATH` |
| `data directory` | The data directory is not writable by the user the daemon runs as |
| `ticket source plug-in`, `agent engine plug-in` | The command could not start (check the command and that the program is installed), or it started and did not answer `describe` |
| `docker` | Only checked when the engine's environment has `TASKLANE_SANDBOX=docker`: the Docker CLI does not answer, so check that the socket is mounted |
| `agent sandbox` | `warn`: no Docker sandbox in the environment. If you chose one in the console (Connections) this is expected; the agent refuses to run until one is chosen |
| `public address` | `warn`: `TASKLANE_PUBLIC_URL` is not set (fine for a local try: GitHub cannot send webhooks, so tasklane polls) or is not `https` |

A fresh install through `docker-compose.prod.yml` tested for alpha.5 reports "45 applied" migrations and exactly two warnings (no Docker sandbox chosen, no public address set).

## The daemon does not start

The daemon prints `tasklane: <message>` and exits with code 1.

| Message | Cause and fix |
|---|---|
| `TASKLANE_DATABASE_URL is required` | Set it. With Docker Compose the file builds it from `POSTGRES_PASSWORD` |
| `set POSTGRES_PASSWORD first` | Docker Compose refuses to start without `POSTGRES_PASSWORD`; `export POSTGRES_PASSWORD=$(openssl rand -hex 16)` |
| `TASKLANE_ADMIN_TOKEN: must be at least 24 characters` or `looks too repetitive; use a long random string` | Use a long random token, or leave the setting unset and let tasklane generate one |
| `TASKLANE_ROLE: "x" is not one of web, worker, all` | Fix the value |
| `<NAME>: "abc" is not a valid number` | A numeric setting holds something else |
| `TASKLANE_SOURCE_CMD is required` or `TASKLANE_ENGINE_CMD is required` | The command is empty. The image sets both; outside the image set them (see [Configuration Reference](Configuration-Reference)) |
| `TASKLANE_JWT_SECRETS: ...`, `TASKLANE_JWT_REPOS: ...` | The report-button settings are malformed, or an app has repositories but no secret ([Reports from Your Apps](Reports-from-Your-Apps)) |
| `TASKLANE_MCP_KNOWLEDGE_URL: must be an http:// address on this machine ...` | The GBrain gateway must be on this machine ([GBrain Optional Memory](GBrain-Optional-Memory)) |
| `TASKLANE_MCP_NOTES_KEY_FILE: is required when TASKLANE_MCP_NOTES_URL is set ...` (or the reverse) | Set both or neither |
| `the watermarks must satisfy TASKLANE_GC_SOFT_GB > TASKLANE_GC_HARD_GB > TASKLANE_GC_CRITICAL_GB` | Fix the disk cleaner limits |
| The operating system's "address in use" error | A second daemon, or another program, holds `TASKLANE_BIND`. The daemon binds before it claims any job, so a second daemon stops here |

## Signing in

- **First start.** The admin token is printed once in the log (a banner starting "First start. Sign in to the console with this admin token") and kept in `/data/secrets/admin_token` in the image. `docker compose -f docker-compose.prod.yml logs tasklane` shows the banner again for as long as the log is kept.
- **Lost the admin token.** Read the file above. If you changed the token under **My account**, only a hash is kept and that new token is the only admin token; if you lost it, delete the row `admin_token_hash` from the table `sync_state` in the database, and the token from the environment or the stored file works again. Changing the admin token ends every other admin session.
- **"Too many wrong tokens. Try again in a few minutes."** Five wrong tokens from one address lock that address for five minutes; 50 wrong tokens from everybody lock the sign-in for five minutes. Behind a proxy on a private address the first `X-Forwarded-For` address counts.
- **A person cannot see Settings, People or Connections.** Those pages are for owners. A member sees Overview, Live map, Tickets, Pull requests, Ask the AI and My account ([The Console](The-Console)).
- **A device signs out.** A session ends 30 days after it was last used; signing out, removing a person or changing the admin token ends it earlier.
- **The console is not reachable from another machine.** `docker-compose.prod.yml` publishes the port on `127.0.0.1` only. Put a TLS reverse proxy in front and set `TASKLANE_PUBLIC_URL` ([Getting Started](Getting-Started)).

## Nothing happens after connecting GitHub

1. Open **Repositories**. A repository in `watch` mode is only watched. New repositories start in `triage` (archived ones in `watch`).
2. The first poll only sets a baseline, so issues older than the connection are **not** imported. Press **Import open issues** on the repository's card, or open a new issue.
3. Check the log for `sync:` lines. Without a public `https` address GitHub cannot deliver webhooks and tasklane polls every `TASKLANE_SYNC_SECS` (60) seconds.
4. If the card says **Handled by another tasklane install**, another install claimed the repository first; press **Take over** only if that is what you want ([Operations](Operations)).
5. If a repository is missing, check that the GitHub App is installed on it. A repository the source no longer lists is archived on the next sync, and the page hides archived ones unless you press **Show archived**.

## A ticket does not move

| What you see | Why, and what to do |
|---|---|
| Waiting in **Needs you** | A person has to approve, answer a question or decide a duplicate. The ticket page says which ([Autonomy and Approvals](Autonomy-and-Approvals)) |
| The menu shows `Paused` | Someone pressed **Pause all work**; **Resume work** starts it again. Running jobs finish their current step |
| `queued` and nothing starts | One development run at a time by default (`TASKLANE_MAX_DEV`); no new run while 5 pull requests wait for CI (`TASKLANE_MAX_IN_CI`); the memory or disk floor is short (the log says `develop: ticket N waits, only X MB of memory is available (needs 8192)`); the disk cleaner's hard watermark holds new runs; or the ticket waits for a ticket it depends on. None of these use an attempt or fail the ticket |
| The agent says every model account is used up | The log says `job N (kind): model accounts used up, waiting Ns`. Jobs wait without using an attempt and start again when an account recovers (a limited account sleeps 30 minutes, a refused one a day). Add an account under **Model accounts** |
| The agent refuses to run | The engine reports "refusing to run without a sandbox: set TASKLANE_SANDBOX=docker, or set TASKLANE_ALLOW_UNSANDBOXED=1 ...". Choose **Docker sandbox** in Connections ([Agents and Sandbox](Agents-and-Sandbox)). With the Docker sandbox the engine also needs `TASKLANE_SANDBOX_NETWORK` and `TASKLANE_SANDBOX_IMAGE` |
| In the Docker sandbox, `docker` does not answer | The socket is not mounted. Start with `docker-compose.sandbox.yml` and `DOCKER_GID` set to the socket's group id |
| No pull request appears and the issue is in a `watch` repository | `watch` never works on a ticket. Switch the repository to `triage` or `full` |
| Failed: a person is needed | The ticket page shows the reason. **Try again** resets the counters and gives a fresh token budget; **Close it** ends it |

## Reasons a ticket stops

These are the messages the code writes on a failed ticket (the console shows them; the public issue only says that a person is needed).

| Reason, in short | What it means |
|---|---|
| "development was tried N times without a mergeable result" | Three attempts used. Say more in the issue, then **Try again** |
| "the development agent was sent back to fix the pull request and changed nothing" | The agent made no change when asked to fix something. Look at what was asked, fix it by hand or say more in the issue |
| "the reviewer still sees a problem after N rounds of changes" | The review loop ended with a bug, security problem or ticket mismatch a person must judge |
| "<reason> (N runs)" from CI | CI stayed red until the CI runs were used up. If the source cannot read the CI logs the message adds a hint: give the GitHub App **Actions: Read** |
| "CI stayed pending for more than N seconds" | The checks never finished (`TASKLANE_CI_TIMEOUT_SECS`, default 3600) |
| "commit ... is not both approved by a reviewer and passed by CI, so it is not merged" | tasklane merges only a commit that was reviewed and went green; a retry goes back through review and CI |
| "the merge was refused three times" | A check tasklane cannot see may be required, or the branch keeps changing. A repository that merges through GitHub's merge queue also fails with a clear message: the queue is not supported |
| "the ticket used N model tokens ..., over its budget" | `TASKLANE_MAX_TOKENS_PER_TICKET` (default 3,000,000, cost-weighted). **Try again** gives a fresh budget |
| "the pull request conflicts with `base` ..." | A conflict that editing text cannot resolve (a deleted or binary file), or markers left in a file. Resolve it by hand and retry |
| "the GitHub App may not run workflows ..." | The **Release to production** button starts the repository's promote workflow, which needs the App's **Actions: Read and write** permission, accepted on the installation |
| A push that changes `.github/workflows` is refused | GitHub itself refuses a push of workflow files without the **Workflows** permission; tasklane reports it instead of retrying. A repository made by **New project** has a `.tasklane.yml` that keeps `.github/` behind a person |

## Memory, disk and the cleaner

- The Health page **Disk** card shows free space and state (`ok`, `soft`, `hard`, `critical`). At `hard`, new development runs wait.
- The cleaner ships in `dry` mode and deletes nothing until `TASKLANE_GC=on`. See [Operations](Operations) for what it may and may not delete.
- A CI job that runs a database as a service container can leave an anonymous Docker volume behind each time, which fills a build host over days. Set `TASKLANE_GC_LEFTOVER_VOLUME_HOURS` so the cleaner takes unused anonymous volumes by itself.

## Chat and apps

- Telegram problems (no card, the bot ignores a group): see [Chat and Telegram](Chat-and-Telegram).
- A report from an app returns `401`, `403` or `429`: see the status codes in [Reports from Your Apps](Reports-from-Your-Apps).
- A person's AI tool gets `401` or `403`: see the limits and errors in [MCP for Developers](MCP-for-Developers).

## Asking for help

Open a GitHub issue ([Support and Community](Support-and-Community)). Include the tasklane version (the image tag, or the `version` line of `Cargo.toml` in your checkout), the output of `tasklane doctor`, the relevant log lines, and what you expected. Remove tokens, keys and the admin token first. Report a security problem privately, not in an issue.

## See also

- [Operations](Operations) for health endpoints, metrics and the watchdog
- [Configuration Reference](Configuration-Reference) for every setting
- [FAQ](FAQ) for short answers

Source of truth in the repository: [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-server/src/doctor.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/doctor.rs), [crates/tasklane-server/src/config.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/config.rs), [crates/tasklane-orchestrator/src/steps](https://github.com/kunci115/tasklane/tree/main/crates/tasklane-orchestrator/src/steps).
