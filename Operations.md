# Operations

This page is for whoever keeps tasklane running: the process roles and how to restart without taking the console down, backup and restore, upgrades, the health endpoints and `/metrics`, the Health page numbers, the watchdog, the disk cleaner and its approval flow, capacity limits, running two installs, and where the logs are. Every setting named here is listed with its default in [Configuration Reference](Configuration-Reference).

## What runs

tasklane is one daemon plus Postgres. The daemon is one binary (`tasklane`) with three commands: `tasklane serve` (the default), `tasklane migrate` (apply the migrations and exit) and `tasklane doctor` (check an installation without starting it). Migrations also run when the daemon starts. The loops inside it, by what they do:

| Loop | How often | Runs in |
|---|---|---|
| Workers claim and run jobs (`TASKLANE_WORKERS`, default 2) | Immediately; an idle worker looks again every 2 seconds | Every process that runs jobs |
| The reaper returns jobs whose lease ran out | Every 30 seconds | Every process that runs jobs |
| Source sync (webhook is the fast path); each pass also settles tickets whose issue was closed, ended tickets (pull request and branch cleanup after 10 minutes), failed tickets, merged tickets and release tags | Every `TASKLANE_SYNC_SECS` (default 60, minimum 5) | The leader |
| Pull-request feedback | Every 2 minutes | The leader |
| Housekeeping (leftover checkouts, stale tickets, pruning old rows) | Every hour | The leader |
| Status comments (one living comment per ticket) | Every 5 seconds | The leader |
| The chat bridge | Continuously | The leader |
| The disk cleaner | Every 5 minutes it reads free space; a pass at least hourly | The process that holds its lock |
| Prepared environments | Every 20 seconds | Every process that runs jobs |

The **leader** is whichever process holds a Postgres advisory lock on a connection of its own. If it exits or loses its connection, Postgres releases the lock and another process takes over within seconds (a waiting process tries every 3 seconds; the leader checks its connection every 5).

## Process roles and restarting without downtime

`TASKLANE_ROLE` sets what a process does:

| Role | What it does |
|---|---|
| `all` (default) | Console, API, webhooks and jobs in one process |
| `web` | Console, API and webhooks only. Claims no job, runs no background loop, takes no lock, so it restarts in seconds |
| `worker` | Claims and runs jobs, and (as leader) the loops that must run once. No console. If `TASKLANE_BIND` is set it answers `/healthz` and `/readyz` there (the image sets it); otherwise it listens nowhere |

**Stopping** the daemon (`SIGTERM`, which `docker stop` and `systemctl stop` send) goes in this order: it stops claiming jobs; it waits up to `TASKLANE_DRAIN_SECS` (default 120, kept between 5 and 3600) for the running ones; it stops what is still running and puts that job back in the queue (no attempt used, the ticket does not fail); only then it closes the console. While it waits, `/readyz` answers `503 draining` and `/healthz` stays `200`. Keep the container's stop grace period above the drain time: `docker-compose.prod.yml` uses 200 seconds. In one `all` process the console is up during the drain, but a new process cannot take the port until the old one has exited. Idle, the daemon stops in 1 to 3 seconds (tested for alpha.5).

To restart the console without waiting for a job at all, run it as its own process with the split compose file:

```bash
# once: start the two processes (the existing service keeps its name, port and volume and becomes the web process)
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml up -d --build

# restart the console only: a run in progress is not touched
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml restart tasklane

# restart the job runner: running jobs get up to TASKLANE_DRAIN_SECS, the rest go back to the queue
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml restart worker

# after an upgrade: rebuild, then replace each process; the web process first
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml build
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml up -d --no-deps tasklane
docker compose -f docker-compose.prod.yml -f docker-compose.split.yml up -d --no-deps worker
```

Things to know:

- Both processes need the same `/data` volume (the secrets saved in the console, the live agent logs, the git checkouts) and the same database. Settings connected in the console are noticed by the other process within about 15 seconds.
- The console's **Stop** for a running agent signals the run through files and a process id under `/data`, so it only reaches a run on the same host and in the same process namespace. With separate containers, give `web` `pid: host` or stop the run from the host; otherwise the button reports no run found. This has not been tried.
- During a handover two processes can briefly both do a sync pass; a pass that finds nothing new changes nothing. Claiming jobs and returning expired leases are safe in every process, so you can run a second worker while you replace the first.

