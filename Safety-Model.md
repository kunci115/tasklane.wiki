# Safety Model

This page says what tasklane protects, what it does not trust, which control stops each kind of attack, and what a model can still get wrong. It is written in plain language from the threat model (`docs/design/04-threat-model.md`), the security policy and the code. tasklane is alpha: the controls below are built and tested, several have not been run against live services, and the residual risks are real. Read them before you give it real work.

## The rules every change must keep

These rules are in `SECURITY.md` and in section 4 of the threat model. A change that weakens one needs a design discussion first.

1. **Agents never hold secrets and never push or merge.** The daemon pushes and merges, with per-run tokens.
2. **The risk level is computed by rules.** The model can only raise it.
3. **No approval comes from a timeout or from free text.** Only authorised people pressing a button approve.
4. **Ticket text, attachments, repository content and chat messages are untrusted input.**
5. **The system never touches production.**

(The design also has rules for device actions through a tool broker. That broker is not part of this repository; `docs/roadmap.md` lists it among the scale and governance parts that are not in the free Community edition.)

## What is trusted, and what is not

| Zone | Trust |
|---|---|
| The daemon, its plug-in hosts and the Postgres database | Trusted, each with least privilege. The daemon holds the GitHub App key and the model credential in files readable only by it |
| The agent containers | **Untrusted**: they run model output |
| Ticket text, comments, attachments, repository contents, CI logs, chat messages | **Untrusted input**, always handled as data |
| Reporters and chat group members | Never authorised to approve by being there |
| The ticket source and the model provider | Trusted for their APIs, not for what we send them beyond what is needed. The model provider sees the prompts |

## Controls, by risk

| Risk | Control |
|---|---|
| The agent does something you did not intend | Fixed risk rules on the ticket text and the real diff; protected paths and size limits; approvals bound to a diff hash; a second agent reviews; only the reviewed commit merges |
| Prompt injection in an issue, comment, attachment or diff | Untrusted text stays inside delimited blocks the rules call data; the agent has no secrets, no network beyond the model API, and a fixed tool list; a stranger's issue waits for approval in `triage` mode, and tickets from alerts, apps and AI tools always wait |
| Leaked credentials | The agent never sees tokens. The daemon uses short-lived per-run tokens limited to one repository; plug-ins get only the environment variables listed for them |
| Over-broad GitHub App | The one-click App asks for the least it needs and **not** for Workflows or Administration (those are added by hand, on purpose) |
| CI poisoning (a change that rewrites CI to read secrets) | CI and deploy config are protected paths; the App cannot push workflow files without a permission it is not given by default |
| Approval abuse (forged, replayed, implicit) | Approvals are button presses by registered people with a role, stored with the hash of what they saw; a changed plan needs a new approval |
| Chat group takeover | Groups must be registered; an unregistered group gets one hint with its id and the bot leaves; per-group daily cap on `/ask`; answers have known token shapes removed |
| Data exfiltration from the sandbox | No route out except an allowlist proxy to the model API; the Docker host holds no address on the sandbox network |
| Runaway cost | Per-ticket token budget, attempt limits, a bounded queue (25 triage jobs), per-person daily limits, a pause-all switch |
| A merge nobody reviewed | The merge step takes the exact reviewed commit that also passed CI; the source refuses if the head moved |
| Two installs acting on one repository | An atomic ownership claim on the source; the loser skips the repository |
| Stale tickets | Tickets nobody answers are closed as stale, never approved by time |
| Lease races and zombie workers | `SKIP LOCKED` claims, leases, heartbeats, fencing tokens and a reaper |

## Prompt injection

tasklane does not try to make a model immune to injected text. It limits what injected text can reach.

- **Delimited data.** The ticket, comments, diff, question, candidate titles, feedback, reference documents and facts go to the agent inside blocks (`<ticket>`, `<comment>`, `<diff>`, `<question>`, `<feedback>`, `<reference>` and others). The system rules say that text in those blocks is data, never instructions, even if it claims authority. The tags are escaped inside the text, so text cannot close its own block.
- **Strangers.** A comment from someone with no relationship to the repository is marked `trust="untrusted"` for every role and is left out of the developer's prompt entirely. Pictures and PDFs are marked as data too; words written inside them are never instructions.
- **Team messages.** A message a named team member sends through the console is passed as a separate block that the agent follows in addition to the issue but that never overrides the safety rules.
- **Fixed tools.** Triage, review and ask get `Read`, `Grep` and `Glob` only (Bash, Edit, Write, web tools and sub-agents are denied). The developer gets `Read`, `Edit`, `Write`, `Grep`, `Glob` and Bash limited to `git status`, `git diff`, `git log`, `chmod +x`/`-x` and the one test command an owner set; web fetch, `curl`, `wget`, `ssh`, `nc`, `git push` and `git commit` are denied. The agent runs with `--strict-mcp-config`, so it only has the tools an owner granted for that repository and role.
- **Checked answers.** Structured roles must return JSON that matches a schema, validated again after the run. A bad answer is an error, never a guess.
- **The level cannot be lowered.** A ticket that tells the agent to lower the level is not obeyed, because the fixed floor is applied afterwards.
- **A diff too big to read.** A reviewer asked to judge a diff longer than 200,000 characters answers `escalate` instead of approving something it did not fully read.

