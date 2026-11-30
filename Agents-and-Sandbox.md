# Agents and Sandbox

An agent is one model run with one role, started by an agent engine plug-in. This page explains the engines tasklane ships, what each role may do, how the Docker sandbox and its network isolate a run, how model accounts work (an API key, a subscription token, several accounts, one per person), the limits on cost and time, how the live log and previews work, and how many runs go in parallel. For the threat view of the same controls, see [Safety Model](Safety-Model).

## Engines

| Engine plug-in | What it runs | Status |
|---|---|---|
| `engine-claude` | The Claude Code CLI, headless, with an API key or a Claude subscription token | Built in; the default. Run for real against live Claude |
| `engine-cli` | **Any command-line coding agent** (Codex CLI, Gemini CLI, Aider, ...) | Tested with a stand-in agent only, not yet with a real Codex, Gemini or Aider run |

Both are plug-ins (see [Writing a Plugin](Writing-a-Plugin)) written in Python with only the standard library. The generic engine reuses the Claude engine's prompt blocks, result checks and sandbox code, so the same rules apply: the Docker sandbox is required, the read-only roles get a read-only mount, the egress allowlist applies, secrets are passed by name and scrubbed from output, and the agent's answers are checked before tasklane uses them.

## Roles

| Role | What it does | Tools it gets |
|---|---|---|
| **triage** | Reads the issue and a read-only checkout, answers with a level, a plan and optional questions | `Read`, `Grep`, `Glob` only. No Bash, no writing, no web |
| **dev** (developer) | Edits files in its workspace and ends with a summary, which may end with a `REMAINING:` line | `Read`, `Edit`, `Write`, `Grep`, `Glob`, and Bash limited to `git status`, `git diff`, `git log`, `chmod +x`, `chmod -x` and the one test command set for the repository. It cannot commit, push or reach the network |
| **reviewer** | Reads the diff and a read-only checkout of the head; answers `approve`, `changes` or `escalate` with findings in seven fixed categories and a Big-O note | `Read`, `Grep`, `Glob` only |
| **ask** | Answers a question in the console (Markdown, streamed) | `Read`, `Grep`, `Glob`, plus tools an owner ticked for "ask" |
| **planner** | Plans a new project: up to 5 questions, then 1 to 8 small tickets | No tools |
| **duplicate** | Optionally suggests that a new ticket repeats one of the 30 most recent | No tools |
| **steward** | Optionally reviews disk-cleanup plans and writes the daily operations report; advice only | No tools |

A `device` role also exists in both engine plug-ins for a worker that is not part of this repository (`docs/roadmap.md` lists the device broker among the parts outside the free Community edition).

Every role refuses to run unless the sandbox gate is satisfied (below). Structured roles must return JSON that matches a schema, which is validated again after the run; a bad or missing field is an error ("unusable model output"), never a guess. The Claude CLI runs with a permission mode that refuses anything not allowed instead of prompting, with `--strict-mcp-config` (only the tools an owner granted), no slash commands and no session kept.

## The Docker sandbox

Choose **Docker sandbox** in **Connections**, **Connect the agent**, or set `TASKLANE_SANDBOX=docker`. Every run then happens in a container that holds none of your secrets.

| Setting | What it is |
|---|---|
| `TASKLANE_SANDBOX` | Unset or `none`: the CLI runs directly. `docker`: every run is a container |
| `TASKLANE_SANDBOX_IMAGE` | An image that contains the `claude` CLI. Built from `Dockerfile.sandbox` as `tasklane-sandbox`. Required in Docker mode |
| `TASKLANE_SANDBOX_NETWORK` | The Docker network the container joins. Required in Docker mode; every run is refused if the image or the network is not set |
| `TASKLANE_SANDBOX_PROXY` | `http://host:port` of the egress proxy. When set, the container gets `HTTPS_PROXY` and `HTTP_PROXY` and nothing else is reachable |
| `TASKLANE_SANDBOX_CLAUDE_BIN` | The CLI path inside the image (default `claude`) |
| `TASKLANE_SANDBOX_MEMORY`, `TASKLANE_SANDBOX_PIDS`, `TASKLANE_SANDBOX_CPUS` | Container limits: `2g`, `256`, `2` by default |