## Backup and restore

What holds state:

| Where | What | Back it up? |
|---|---|---|
| The Postgres database | The queue, tickets, approvals, audit log, people, settings, notes, tools, accounts of the console | **Yes.** `pg_dump` it |
| The `secrets` folder of the data directory (`/data/secrets` in the image, in the `workdata` volume) | The GitHub App's private key and webhook secret, the model key, the list of model accounts, tool credentials, the generated admin token | **Yes, like any secret**, or you will connect GitHub and the agent again after a restore |
| The rest of `/data` | Git mirrors and worktrees, live agent logs, attachments of a running ticket | No: re-creatable |

Example with the compose file's defaults (database and user `tasklane`; adapt to your setup and keep the dump somewhere safe):

```bash
docker compose -f docker-compose.prod.yml exec db pg_dump -U tasklane tasklane > tasklane-$(date +%F).sql
```

To restore, start a clean database, load the dump with `psql`, put the `secrets` folder back, and start the daemon. A watchdog (below) can warn you when the newest backup in a directory is older than 13 hours.

## Upgrade

Pull, rebuild, restart. **Take a `pg_dump` first.** Migrations are applied on start and are expand-only in intent: a release adds columns and tables and does not drop or rename in the same release, so the old binary keeps working until it has exited. For alpha.5 a database written by alpha.4 (with tickets, runs, people and messages) was upgraded and every row stayed as it was; the 22 new migrations drop no table, column or index, rename nothing and delete no rows, and two relax a constraint on `runs`. A **downgrade** and a **rolling upgrade** were not tested.

```bash
git pull            # or: git fetch && git checkout v<version>
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec tasklane tasklane doctor
```

Read the notes for the release first ([Releases](Releases)): alpha.5 changes what `full` means.

## Health endpoints

