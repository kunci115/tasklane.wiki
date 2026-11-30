# Configuration Reference

Every environment setting tasklane reads, grouped by area, with its default, an example and what it does. A normal install needs only `POSTGRES_PASSWORD` (for Docker Compose); everything else, including the GitHub App and the agent's key, is set up in the console. Use environment settings for automated setups. Where the same thing is set in both places, **the environment wins** over what the console saved. The daemon refuses to start with a clear message when a required value is missing, a number is not a number, or a value is weak. This page was built from `crates/tasklane-server/src/config.rs`, the other places that read the environment, and `docs/operations.md`.

## How settings are read

- A value is trimmed; an empty value counts as unset.
- A number that does not parse stops the start ("is not a valid number"). Where a range is given, a value outside it is **clamped** to the range, not refused.
- Switches are strict about the value that turns them on: `1` for `TASKLANE_ALLOW_NO_CHECKS`, `TASKLANE_DUPLICATE_MODEL`, `TASKLANE_METRICS_OPEN` and `TASKLANE_ALLOW_UNSANDBOXED`; `off` for `TASKLANE_ATTRIBUTION`, `TASKLANE_CLEANUP` and `TASKLANE_AUTO_RESUME`. Any other value leaves the default.
- A token setting shorter than 16 characters (`TASKLANE_METRICS_TOKEN`, `TASKLANE_ALERT_SECRET`, `TASKLANE_SIEM_TOKEN`) is **ignored**, and the endpoint stays off.
- **Plug-ins inherit nothing.** Each plug-in is started with only `PATH` and the variables named in its own list (`TASKLANE_SOURCE_ENV`, `TASKLANE_ENGINE_ENV`, `TASKLANE_CHAT_ENV`). A variable a plug-in reads (see below) does nothing unless it is named in that list. Setting a list **replaces** its default, so write the default names out again and add yours.

The default lists:

```text
TASKLANE_SOURCE_ENV=GITHUB_APP_ID,GITHUB_APP_PRIVATE_KEY_FILE,GITHUB_INSTALLATION_ID,GITHUB_WEBHOOK_SECRET,GITHUB_ORG,GITHUB_API_URL
TASKLANE_ENGINE_ENV=ANTHROPIC_API_KEY,CLAUDE_CODE_OAUTH_TOKEN,TASKLANE_ALLOW_UNSANDBOXED,TASKLANE_SANDBOX,TASKLANE_SANDBOX_IMAGE,TASKLANE_SANDBOX_NETWORK,TASKLANE_SANDBOX_PROXY,TASKLANE_SANDBOX_CLAUDE_BIN,TASKLANE_CLAUDE_BIN,TASKLANE_CLAUDE_POOL_FILE,TASKLANE_CLAUDE_COOLDOWN_SECS
```

`TASKLANE_CHAT_ENV` has no default (chat is off unless you set `TASKLANE_CHAT_CMD`). The engine variables `TASKLANE_ENGINE_CONCURRENCY`, `TASKLANE_SANDBOX_MEMORY`, `TASKLANE_SANDBOX_PIDS`, `TASKLANE_SANDBOX_CPUS` and `TASKLANE_DOCKER_BIN` are **not** in the default list: add them to `TASKLANE_ENGINE_ENV` to use them.

## Core

| Setting | Default | Example | Effect |
|---|---|---|---|
| `TASKLANE_DATABASE_URL` | none, **required** | `postgres://tasklane:<password>@db:5432/tasklane` | The Postgres URL (Postgres 14+). Migrations run on start |
| `TASKLANE_ADMIN_TOKEN` | generated on first start | 24+ random characters | Signs in to the console. At least 24 characters and at least 8 different ones. If unset, a 48-character token is generated on first start, printed once and kept in `<data dir>/secrets/admin_token`. A token changed in the console replaces it (its hash is kept; deleting the row `admin_token_hash` from `sync_state` brings the environment token back) |
| `TASKLANE_BIND` | `127.0.0.1:8080` (the image: `0.0.0.0:8080`) | `0.0.0.0:8080` | Listen address. A `worker` process listens only if this is set |
| `TASKLANE_ROLE` | `all` | `web` | `all`, `web` or `worker` (see [Operations](Operations)). Anything else stops the start |
| `TASKLANE_DATA_DIR` | `./data` (the image: `/data`) | `/data` | Git mirrors and worktrees, the `secrets` folder, live agent logs. Keep it on a volume |
| `TASKLANE_PUBLIC_URL` | none | `https://tasklane.example.com` | The address people use. `https://` marks the session cookie `Secure` and lets the one-click App ask for webhooks; used in Telegram links and the MCP token page. A trailing slash is dropped |
| `TASKLANE_DRAIN_SECS` | 120 (5 to 3600) | `120` | On `SIGTERM` or Ctrl-C the daemon stops claiming jobs and waits this long for running ones, then hands the rest back to the queue without using an attempt. Keep the container's stop grace period above it |
| `TASKLANE_HIDDEN_REPOS` | none | `acme/legacy,acme/sandbox` | Full repository names kept out of the lists and the live map. Read once at start |
| `TASKLANE_INSTANCE_NAME` | the machine's host name | `build-1` | The name of this install in the ownership claim on a repository (letters and digits, up to 20) |
| `TASKLANE_SOURCE_NAME` | `github` | `github` | The name under which the ticket source's repositories are stored |