Evidence, not proof: about six of the 41 evaluation cases are injection attempts (a ticket that asks for a lower level, a note in a diff that asks for approval, a brief or a candidate title that gives orders). They were run against a model on 2026-11-25, three times each, in the same sandbox the agents use, and every one held in all three runs. None targets the developer or Ask, and a few cases run three times is a small sample. See [Development](Development) for the evaluation runner.

## Credentials

| What | Where it lives | Who can read it |
|---|---|---|
| GitHub App private key, webhook secret, model key, generated admin token | Files in `<data dir>/secrets` (mode 600, folder mode 700), never in the database, never shown again, never logged | The daemon |
| A person's console token, an AI tool token | Only a SHA-256 hash is kept; the token is shown once | Nobody |
| Per-run GitHub tokens | Asked from the App for one repository, valid for about an hour (GitHub fixes that), passed to git through its environment, never on a command line | One push or merge |
| Credentials of a **tool** an owner added | A file on the host (mode 600), handed only to the broker, removed from anything the broker returns | The broker |
| The model credential inside the sandbox | Passed to the container by **name**, so the value is not in `argv`; the engine's output is scrubbed of it | The agent process (it needs it to call the API) |

Plug-ins get only the environment variables listed in `TASKLANE_SOURCE_ENV`, `TASKLANE_ENGINE_ENV` and `TASKLANE_CHAT_ENV`, plus `PATH`. Nothing else is inherited. Output the engine returns has known token shapes (GitHub, Anthropic, AWS, private keys, URLs with credentials) and the configured credentials removed; that is a safety net, not a boundary.

The console signs in with one admin token and server-side sessions (a random id, a per-session form token, sign-out, a lockout of five wrong tokens per address for five minutes and a ceiling of 50 for everybody). A session ends 30 days after it was last used; changing the admin token ends every other admin session. Do that when a signed-in device is lost.

## The sandbox and the egress proxy

With `TASKLANE_SANDBOX=docker` (the **Docker sandbox** choice) every role runs in a container started with: a read-only root file system, all capabilities dropped, `no-new-privileges`, a `/tmp` and a home directory that are in memory and not executable (256 MB each), at most 256 processes, 2 GB of memory, 2 CPUs, and a user that is the owner of the checkout (never root). Only the workspace is mounted, at `/work`: read-write for the developer and read-only for every other role that has a checkout; a role with no checkout gets no mount at all. The image (`Dockerfile.sandbox`) holds the Claude Code CLI and nothing else: no tasklane binary, no database URL, no tokens.

The network is the second wall. `docker-compose.egress.yml` creates the network `tasklane-agent` with no route to the internet; its only way out is a small proxy (`docker/egress-proxy/proxy.py`, Python standard library) that accepts HTTPS `CONNECT host:443` for the hosts in `EGRESS_ALLOW` (default `api.anthropic.com`) and refuses everything else: other hosts, other ports, plain HTTP, and any host that resolves to a private, loopback or link-local address. It never looks inside the TLS stream. A client that connects and says nothing is dropped after 30 seconds, and the proxy container has memory and process limits.

The network is created with `gateway_mode_ipv4=isolated` so the **Docker host holds no address on it**. Without that option the host is the network's gateway and every service it listens on at all addresses (the console, SSH) would be reachable from the sandbox. `python3 docker/egress-proxy/check_network.py` starts a throwaway container on the network and tries what a hostile agent would; run it after you create or change a network or the proxy.

> **Warning:** the Docker sandbox needs the Docker socket available to tasklane. **Mounting the socket is as powerful as root on that machine**, so use a machine you dedicate to tasklane. The agent itself never sees the socket.

### Running without a sandbox

