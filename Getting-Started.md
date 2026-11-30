# Getting Started

This page takes you from nothing to a first ticket that tasklane plans, you approve, and an agent turns into a merged pull request. You start one Docker Compose stack, sign in with an admin token that is printed once, connect GitHub with a one-click App, connect the AI agent, and open an issue. Each step says what you should see when it worked. tasklane is alpha: use a throwaway repository for the first run.

## What you need

| You need | Why |
|---|---|
| Docker with the Compose plug-in (`docker compose`) and `git` | The supported install builds the daemon image from the repository with `docker-compose.prod.yml` and runs it next to Postgres 16 |
| A GitHub account, or an organization where you may create a GitHub App | tasklane reads issues and opens pull requests as a GitHub App that only you own |
| An Anthropic API key, **or** a Claude subscription token from `claude setup-token` | The agent is Claude, driven through the Claude Code CLI inside the image |
| Optional: a TLS reverse proxy | Needed when the console or the webhook is reachable from outside the machine (see [TLS and a public address](#tls-and-a-public-address)) |

Without Docker you need a Linux host with Postgres 14+, `git`, `python3`, `openssl`, `node` and the Claude Code CLI; [Development](Development) shows how to run the daemon from source. The rest of this page assumes Docker.

## Step 1: start the stack

```bash
git clone https://github.com/kunci115/tasklane && cd tasklane
export POSTGRES_PASSWORD=$(openssl rand -hex 16)
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml logs tasklane     # the admin token is printed once
```

To install exactly release 0.1.0-alpha.5, run `git checkout v0.1.0-alpha.5` after the clone and before the build. The first build compiles the Rust daemon inside Docker, so it is slow; later starts reuse the image. The compose file refuses to start without `POSTGRES_PASSWORD` and needs the same value on every `docker compose` command, so keep it exported in your shell or put `POSTGRES_PASSWORD=<value>` in a `.env` file next to the compose file.

What the stack is:

| Piece | What it does |
|---|---|
| `db` | Postgres 16 with the volume `dbdata`. Holds the queue, tickets, approvals and audit log |
| `tasklane` | The daemon: console, API, workers and the plug-ins. Listens on `127.0.0.1:8080` of the host. Volume `workdata` is mounted at `/data` and holds git checkouts and the secrets you save in the console |

**What you should see.** `docker compose -f docker-compose.prod.yml ps` lists `db` (healthy) and `tasklane` (running). The log of `tasklane` contains a block like this (the token is 48 hexadecimal characters and is different for every install):

```text
  First start. Sign in to the console with this admin token (shown once; it is kept in /data/secrets/admin_token):

    <the admin token>
```

Copy the token now. It is also kept in the file named in that line, inside the `workdata` volume, readable only by tasklane. To choose your own token instead, set `TASKLANE_ADMIN_TOKEN` (at least 24 characters, not too repetitive) in the environment before the first start. Back that volume up like any other secret.

> **Note:** for 0.1.0-alpha.5 this path was tested on a fresh install through `docker-compose.prod.yml`: the stack started, printed the admin token once, the sign-in worked, every console page answered, and `tasklane doctor` reported 45 migrations applied with only two warnings (no Docker sandbox chosen, no public address set). The daemon stopped in 1 to 3 seconds when idle, and the same admin token still worked after a restart. What was not run for real is listed in [Roadmap and Status](Roadmap-and-Status).

> **Warning:** the compose file publishes the console on `127.0.0.1:8080` only. For anything but a local try, put a TLS reverse proxy in front of it. The admin token is the key to the whole console.

## Step 2: sign in

Open `http://localhost:8080`. The page says "Issues in, reviewed changes out. Sign in to manage it." Paste the admin token into **Your token** and press **Sign in**.

A device stays signed in until it has not been used for 30 days. Five wrong tokens from one address lock that address out for five minutes. You land on the **Overview** with the **Getting started** card at the top: five steps, each ticked when done.

![The Getting started card: a progress bar and five steps, with three of five ticked: connect your ticket source, connect the agent and make it safe, choose where tasklane may work, get a first ticket, add teammates who can approve (optional)](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/getting-started.png)

*The card shows "Getting started (3 of 5 done)" in this picture. Steps 1 and 2 show their buttons "Connect GitHub" and "Set up the agent"; steps 3 to 5 are ticked. All data in the screenshots is invented.*

## Step 3: connect GitHub (one click)

Press **Connect GitHub** (the same page opens from **Connections**). tasklane works through a GitHub App that only you own, and creates it for you from a manifest. No key files, no config file.

![The Connect GitHub page: a form with the name of the App, personal account or organization, and a Continue to GitHub button, and a What happens panel on the right](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/connect-github.png)

*The Connect GitHub page. Left: **Name of the App** (prefilled `tasklane-` and four characters), **Create it under** (my personal account or an organization), **Organization name (only if you chose organization)** and the button **Continue to GitHub**. Right: **What happens**, the permissions the App gets, and the address GitHub sends you back to.*

1. Choose the account the App is created under. For an organization you can paste a plain name, `@name`, or a link such as `https://github.com/acme`. Press **Continue to GitHub**.
2. GitHub opens with the App already filled in. Press **Create GitHub App**.
3. GitHub sends you back to the console, which stores the App's credentials on the server. Then the page **Almost there** says to install the App: press **Install on GitHub** and choose **only the repositories** tasklane should work on, not all repositories.
4. GitHub brings you back. If it does not, open **Connections**: tasklane finds the installation by itself.

The App gets: Issues, Pull requests and Contents (read and write); Metadata, Checks, Commit statuses and Actions (read). It does **not** get the Workflows permission, so a ticket that must change `.github/workflows/` stops with a clear reason and a person makes that change by hand. Actions (read) lets the developer agent see why a GitHub Actions job failed.

> **Note:** GitHub sends you back to the address you used to open the console. If that address is not reachable from your browser, set `TASKLANE_PUBLIC_URL` first. With an `https://` address tasklane also asks GitHub for webhooks, so a new issue is picked up at once. Without it the page says "Webhooks are off because this address is not public https" and tasklane checks for new issues every minute (`TASKLANE_SYNC_SECS`, default 60).

**What you should see.** **Connections** shows the **GitHub** card with a green `connected` pill, "App *name* owned by *you*. *N* repositories found.", and the buttons **App on GitHub** and **Choose repositories**. The repository list fills within a minute.

## Step 4: connect the agent and make it safe

Press **Set up the agent** (or **Connections**, **Connect the agent**). The agent will not run until you give it a credential **and** choose how it is isolated.

![The Connect the agent page: how the agent signs in (API key or Claude subscription), a key or token field, isolation (Docker sandbox or no sandbox), Docker settings, Save and Run the test](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/connect-agent.png)

*The Connect the agent page. Left: **How the agent signs in**, **Key or token**, **Isolation**, **Docker settings** and **Save**. Right: **Test it** with the button **Run the test**.*

**How the agent signs in**

| Choice | What to do |
|---|---|
| **API key** | Create a key of its own in the Anthropic console, with a spending limit, and paste it |
| **Claude subscription** | On a computer where you are signed in to Claude Code, run `claude setup-token` and paste the token it prints. The work counts against your plan's usage limits. A subscription token is for one person's own use; for a team, use API keys |

The key or token is stored on the server and never shown again. [Agents and Sandbox](Agents-and-Sandbox) explains accounts, several credentials, and per-person accounts.

**Isolation**

| Choice | Meaning |
|---|---|
| **Docker sandbox** (recommended) | The agent runs in a locked-down container that holds none of your secrets. Needs the Docker socket available to tasklane |
| **No sandbox** | The agent runs as the same user as tasklane and can read its files and secrets. Only for a machine that holds nothing else, with repositories and reporters you fully trust |

The engine refuses to run without one of the two. To use the Docker sandbox, add the sandbox overlay and give the container your Docker group:

```bash
export DOCKER_GID=$(stat -c %g /var/run/docker.sock)      # on macOS Docker Desktop: export DOCKER_GID=0
docker compose -f docker-compose.prod.yml -f docker-compose.sandbox.yml up -d --build
```

This mounts the Docker socket into the daemon and builds the image `tasklane-sandbox`. Then open **Docker settings** in the form and keep the defaults: image `tasklane-sandbox` and network `bridge`, and press **Save**.

> **Warning:** mounting the Docker socket is as powerful as root on that machine. Use a machine you dedicate to tasklane. The agent itself never sees the socket: it runs inside the container tasklane starts.

The built-in `bridge` network reaches everything. To limit the agent to the model API, add the third compose file and choose the network `tasklane-agent` in **Docker settings**:

```bash
docker compose -f docker-compose.prod.yml -f docker-compose.sandbox.yml -f docker-compose.egress.yml up -d --build
```

That network has no route to the internet; its only way out is a small proxy that allows HTTPS to the hosts in `EGRESS_ALLOW` (default `api.anthropic.com`). [Safety Model](Safety-Model) describes the proxy.

Press **Run the test**. It sends one tiny question through the key, the isolation and the agent program and costs a fraction of a cent.

**What you should see.** A page "Agent test" with a green `passed` pill and "It works. The agent answered in *N* seconds, inside the Docker sandbox." In **Health & setup** the **Agent isolation** row reads `sandboxed`.

## Step 5: choose repositories

Open **Repositories**. Every repository the App can see appears. **New ones start in `triage`**: tasklane reads and plans, and every ticket's plan waits for your approval before any code is written. Archived repositories start in `watch`, which does nothing at all.

| Mode | What tasklane does |
|---|---|
| `watch` | Nothing. Issues are ignored |
| `triage` | Plans every ticket and waits for a person to approve the plan |
| `full` | Hands-off: plans, develops, reviews and merges by itself, and asks a person only when something fails (or about risky tickets if you tick **Ask a person about risky tickets**) |

Keep your first repository in `triage`. [Autonomy and Approvals](Autonomy-and-Approvals) explains how to loosen it later.

> **Note:** issues that were already open before you connected GitHub are not picked up on their own (the first poll only sets a baseline). Press **Import open issues** on a repository's card to turn them into tickets.

## Step 6: open an issue

On a repository that is not in `watch` mode, open a small, clear issue, for example a typo fix or a README line. Within a minute (at once with webhooks) the **Overview** shows it.

What happens next, and what you will see:

1. **Planned.** A read-only agent reads the issue and the code. The ticket appears under **Needs you** as "Waiting for approval", and the issue gets one status comment from tasklane that it edits as the ticket moves.
2. **Your decision.** Press **Review** on the Overview. The ticket page shows the **Your decision** card: the risk level, why a person is needed, the plan, and **Approve** and **Reject**.

![A ticket page with the Your decision card: Approving applies to the exact change shown below, reasons for the level, Approve and Reject buttons, the plan and the diff](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/approve-a-change.png)

*A ticket page waiting for a decision. The stepper at the top reads Plan, Approval, Develop, Pull request, Review, CI, Merged. The **Your decision** card says "Approving applies to the exact change shown below. If it changes, you will be asked again", lists why a person is needed (here a database migration and a protected path), and offers **Approve** and **Reject**. Below it: the live agent log, the queue priority, a message box for the agent, **Where it goes**, the **Plan**, **The change** with the diff, a timeline and the **Details** card.*

3. **Developed.** After **Approve** the developer agent edits files in a throwaway git worktree. It cannot push. tasklane then scores the real diff again; in `triage` mode a change that touches a protected path, or is much bigger than expected, waits once more for approval of that exact diff.
4. **Pull request, review, CI.** tasklane opens the pull request, a second agent reviews it, then tasklane waits for your CI. Requested changes and a red CI go back to the developer within the retry limits.
5. **Merged.** Only the reviewed commit, and only when CI passed, is merged into the branch pull requests go to (the default branch unless you set another). The ticket moves to **Done**. If the repository merges into another branch such as `dev`, the issue stays open and tasklane closes it once the change reaches the default branch.

If a step fails, the ticket moves to `Failed` ("Stopped, need a person") and the ticket page offers **Try again** and **Close it**. [How It Works](How-It-Works) lists every state and every limit.

## Check the installation with `tasklane doctor`

`tasklane doctor` checks an installation without starting it. It exits with an error when something that stops tasklane from working fails.

```bash
docker compose -f docker-compose.prod.yml exec tasklane tasklane doctor
# or, when the daemon is not running:
docker compose -f docker-compose.prod.yml run --rm tasklane doctor
```

Output looks like this (details differ on your machine):

```text
ok    database                 connected
ok    migrations               45 applied
ok    git                      git version 2.39.5
ok    data directory           /data is writable
ok    ticket source plug-in    github 0.1.0 answers (protocol 1)
ok    agent engine plug-in     claude 0.1.0 answers (protocol 1)
warn  agent sandbox            no Docker sandbox in the environment; choose one in the console (Connections) before real work, or the agent will refuse to run
warn  public address           TASKLANE_PUBLIC_URL is not set; fine for a local try, but GitHub cannot send webhooks (tasklane polls instead)

No problems that stop tasklane from starting.
```

Each line says what was checked and, when it is not fine, what to do. The doctor reads the **environment variables**, not what you saved in the console, so it shows `warn  agent sandbox` when the sandbox is chosen only in the console, as in this guide. With `TASKLANE_SANDBOX=docker` in the environment that line becomes `ok    docker` and shows the Docker daemon's version. The binary also accepts `tasklane serve` (the default), `tasklane migrate` (apply migrations and exit) and `tasklane help`.

## TLS and a public address

Put a TLS reverse proxy in front of port 8080 when the console is reachable from outside the machine, and tell tasklane its public address:

```bash
export TASKLANE_PUBLIC_URL=https://tasklane.example.com
docker compose -f docker-compose.prod.yml up -d
```

What that setting does:

- The session cookie is marked `Secure` when the address starts with `https://`.
- The GitHub App created by the one-click flow gets a webhook at `https://tasklane.example.com/api/v1/webhook/source` with the events Issues, Issue comment, Pull request and Check suite, so tickets are picked up at once. An App created without a public address has no webhook and tasklane polls instead.
- Links in Telegram approval requests and in the MCP token page use it.

Proxy requirements read from the code: forward to `127.0.0.1:8080`, pass the original `Host`, and send `X-Forwarded-For` (behind a proxy on a private address the first forwarded address is the one counted for the sign-in lockout) and `X-Forwarded-Proto`. Switch off response buffering for `/ask/*/stream`, or the answers of **Ask the AI** arrive in lumps. [Operations](Operations) has more.

## Where to go next

- A hands-off repository, or a stricter one: [Autonomy and Approvals](Autonomy-and-Approvals).
- Every button and page: [The Console](The-Console).
- Approvals on your phone: [Chat and Telegram](Chat-and-Telegram).
- Backups, upgrades and the disk cleaner: [Operations](Operations).
- Something is wrong: [Troubleshooting](Troubleshooting).

## See also

- [Concepts](Concepts), [Configuration Reference](Configuration-Reference), [FAQ](FAQ)

Source of truth in the repository: [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docker-compose.prod.yml](https://github.com/kunci115/tasklane/blob/main/docker-compose.prod.yml), [docker-compose.sandbox.yml](https://github.com/kunci115/tasklane/blob/main/docker-compose.sandbox.yml), [docker-compose.egress.yml](https://github.com/kunci115/tasklane/blob/main/docker-compose.egress.yml), [.env.example](https://github.com/kunci115/tasklane/blob/main/.env.example).