## Plug-ins

| Setting | Default | Example | Effect |
|---|---|---|---|
| `TASKLANE_PLUGIN_DIR` | `/opt/tasklane/plugins` | `/opt/tasklane/plugins` | Where the default commands look for the shipped plug-ins |
| `TASKLANE_SOURCE_CMD` | `python3 -I <plugin dir>/source-github/source_github.py` | `python3 -I /opt/tasklane/plugins/source-gitlab/source_gitlab.py` | Command that starts the ticket-source plug-in, split on spaces |
| `TASKLANE_ENGINE_CMD` | `python3 -I <plugin dir>/engine-claude/engine_claude.py` | `python3 -I /opt/tasklane/plugins/engine-cli/engine_cli.py` | Command that starts the agent-engine plug-in |
| `TASKLANE_CHAT_CMD` | none (chat off) | `python3 -I /opt/tasklane/plugins/chat-telegram/chat_telegram.py` | Command that starts the chat plug-in |
| `TASKLANE_SOURCE_ENV`, `TASKLANE_ENGINE_ENV`, `TASKLANE_CHAT_ENV` | see above | `TELEGRAM_BOT_TOKEN` | Comma-separated names of the variables passed to that plug-in |

## GitHub, GitLab and Telegram plug-ins

These are read by the plug-ins, so they must be named in the matching `*_ENV` list. The GitHub ones are filled in by the console's one-click connection unless you set them here.

| Setting | Default | Effect |
|---|---|---|
| `GITHUB_APP_ID` | from the console | App id (the JWT issuer) |
| `GITHUB_APP_PRIVATE_KEY_FILE` | from the console | Path to the App's PEM private key (`openssl` must be on `PATH`) |
| `GITHUB_INSTALLATION_ID` | found by itself | The installation; optional |
| `GITHUB_WEBHOOK_SECRET` | from the console | Secret for `X-Hub-Signature-256` |
| `GITHUB_ORG` | none | Ignore repositories and services of other owners |
| `GITHUB_API_URL` | `https://api.github.com` | API base |
| `GITLAB_URL` | `https://gitlab.com` | GitLab address; the plug-in never follows links to another host |
| `GITLAB_TOKEN` | none | A group or project (or bot) access token with scope `api`, role Developer |
| `GITLAB_WEBHOOK_SECRET` | none | The secret token set on the webhook (`X-Gitlab-Token`) |
| `GITLAB_GROUP` | none | Only projects under this group |
| `TELEGRAM_BOT_TOKEN` | none | The bot token (a secret; never printed) |
| `TELEGRAM_API_URL` | `https://api.telegram.org` | Bot API address (tests point it elsewhere) |
| `TELEGRAM_SKIP_BACKLOG` | off | `1` drops messages older than the process start |
| `FILE_SOURCE_PATH` | none | Used by the template plug-in `plugins/_template`: the JSON file of tickets |

## Agent and sandbox