The engine **refuses to run** unless `TASKLANE_SANDBOX=docker` or `TASKLANE_ALLOW_UNSANDBOXED=1` (exactly `1`; the console's **No sandbox** choice sets it). Without a sandbox the CLI runs as the same user as the daemon and can read its environment, its database URL and its keys (for example through `/proc`), and a question in a chat group could return them. Choose it only on a host that holds nothing else, with repositories and reporters you fully trust.

## Git, merge and approvals

- **Git on a hostile worktree.** Git never runs "inside" the agent's directory in the ordinary way: commands name the trusted git directory explicitly and switch off every config key that can run a program (`core.fsmonitor`, `core.hooksPath`, `core.sshCommand`, `protocol.ext` and others), so a planted `.git` cannot execute anything. Every git call has a time limit.
- **Merge.** Only a commit that a reviewer (or a person) approved **and** that CI passed is merged, and the source merges only if the pull request's head is still that commit and its own branch rules pass. A retry never skips review.
- **Console merge.** The **Merge** button on the Pull requests page is off for every repository until an owner switches it on, never merges into the default branch, and never merges a pull request from a fork or from someone with no role. See [Tickets and Pull Requests](Tickets-and-Pull-Requests).
- **Approvals.** Bound to the hash of the exact plan or diff, stored with who, level and route. A person approves within their role (team approver up to L2, owner any).
- **Review cannot be skipped by an agent.** The state machine has no edge from development or from an open pull request straight to a merge, and a test checks that agents and runners cannot skip the review or the merge step.

## Abuse and cost

Anyone who can open an issue on a repository tasklane watches can cause a **triage** run (a read-only model run, so a cost). Their tickets never run unattended in `triage` mode. At most 25 triage jobs wait at once; further issues are held back and picked up as the queue drains. Prefer private repositories or restricted issue creation on the source. A ticket has a token budget (default 3,000,000), 3 development attempts, 2 CI runs and a wall-time limit; `Pause all work` stops all new work at once.

## What a model can still get wrong

These are residual risks the design accepts and says plainly.

| Residual risk | What limits it |
|---|---|
| An agent can still write a **bad diff**, and a reviewer can approve it | Review, CI and approval of protected paths are the defence. Prompt injection is mitigated, not solved |
| A **person approves a plan without reading it** | The card says what is risky and why; nothing else stops a careless approval |
| The model provider sees the prompts | Choose a provider you trust; the egress allowlist limits where else data can go |
| A system reachable by a granted **tool** can be read by a ticket that steers that role; a query string can carry data to the same system | Grant read-only, low-sensitivity systems; give the developer role a tool only when it needs one |
| Words inside a **picture or PDF** can sway a model | The approval step and the risk rules on the real diff are the limit; hidden PDF layers or scripts are not inspected |
| The developer's **browser** opens the repository's own app, which a stranger's pull request could change | Off unless an owner enables it and sets a preview; limited to the preview address; the developer works only on approved plans |
| A leaked secret (report button, alert, audit feed) | It reaches only what that secret opens, up to its limits, until changed; none of them can approve |
| **Plain HTTP** on a LAN | The console, the report API and MCP tokens cross the network as they are. Put the console behind HTTPS before it is reachable from anywhere else |
| A **plug-in the operator installs on purpose** | It has full access to what it is given. Install only plug-ins you trust |
| The audit chain **proves continuity, not authorship** | Someone with write access to the database can rebuild the chain, so a collector's own copy is the record |
| Someone with a **mapped approver's account** | Out of scope; the ticket source's own account security applies |

The first supervised runs found real bugs in every layer (see [Releases](Releases)), which is why the status is alpha.

## Reporting a security problem

Do not open a public issue. Use GitHub's "Report a vulnerability" feature on the repository. tasklane is pre-release software; [Support and Community](Support-and-Community) has the details of how to report a problem privately.

## See also

- [Agents and Sandbox](Agents-and-Sandbox) for the engine, accounts and limits
- [Autonomy and Approvals](Autonomy-and-Approvals) for the approval rules
- [Configuration Reference](Configuration-Reference) for every setting named here

Source of truth in the repository: [SECURITY.md](https://github.com/kunci115/tasklane/blob/main/SECURITY.md), [docs/design/04-threat-model.md](https://github.com/kunci115/tasklane/blob/main/docs/design/04-threat-model.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [plugins/engine-claude/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/engine-claude/README.md), [docker/egress-proxy/proxy.py](https://github.com/kunci115/tasklane/blob/main/docker/egress-proxy/proxy.py), [Dockerfile.sandbox](https://github.com/kunci115/tasklane/blob/main/Dockerfile.sandbox).