| Endpoint | Answers |
|---|---|
| `GET /healthz` | `200 ok` whenever the process answers (the Docker image's health check calls it every 30 seconds) |
| `GET /readyz` | `200 ready` when the database answers and both plug-ins (ticket source and agent engine) answer `describe`; `503 database unavailable`, `503 a plug-in is not answering`, or `503 draining` during a shutdown |

## Metrics

`/metrics` (Prometheus text format) is **off** until you set `TASKLANE_METRICS_TOKEN` (16 characters or more; a scraper sends `Authorization: Bearer <token>`) or `TASKLANE_METRICS_OPEN=1` (served to anybody who can reach the port, the token then not used; only for a network you trust). Without either the endpoint does not exist (`404`); a wrong token is `401`.

| Series | Meaning |
|---|---|
| `tasklane_up` | The daemon answers |
| `tasklane_tickets{state}`, `tasklane_jobs{status}`, `tasklane_repositories{mode}` | Counts. Every job status is always present, 0 included |
| `tasklane_model_tokens_total`, `tasklane_model_runs_total`, `tasklane_role_tokens{role}` | Model use since the beginning |
| `tasklane_tickets_merged`, `tasklane_tickets_merged_first_try`, `tasklane_tickets_failed`, `tasklane_merged_dev_attempts`, `tasklane_merge_seconds_sum`, `_count`, `_max`, `tasklane_decisions{decision}`, `tasklane_reviews{verdict}`, `tasklane_ci_red` | Outcomes, from the audit log: the numbers to watch when a prompt, a model or a setting changes |
| `tasklane_queue_oldest_ready_seconds` | The oldest job a worker could take now has waited this long (a watched repository's jobs are left out on purpose) |
| `tasklane_paused` | 1 while work is paused |
| `tasklane_runs_24h`, `tasklane_run_seconds_median`, `_p95`, `_max`, `tasklane_role_tokens_24h` (by `role`) | The last 24 hours of model runs |
| `tasklane_gc_mode`, `tasklane_disk_free_bytes`, `tasklane_disk_state`, `tasklane_gc_class_bytes`, `tasklane_gc_plan_items`, `tasklane_gc_plan_bytes`, `tasklane_gc_reclaimed_bytes_total`, `tasklane_gc_deletion_errors_total`, `tasklane_gc_last_good_pass_seconds` | The disk cleaner |

There is no history: the numbers are the state now and the last 24 hours. A graph over weeks needs something that scrapes `/metrics` (Prometheus, Zabbix). A run that failed leaves no row in the 24-hour series; failures show where a job gives up (`tasklane_jobs{status="failed"}`).

## The Health page numbers

- **Work queue**: waiting, running now, gave up, and how long the oldest job a worker could take has waited.
- **Results, last 30 days** and the **By week** table (eight weeks, Monday to Sunday, UTC; a ticket counts in the week of its merge, a failure in the week it happened; medians are used because one ticket stuck for two days would move a mean). Use it to compare a week with the one before after you change a prompt, a model or a setting. Tokens are what the engine reported, not money.
- **Last 24 hours**: per role, the runs that finished well, their median, their 95th percentile ("Slowest 1 in 20"), the longest and the tokens (cached input counted at its price, as a ticket's budget does).
- **Disk**: see below.

## The watchdog

A daemon that is down cannot say so. `contrib/watchdog/watchdog.py` runs **outside** the daemon from a systemd timer every five minutes and writes to your Telegram chat. It checks:

| Check | Wrong when |
|---|---|
| daemon | `GET /readyz` does not answer 200 within 5 seconds |
| disk | less than `WATCHDOG_MIN_FREE_GB` (30) is free on `WATCHDOG_DISK_PATH` (`/`) |
| database backup | the newest file in `WATCHDOG_BACKUP_DIR` is older than 13 hours (not watched when unset) |

With `WATCHDOG_METRICS=1` it also reads `/metrics` (the daemon must serve it: `TASKLANE_METRICS_OPEN=1`, or give the token as `WATCHDOG_METRICS_TOKEN`): the **work queue** (the oldest job a worker could take has waited more than `WATCHDOG_QUEUE_MINUTES`, 10, **and nothing is running**), the **disk cleaner** (no pass finished for `WATCHDOG_GC_HOURS`, 4), **model tokens** (the last 24 hours over `WATCHDOG_TOKENS_24H`; not watched unless set) and **metrics** (the daemon is ready but `/metrics` cannot be read). A problem is said once after it has been seen in two runs in a row (`WATCHDOG_FAILS`), again every six hours while it lasts (`WATCHDOG_REMIND_HOURS`), and its end is said once. It needs `TELEGRAM_BOT_TOKEN` and `WATCHDOG_CHATS` (numeric Telegram ids); the address of the daemon is `TASKLANE_URL` (default `http://127.0.0.1:8080`).

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
cp watchdog.py ~/.local/bin/tasklane-watchdog.py
cp tasklane-watchdog.service tasklane-watchdog.timer ~/.config/systemd/user/
printf 'WATCHDOG_CHATS=123456789\nWATCHDOG_BACKUP_DIR=%s/backups/tasklane\nWATCHDOG_METRICS=1\n' "$HOME" > ~/.config/tasklane/watchdog.env
systemctl --user daemon-reload
systemctl --user enable --now tasklane-watchdog.timer
```

Run these from `contrib/watchdog/`. The service reads `~/.config/tasklane/env` (the daemon's environment file, for `TELEGRAM_BOT_TOKEN`) and the optional `watchdog.env`. It exits 1 when a message could not be delivered and 2 when it is not configured. It watches this host only, keeps no history, and says nothing if the host itself is off.

## Disk space and the cleaner

Docker fills a build host: every build leaves an image, every test lane a volume, and the build cache has no cap. The cleaner keeps this in check and ships in **`dry`** mode: it plans and stores the plan and deletes nothing until you switch it on (`TASKLANE_GC=on`; `off` turns everything off, including the hold at the hard watermark).

**What it may delete** (only these, only through Docker, never with force):

- **Images** no container was made from, older than 7 days, and untagged or beyond the newest 5 tags of their repository.
- **Build cache** above 30 GB, oldest first, only entries older than 168 hours.
- **Volumes** that no container mounts, older than 7 days, and either anonymous (a 64-hex name) or matching `TASKLANE_GC_VOLUME_PATTERNS`. With no pattern, named volumes are only reported. **Leftovers** are the exception: with `TASKLANE_GC_LEFTOVER_VOLUME_HOURS` set (say 24), an anonymous volume no container has is taken after that many hours, by every pass and without an approval. It is what CI jobs' test databases leave behind.

**What it never deletes**: models, research output, cargo `target` directories, workspaces, logs, anything outside Docker, any named volume that does not match a pattern, anything a container uses, the sandbox image, and anything matching `TASKLANE_GC_PROTECT`. Just before each delete it asks Docker again what the containers use and skips what became used.

**When it runs.** Every five minutes it reads the free space. Below **100 GB** (soft) it plans and removes untagged and superseded images; below **50 GB** (hard) it also prunes the build cache and removes matching volumes, and **new development runs wait** (held, not failed); below **20 GB** (critical) the old brake applies as well. A state goes back down only 10 GB above its limit, so it does not flap. A pass also runs every hour. One delete at a time, with a pause; only one daemon deletes at a time (an advisory lock).

**Seeing it.** The Health page **Disk** card shows free space and state, bytes per class, the last pass and the biggest items of the last plan. The owner's **Run now (plan only)** button makes a plan of every class and deletes nothing, even in `on`. Plans and results are in the tables `gc_runs` and `gc_items`; the Activity page shows `gc.planned`, `gc.deleted` and `gc.skipped`.

**Switching from dry to on:** leave it in `dry` for a day and read the plan; protect what must stay (`TASKLANE_GC_PROTECT=ghcr.io/org/app:prod-*,registry.example.com/base`; a name without a tag protects every tag); set `TASKLANE_GC=on` and restart. The first pass removes the backlog at one delete per half second. The daemon needs the `docker` command and access to the Docker socket on the host it cleans; in a container that means mounting the socket, which gives the daemon control of the host's Docker. If you do not want that, leave the cleaner in `dry` or `off` and run it from the host.

### A cleanup that starts as an issue

With `TASKLANE_OPS_REPO=owner/repo` (and `TASKLANE_GC=on`) the cleaner no longer deletes on its own authority. A pass that finds something stores the plan with a **plan hash** and opens an issue "Disk cleanup <date>: N items, X GB" in that repository (one tasklane already knows; the App needs Issues: write). A ticket is made for it. The level comes from the plan:

| Level | When | Who decides |
|---|---|---|
| L1 | Only images and build cache (and leftover volumes), and no more than `TASKLANE_GC_AUTO_GB` (default 20 GB) | Nobody: the pass goes on at once; the issue is the record |
| L2 | Any other volume, or more than the budget | A team approver (or the owner) |
| L3 | More than 100 GB, or any item outside policy | The owner |

An L2 or L3 ticket waits in `awaiting_approval` with the usual approval box, bound to the plan hash; nothing is deleted while it waits. After approval the `gc` job recomputes the hash and **refuses** if it differs, then deletes only those items, asking Docker again before each, comments the result and closes the issue. One cleanup issue is open at a time. At the critical watermark the images and cache of a plan run at once; a volume still waits.

**The steward** (`TASKLANE_STEWARD=on`, default off) is a read-only agent role that reviews an L2 or L3 plan before anybody is asked, and posts `approve`, `hold` or `change` with a short summary as a comment. It never approves or deletes; two fixed rules can only raise its recommendation (a planned name a ticket used in the last 7 days, a plan three times the usual size). With `TASKLANE_OPS_REPO` set it also opens one daily "Operations report <date>" issue after `TASKLANE_REPORT_HOUR` (default 7, the clock of the machine). No steward run against a real model has been made.

## Capacity and limits

| What | Default | Setting |
|---|---|---|
| Parallel workers | 2 | `TASKLANE_WORKERS` |
| Development runs at once | 1 | `TASKLANE_MAX_DEV` |
| Pull requests waiting for CI before new development waits | 5 | `TASKLANE_MAX_IN_CI` |
| Triage jobs waiting | 25 | fixed |
| Memory and disk floors for new development runs | 8192 MB, 20 GB | `TASKLANE_MIN_FREE_MEM_MB`, `TASKLANE_MIN_FREE_DISK_GB` |
| Model tokens per ticket | 3,000,000 | `TASKLANE_MAX_TOKENS_PER_TICKET` |
| Reports per reporter and per app a day | 10 and 200 | `TASKLANE_USER_DAILY_LIMIT`, `TASKLANE_PLATFORM_DAILY_LIMIT` |
| Audit retention | 365 days (minimum 7) | `TASKLANE_RETENTION_DAYS`; finished jobs are deleted after 30 days |

## Two installs on one repository

Two installs on the same repository would both triage every issue, comment twice and open duplicate pull requests. tasklane prevents this without any extra server: each install has an identity (a short name from the machine's host name, or `TASKLANE_INSTANCE_NAME`, and a random id, shown on **Repositories**). The first time an issue arrives in a repository that is in `triage` or `full`, the install **claims** it on GitHub by creating the ref `refs/tasklane/owner/<time>-<name>_<id>`. Creating a ref is atomic, the **oldest claim wins**, and every install computes the same winner. An install that does not own a repository skips its issues, holds queued work for it and shows **Handled by another tasklane install** on the card. A result is trusted for ten minutes when you own the repository, five when you do not. Putting a repository in `watch` gives the claim back; **Take over** removes the other claim (a person's decision, never automatic). One install per organization is the supported setup; more throughput comes from more workers on the same database. This was run against real GitHub with two installs side by side.

## A repository with no CI

If GitHub says a repository has no Actions workflow at all and the pull request has no checks or statuses, nothing will ever report. tasklane does not wait for the CI timeout: it treats CI as passed, the history says "No CI in this repository: nothing ran the tests", and the ticket goes on to review and merge by the usual rules. Run the tests another way, or set a test command under **Repositories**, **Settings**. A repository that has workflows but no check yet, or a question GitHub did not answer (for example the App lacks Actions: read), keeps waiting.

## Using GitLab (experimental)

`plugins/source-gitlab` is a ticket source for GitLab: issues are tickets, merge requests are pull requests, checks come from the merge request's pipeline, and an author is trusted at the Developer role or higher. It supports webhooks, the rules file, feedback on the merge request and the two-installs claim (a branch named `tasklane-owner-<time>-<install>`). Setup is by environment, with no one-click flow:

```bash
export TASKLANE_SOURCE_CMD="python3 -I /opt/tasklane/plugins/source-gitlab/source_gitlab.py"
export TASKLANE_SOURCE_ENV=GITLAB_URL,GITLAB_TOKEN,GITLAB_WEBHOOK_SECRET,GITLAB_GROUP
export TASKLANE_SOURCE_NAME=gitlab
export GITLAB_URL=https://gitlab.com                  # or your server
export GITLAB_TOKEN=...                                # a dedicated bot's access token: scope api, role Developer
export GITLAB_WEBHOOK_SECRET=...                       # the secret token you set on the webhook
export GITLAB_GROUP=your-group                         # optional: only projects under this group
```

Add a webhook to `https://<your host>/api/v1/webhook/source` with that secret and the triggers Issues events, Comments, Merge request events and Pipeline events. GitLab cannot mint a token that lives only minutes, so the per-run token tasklane hands to git is the bot's own token: keep its reach small (one group, Developer role) and rotate it. Links from the console to issues and merge requests are not shown for GitLab yet. It was tested against a fake GitLab only.

## Logs

Logs go to stderr (`docker compose -f docker-compose.prod.yml logs tasklane`) and hold job and ticket ids, not secrets. Useful lines: the first-start admin token banner, `tasklane (<role>) listening on <address>; N workers`, `sync: ...`, `reaper: N requeued, M failed`, `shutting down: ...` and `shutdown: ...`, the report API and MCP lines at start, `ops report: ...`. A plug-in that crashes is started again on the next call. For the agent, the **Live agent log** on each ticket page has the run's own log.

## See also

- [Configuration Reference](Configuration-Reference) for every setting
- [Troubleshooting](Troubleshooting) when something is wrong
- [Architecture](Architecture) for the queue and the process model

Source of truth in the repository: [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docs/design/08-restart-and-disk.md](https://github.com/kunci115/tasklane/blob/main/docs/design/08-restart-and-disk.md), [docs/design/13-operations-numbers.md](https://github.com/kunci115/tasklane/blob/main/docs/design/13-operations-numbers.md), [contrib/watchdog/README.md](https://github.com/kunci115/tasklane/blob/main/contrib/watchdog/README.md), [docker-compose.split.yml](https://github.com/kunci115/tasklane/blob/main/docker-compose.split.yml).