The container is started with: `--rm`, a read-only root file system, `--cap-drop ALL`, `no-new-privileges`, `/tmp` and the home directory as in-memory file systems of 256 MB (`/tmp` not executable), the process, memory and CPU limits above, and `--user` set to the owner of the checkout (never root). Only the workspace is mounted, at `/work`: read-write for the developer, read-only for every other role that has a checkout. The model credential is passed to the container **by name** (Docker reads the value from its own environment), so it is never in a command line. On a timeout the container is also killed with `docker kill`.

The **network** is the second wall:

- The built-in `bridge` network reaches everything. Use it only for a first try.
- `docker-compose.egress.yml` creates the network `tasklane-agent` with no route to the internet and an allowlist proxy (`tasklane-egress`) that tunnels HTTPS only to the hosts in `EGRESS_ALLOW` (default `api.anthropic.com`). Choose `tasklane-agent` under **Docker settings**. Add a host to `EGRESS_ALLOW` only if you must.
- The network is created with `gateway_mode_ipv4=isolated`, so the Docker host holds no address on it.

The commands are in [Getting Started](Getting-Started). A custom agent for the generic engine needs the same: an image `FROM tasklane-sandbox` that adds the agent program.

### Without a sandbox

`TASKLANE_ALLOW_UNSANDBOXED=1` (exactly `1`; the console's **No sandbox** choice sets it) lets the engine run without Docker. The engine then prints `engine-claude: dev role is NOT sandboxed` on stderr and the CLI runs as the daemon's user. Use it only on a machine that holds nothing else, with repositories and reporters you fully trust. Without either setting every role refuses to run: "refusing to run without a sandbox".

## Model accounts

The Claude engine signs in with a credential: an **Anthropic API key** (`ANTHROPIC_API_KEY`) or a **Claude subscription token** from `claude setup-token` (`CLAUDE_CODE_OAUTH_TOKEN`). A subscription token counts against one person's plan limits and is meant for that person's own use; for a team, use API keys.

### Several accounts, one after another

The **Model accounts** page keeps an ordered list. Each row shows a label, the kind, the last four characters of the token and its state. The credential in the plug-in's own environment is tried first (shown as `environment`), then the accounts in the list, top to bottom.

- When a run ends with a **usage limit**, that account sleeps for 30 minutes (`TASKLANE_CLAUDE_COOLDOWN_SECS`, 60 to 86400, default 1800); a credential the provider **refused** sleeps for a day; both come back by themselves, or press **Use now**. The **same run starts again with the next account**.
- If **every** account sleeps, the call fails with a "rate limited" error that says how long to wait. The daemon waits that long (between 60 s and 1 hour, default 15 minutes) and runs the job again **without using an attempt**, so a limit that lasts hours does not fail tickets.
- What carries over to the next account is what lives outside the conversation: the ticket, its feedback and the working copy (the developer is told that part of the work may already be there). A conversation cannot move between accounts, so the new run reads the code again.
- Tokens are stored in `<data dir>/secrets/claude-accounts.json` (readable only by tasklane), shown only by their last four characters, and never written to the audit log. Without the Docker image, set `TASKLANE_CLAUDE_POOL_FILE` yourself.

### An account per person

If your company gives each person an account, people can sign in to the console with a token of their own (an owner makes it on **People**, **Create a sign-in**) and add their own account under **My account**. Work then runs on the account of the person it is for:

- Work that a person **approved** runs on their account first, then on the shared accounts if theirs is used up.
- **Triage** of an issue (before anybody approved it) runs on the account of the person who opened it when they are listed under People with their GitHub login; otherwise on the shared accounts.
- Nobody's account is ever used for somebody else's work, and work with no person behind it uses shared accounts only.

The **Model accounts** page shows who each account is for ("shared" or "only for *person*"). No single-sign-on and no finer roles than owner, team approver and member exist yet (`docs/operations.md`: planned for a managed edition).

### Pin a model

Each repository has a **Model** setting. Empty follows the connected account's default, which can change. The ticket page shows the model each run reported.

## Limits on cost and time

| Limit | Default | Where |
|---|---|---|
| Model tokens per ticket | 3,000,000 | `TASKLANE_MAX_TOKENS_PER_TICKET` (minimum 10,000). Past it the ticket goes to `failed` before the next run |
| One development run | 1800 s | `TASKLANE_DEV_TIMEOUT_SECS` (60 to 86,400). Past it the run is stopped and counts as an attempt |
| Pending CI | 3600 s | `TASKLANE_CI_TIMEOUT_SECS` |
| Development attempts, CI runs, reviewer rounds | 3, 2, 2 | Fixed in the orchestrator; a person pressing **Try again** resets them |
| Triage jobs waiting | 25 | Further issues are held back |

The budget counts what a run **costs**, not what it re-reads: a run of many turns reads its cached context again every turn, so the engine reports a cost-weighted count (cached input at a tenth, cache writes at a quarter more, output at five times the input price) and the budget and the Health page use it. The raw counts stay in the run record. The Claude CLI has no token cap flag, so a single run's token limit is not enforced; the wall-time limit is. A run that finishes with usable output after the time limit returns it with `exit_reason: "budget"`.

The generic engine cannot report token use, so the per-ticket token budget does not apply to it, and it cannot restrict the agent's own tool list (the read-only roles are protected by the read-only mount, which is enforced).

## Parallel work

Several settings decide how many things happen at once. Raise them only after you measure your CI capacity and your host.

| Setting | Default | What it limits |
|---|---|---|
| `TASKLANE_WORKERS` | 2 | Jobs (of any kind) a process works on at once |
| `TASKLANE_MAX_DEV` | 1 | Development runs at once. The office view draws at most two developer desks |
| `TASKLANE_ENGINE_CONCURRENCY` | 1 (1 to 8) | Agent runs the engine plug-in executes at once, never one ticket twice |
| `TASKLANE_MAX_IN_CI` | 5 | No new development starts while this many pull requests wait for CI |
| `TASKLANE_MIN_FREE_MEM_MB` | 8192 | A new development run waits (and does not fail) while less memory is available. 0 turns the check off |
| `TASKLANE_MIN_FREE_DISK_GB` | 20 | The same for free disk where checkouts live |

> **Note:** the engine plug-in is started with only the environment variables named in `TASKLANE_ENGINE_ENV`. Its default list does not include `TASKLANE_ENGINE_CONCURRENCY`, `TASKLANE_SANDBOX_MEMORY`, `TASKLANE_SANDBOX_PIDS`, `TASKLANE_SANDBOX_CPUS` or `TASKLANE_DOCKER_BIN`, so to change one of them you must set `TASKLANE_ENGINE_ENV` to the default list plus its name (the default list is in [Configuration Reference](Configuration-Reference)). Until then the engine runs one agent run at a time.

Another daemon never runs the same job twice; see [Architecture](Architecture) for leases and fencing.

## Watching an agent work

Every ticket page has a **Live agent log** card that follows the run as it happens: what the agent says, which tool it calls (file, command, search) and the start of each result, refreshed every two seconds, last 80 events. The engine writes a condensed, secret-scrubbed log per run to `<data dir>/live/t<ticket>.jsonl` (directory mode 700, truncated at the start of each run, capped at 1 MiB). Event kinds: `start`, `say`, `tool`, `out`, `end`, `note`. The card says "running" while a job is running and "last run" afterwards; logs older than a week are deleted by the hourly sweep. The Office view reads the same log for its desk cards.

## Seeing what the agent builds: preview and browser

The developer can look at the app it is changing. This is **off by default**, works only in the Docker sandbox on the egress-limited network, and needs a few steps:

1. **Build the sandbox image with Obscura**, a small headless browser written in Rust (Apache-2.0). You download the release archive yourself, check it, and give the build its SHA-256; the build fails without it, so nothing unreviewed is installed:

   ```bash
   docker build -f Dockerfile.sandbox -t tasklane-sandbox \
     --build-arg INSTALL_OBSCURA=1 --build-arg OBSCURA_SHA256=<that checksum> .
   ```

   Check that it is there: `docker run --rm --entrypoint sh tasklane-sandbox -c 'command -v obscura'` prints nothing when the browser is missing. Use the plain variant of Obscura, not `stealth` and not `no-render`.
2. **Tell tasklane how to start the app.** In a repository's settings fill **Preview: command** and **Preview: port**. You set these, never the repository, because the command runs inside the sandbox.
3. The sandbox starts that command in the background before the agent, waits for the port, and lets the agent run exactly one extra command, `tl-shot http://127.0.0.1:<port>/<path> <name>`, which writes a PNG the agent opens with its Read tool. `tl-shot` accepts only `http://127.0.0.1`, `http://localhost` and `http://[::1]` addresses. Without `TASKLANE_SANDBOX_PROXY` set, a developer run in a repository with a preview is refused.
4. Optionally tick **Let the developer use a browser**: the developer gets Obscura's browser tools (open, click, type, read the page text, console messages, network requests, screenshots) through a wrapper (`tl-browser-mcp`) that keeps every call that names an address to the preview address, passes on only the MCP calls a browser needs, and caps the number of calls (300 per run) and the size of answers.

Limits: the app must start inside a sandbox that has no internet, so it works for apps that are static or already carry their dependencies (a [Prepared Environment](Prepared-Environments) provides them); Obscura draws with its own engine, so some CSS and fonts differ from Chrome. The preview and the real Obscura 0.2.7 were verified on a real installation, as the repository documents; the browser wrapper was verified against that MCP server.

## The generic engine, step by step

```bash
# 1. an image with your agent (the sandbox image is the base)
cat > Dockerfile.myagent <<'EOD'
FROM tasklane-sandbox
USER root
RUN npm install -g @openai/codex        # or the agent you use
USER agent
EOD
docker build -f Dockerfile.myagent -t tasklane-codex .

# 2. start tasklane with the generic engine
export TASKLANE_ENGINE_CMD="python3 -I /opt/tasklane/plugins/engine-cli/engine_cli.py"
export TASKLANE_ENGINE_ENV=TASKLANE_CLI_COMMAND,TASKLANE_CLI_COMMAND_READONLY,TASKLANE_CLI_NAME,TASKLANE_CLI_CREDENTIALS,OPENAI_API_KEY,TASKLANE_SANDBOX,TASKLANE_SANDBOX_IMAGE,TASKLANE_SANDBOX_NETWORK,TASKLANE_SANDBOX_PROXY
export TASKLANE_CLI_NAME="Codex"
export TASKLANE_CLI_COMMAND="codex exec --full-auto -"          # the prompt arrives on stdin
export TASKLANE_CLI_CREDENTIALS=OPENAI_API_KEY                   # passed to the container by name
export TASKLANE_SANDBOX=docker TASKLANE_SANDBOX_IMAGE=tasklane-codex TASKLANE_SANDBOX_NETWORK=tasklane-agent
export EGRESS_ALLOW=api.openai.com                               # the model API this agent talks to
```

| Setting | Meaning |
|---|---|
| `TASKLANE_CLI_COMMAND` | The command, split like a shell would, with no shell ever started. The prompt arrives on stdin; `{prompt}` as one whole argument passes it as an argument instead |
| `TASKLANE_CLI_COMMAND_READONLY` | Optional command for triage, review, ask and duplicate, for example with the agent's own read-only flag. Defaults to the command above |
| `TASKLANE_CLI_NAME` | A label shown in the console (default: the program name) |
| `TASKLANE_CLI_CREDENTIALS` | Names of the environment variables the agent needs (letters, digits, `_`, 3 to 64 characters). Passed to the container by name and scrubbed from output |

The example commands are the agents' documented non-interactive modes; flags change between versions, so check your agent's documentation. Run `tasklane doctor` and the console's agent test before real work.

## See also

- [Safety Model](Safety-Model) for the controls in one place
- [Prepared Environments](Prepared-Environments) so the developer can run a repository's tests
- [Configuration Reference](Configuration-Reference) for every setting

Source of truth in the repository: [plugins/engine-claude/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/engine-claude/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [plugins/engine-cli/engine_cli.py](https://github.com/kunci115/tasklane/blob/main/plugins/engine-cli/engine_cli.py), [Dockerfile.sandbox](https://github.com/kunci115/tasklane/blob/main/Dockerfile.sandbox), [docker-compose.egress.yml](https://github.com/kunci115/tasklane/blob/main/docker-compose.egress.yml).