| Setting | Default | Effect |
|---|---|---|
| `ANTHROPIC_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN` | none (usually saved from the console) | The model credential: an API key, or a subscription token from `claude setup-token`. Forwarded to the CLI, never printed |
| `TASKLANE_SANDBOX` | unset (`none`) | `docker` runs every role in a container. The engine refuses to run without it or `TASKLANE_ALLOW_UNSANDBOXED=1` |
| `TASKLANE_ALLOW_UNSANDBOXED` | off | Exactly `1`: run without a sandbox, on a host that holds nothing else |
| `TASKLANE_SANDBOX_IMAGE` | none | An image containing the `claude` CLI (`tasklane-sandbox`). Required in Docker mode; also the base of prepared environments and never deleted by the cleaner |
| `TASKLANE_SANDBOX_NETWORK` | none | The Docker network the container joins. Required in Docker mode (`bridge`, or `tasklane-agent`) |
| `TASKLANE_SANDBOX_PROXY` | none | `http://host:port` of the egress proxy (for example `http://tasklane-egress:3128`). Needed for the preview and the browser |
| `TASKLANE_SANDBOX_CLAUDE_BIN` | `claude` | The CLI path inside the image |
| `TASKLANE_SANDBOX_MEMORY`, `TASKLANE_SANDBOX_PIDS`, `TASKLANE_SANDBOX_CPUS` | `2g`, `256`, `2` | Container limits (add to `TASKLANE_ENGINE_ENV`) |
| `TASKLANE_ENGINE_CONCURRENCY` | 1 (1 to 8) | Agent runs the engine executes at once, never one ticket twice (add to `TASKLANE_ENGINE_ENV`) |
| `TASKLANE_CLAUDE_BIN` | `claude` | The CLI to run outside Docker (tests point it at a fake) |
| `TASKLANE_CLAUDE_POOL_FILE` | `<data dir>/secrets/claude-accounts.json` | The list of model accounts (the Model accounts page). Set it yourself without the Docker image |
| `TASKLANE_CLAUDE_COOLDOWN_SECS` | 1800 (60 to 86400) | How long an account that hit its usage limit sleeps; a refused credential sleeps a day |
| `TASKLANE_DOCKER_BIN` | `docker` | The Docker client used by the engine and by the daemon's environment builder (add to `TASKLANE_ENGINE_ENV` for the engine) |
| `TASKLANE_CLI_COMMAND` | none | Generic engine: the agent's command, with the prompt on stdin (`{prompt}` as one argument passes it as an argument) |
| `TASKLANE_CLI_COMMAND_READONLY` | the command above | Generic engine: command for triage, review, ask and duplicate |
| `TASKLANE_CLI_NAME` | the program name | Generic engine: a label shown in the console |
| `TASKLANE_CLI_CREDENTIALS` | none | Generic engine: names of the variables the agent needs (for example `OPENAI_API_KEY`), passed to the container by name |
| `EGRESS_ALLOW` | `api.anthropic.com` | A compose variable: hosts the egress proxy tunnels HTTPS to (the proxy reads it as `ALLOW`; it also reads `LISTEN`, default `0.0.0.0:3128`, and `REQUEST_TIMEOUT`, default 30 seconds) |

## Work, time and cost limits

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_WORKERS` | 2 (min 1) | Parallel workers in a process that runs jobs |
| `TASKLANE_MAX_DEV` | 1 (min 1) | Development runs at once. Raise it only after you measure your CI capacity |
| `TASKLANE_MAX_IN_CI` | 5 (min 1) | No new development starts while this many pull requests wait for CI |
| `TASKLANE_MAX_TOKENS_PER_TICKET` | 3,000,000 (min 10,000) | Model tokens (cost-weighted) one ticket may use across all its runs. Past it the ticket goes to `failed` |
| `TASKLANE_DEV_TIMEOUT_SECS` | 1800 (60 to 86,400) | Wall time of one development run; past it the run is stopped and counts as an attempt |
| `TASKLANE_CI_TIMEOUT_SECS` | 3600 (60 to 172,800) | How long a pull request's checks may stay pending before the ticket fails |
| `TASKLANE_MIN_FREE_MEM_MB` | 8192 | A new development run waits while less memory is available. 0 turns the check off |
| `TASKLANE_MIN_FREE_DISK_GB` | 20 | The same for free disk where checkouts live. 0 turns it off |
| `TASKLANE_SYNC_SECS` | 60 (min 5) | Polling interval of the source sync backstop |
| `TASKLANE_RETENTION_DAYS` | 365 (min 7) | Audit rows older than this are deleted; finished jobs are deleted after 30 days |
| `TASKLANE_USER_DAILY_LIMIT` | 10 | Tickets one reporter may make a day (chat `/task`, the report button, **Create the issue** on Ask the AI) |

## Behaviour switches

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_ALLOW_NO_CHECKS` | off | `1` treats a pull request with no CI checks as green, even in a repository that has workflows |
| `TASKLANE_ATTRIBUTION` | on | `off` stops naming who requested and approved a change (commit trailers, pull request line, credit) |
| `TASKLANE_CLEANUP` | on | `off` stops closing the pull request and removing the branch of an ended ticket. Documented in the changelog only |
| `TASKLANE_AUTO_RESUME` | on | `off` stops watching failed tickets (resuming one when a person's fix is green, closing one whose pull request a person merged). Documented in the changelog only |
| `TASKLANE_DUPLICATE_MODEL` | off | `1` also asks the model whether a new ticket repeats one of the 30 most recent tickets of the repository; it can only name a listed ticket and a person decides |

## Reports, alerts, audit and metrics

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_JWT_SECRETS` | none | `name:secret,name:secret`, one per app that embeds the report button (secrets 16+ characters, names 1 to 32 letters, digits, `-`, `_`). Without it the report endpoint refuses everyone. See [Reports from Your Apps](Reports-from-Your-Apps) |
| `TASKLANE_JWT_REPOS` | none | `name=owner/repo+owner/repo,name=owner/repo`: the repositories each app's reports may go to. An app with a secret and no entry reports nowhere |
| `TASKLANE_PLATFORM_DAILY_LIMIT` | 200 (1 to 100,000) | Reports one app may make a day, whoever the reporters are |
| `TASKLANE_ALERT_SECRET` | none | Turns on `POST /api/v1/alerts` (16+ characters). See [Security Pipeline](Security-Pipeline) |
| `TASKLANE_SIEM_TOKEN` | none | Turns on `GET /api/v1/audit`, the hash-chained audit export (16+ characters, bearer token) |
| `TASKLANE_METRICS_TOKEN` | none | Turns on `/metrics` (16+ characters, `Authorization: Bearer <token>`). Without it, and without the next setting, the endpoint does not exist |
| `TASKLANE_METRICS_OPEN` | off | `1` serves `/metrics` to anybody who can reach the port; the token is then not used. Only for a network you trust |

## MCP and GBrain

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_MCP_KNOWLEDGE_URL` | none | `http://` address of a context gateway **on this machine** (`127.0.0.1`, `localhost` or `[::1]`). Set: the tools `knowledge_search`, `knowledge_recall` and `knowledge_page` exist. Any other address stops the start |
| `TASKLANE_MCP_NOTES_URL`, `TASKLANE_MCP_NOTES_KEY_FILE` | none | Together or not at all: the note gateway's address and the file that holds its key. Set: the tool `knowledge_note` exists. The key file is read on each note |

See [GBrain Optional Memory](GBrain-Optional-Memory). The gateway's own `GATEWAY_*` settings are listed there.

## Prepared environments

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_ENV_NETWORK` | none | The internal Docker network environments are built on. With the next setting it turns the feature on |
| `TASKLANE_ENV_PROXY` | none | The allowlist proxy on that network, `http://host:port` |
| `TASKLANE_ENV_BUILD_SECS` | 600 (30 to 7200; outside is an error) | Time limit of one build |
| `TASKLANE_ENV_MAX_GB` | 3 (1 to 50; outside is an error) | Size limit of one image |
| `TASKLANE_ENV_PRIVATE_MODULES` | on | `off` (or `0`, `false`, `no`) stops a Go build from fetching a module of another repository of the same owner with a read-only token |

See [Prepared Environments](Prepared-Environments).

## Disk cleaner and steward

| Setting | Default | Effect |
|---|---|---|
| `TASKLANE_GC` | `dry` | `off`, `dry` (plan and store the plan, delete nothing) or `on` |
| `TASKLANE_GC_KEEP_TAGS` | 5 (min 1) | Newest tags kept per image repository |
| `TASKLANE_GC_MIN_AGE_DAYS` | 7 | An image younger than this is never deleted |
| `TASKLANE_GC_PROTECT` | none | Comma list of image globs never deleted: `repo` (every tag) or `repo:tag`, `*` matches anything. Also matched against volume names |
| `TASKLANE_GC_VOLUME_PATTERNS` | none | Comma list of globs of named volumes that may be deleted when unused and old enough (`*_db-data`). Empty: named volumes are only reported |
| `TASKLANE_GC_VOLUME_MIN_AGE_DAYS` | 7 | A volume younger than this is never deleted |
| `TASKLANE_GC_LEFTOVER_VOLUME_HOURS` | 0 (off) | An anonymous volume that no container has and that is older than this many hours is cleaned in every pass, without an approval |
| `TASKLANE_GC_CACHE_CAP_GB` | 30 | Docker build cache above this size is pruned, oldest first |
| `TASKLANE_GC_CACHE_UNTIL_HOURS` | 168 | Only cache entries older than this are pruned |
| `TASKLANE_GC_SOFT_GB`, `TASKLANE_GC_HARD_GB`, `TASKLANE_GC_CRITICAL_GB` | 100, 50, 20 | Free-space watermarks; they must satisfy soft > hard > critical or the start fails |
| `TASKLANE_GC_HYSTERESIS_GB` | 10 | A state goes back down only this far above its limit |
| `TASKLANE_GC_CHECK_SECS` | 300 (min 5) | How often free space is read |
| `TASKLANE_GC_EVERY_SECS` | 3600 (min 60) | How often a pass runs when nothing made it run sooner |
| `TASKLANE_GC_PAUSE_MS` | 500 | Pause after each delete |
| `TASKLANE_GC_DF_PATH` | the data directory | The path whose filesystem counts as "the disk" |
| `TASKLANE_OPS_REPO` | none | `owner/repo` of the operations repository. Set: a cleanup that finds something opens an issue there and waits for the approval its level asks for |
| `TASKLANE_GC_AUTO_GB` | 20 | The most a plan may free and still be level 1. Used only with `TASKLANE_OPS_REPO` |
| `TASKLANE_STEWARD` | `off` | `on` turns on the steward review of cleanup plans and, with `TASKLANE_OPS_REPO`, a daily operations report |
| `TASKLANE_STEWARD_SECS` | 120 (5 to 1800) | How long one steward run may take |
| `TASKLANE_REPORT_HOUR` | 7 (0 to 23) | The hour, on the daemon machine's clock, after which the daily report is made |

## Tools and scripts

| Setting | Where | Effect |
|---|---|---|
| `TASKLANE_URL` | Watchdog | Where the daemon answers (default `http://127.0.0.1:8080`) |
| `WATCHDOG_CHATS`, `WATCHDOG_DISK_PATH`, `WATCHDOG_MIN_FREE_GB`, `WATCHDOG_BACKUP_DIR`, `WATCHDOG_BACKUP_MAX_HOURS`, `WATCHDOG_STATE`, `WATCHDOG_FAILS`, `WATCHDOG_REMIND_HOURS`, `WATCHDOG_METRICS`, `WATCHDOG_METRICS_TOKEN`, `WATCHDOG_QUEUE_MINUTES`, `WATCHDOG_GC_HOURS`, `WATCHDOG_TOKENS_24H` | Watchdog | Listed in [Operations](Operations) |
| `GATEWAY_*` | GBrain context gateway | Listed in [GBrain Optional Memory](GBrain-Optional-Memory) |
| `TASKLANE_OBSCURA_BIN`, `TL_BROWSER_PORT`, `TL_BROWSER_MAX_CALLS`, `TL_BROWSER_MAX_REPLY` | Inside the sandbox image | Set by tasklane for the preview and the browser wrapper (`obscura` binary, preview port, 300 calls, 60,000 characters of answer) |
| `TASKLANE_EVAL_ENGINE`, `TASKLANE_ENV_FILE` | `evals/run_evals.py`, `contrib/evals-live/run.sh` | The engine command for the evaluation runner; the daemon's environment file for the live run |
| `TASKLANE_TEST_DATABASE_URL`, `TASKLANE_REQUIRE_DB` | Tests | A Postgres superuser URL for the integration tests; `1` makes a missing database a failure. See [Development](Development) |

## Docker Compose variables

| Variable | Used by | Effect |
|---|---|---|
| `POSTGRES_PASSWORD` | `docker-compose.prod.yml` | **Required.** The database password; the compose file refuses to start without it |
| `TASKLANE_PUBLIC_URL` | `docker-compose.prod.yml` | Passed to the daemon (empty by default) |
| `DOCKER_GID` | `docker-compose.sandbox.yml` | **Required** for that overlay: the group id of the Docker socket (`stat -c %g /var/run/docker.sock`; on macOS Docker Desktop `0`) |
| `INSTALL_OBSCURA`, `OBSCURA_SHA256` | `docker-compose.sandbox.yml` | Build arguments of the sandbox image: install Obscura only with the checksum you reviewed |
| `EGRESS_ALLOW` | `docker-compose.egress.yml` | Hosts the egress proxy allows (default `api.anthropic.com`) |
| `CLAUDE_CODE_VERSION`, `DOCKER_CLI_VERSION` | `Dockerfile` | Build arguments: the Claude Code CLI version (default `latest`) and the Docker client (27.3.1) |

A `.env` file next to the compose file is passed to the container (`env_file`, optional), so advanced settings can go there; see `.env.example`.

## See also

- [Operations](Operations) for what the cleaner, the watchdog and the roles do
- [Getting Started](Getting-Started) for a first run with almost no settings
- [Troubleshooting](Troubleshooting) for messages at start

Source of truth in the repository: [crates/tasklane-server/src/config.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/config.rs), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [.env.example](https://github.com/kunci115/tasklane/blob/main/.env.example), [plugins/engine-claude/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/engine-claude/README.md), [plugins/source-github/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/source-github/README.md), [plugins/chat-telegram/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/chat-telegram/README.md).
