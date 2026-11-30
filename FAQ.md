# FAQ

Short answers to the questions people ask first, each with a link to the page that has the detail. Everything here describes release 0.1.0-alpha.5, which is an alpha: where something has only run against stand-in services, the answer says so.

## About tasklane

### What is tasklane?
A self-hosted pipeline that turns GitHub issues into reviewed pull requests with AI coding agents, and keeps a person in charge of the steps you choose. You run one daemon and one Postgres database. See [Concepts](Concepts).

### Is it an agent framework or a product?
A product you run: one daemon, one Postgres, a web console. The plug-in protocol is the extension point if you want to add a ticket source, an agent engine or a chat channel ([Writing a Plugin](Writing-a-Plugin)).

### How is it different from running a coding agent in CI?
tasklane is the layer around the agent: the queue, the risk rules, the approvals, the review step, retries, an audit trail and a console. You can swap the agent without changing how work is controlled ([Architecture](Architecture)).

### Is it ready for production use?
It is an alpha. The whole pipeline from issue to merge runs in tests against a real Postgres and git, and two supervised runs against live GitHub and live Claude took issues to merged pull requests. Several newer features have only run against stand-ins. Do a supervised dry run on a throwaway repository first, and read [Roadmap and Status](Roadmap-and-Status).

### What does it cost?
The software is free (Apache-2.0). You pay your model provider for tokens. Each ticket has a token budget (default 3,000,000, with cached input counted at its price); the console shows tokens, not money.

### Which models and trackers work today?
Claude through the Claude Code CLI (an API key or a subscription token) and GitHub Issues through a GitHub App. A GitLab source and a generic engine for other command-line agents exist and are experimental: they were tested with stand-ins, not against a real GitLab or a real Codex, Gemini CLI or Aider ([Agents and Sandbox](Agents-and-Sandbox), [Operations](Operations)).

### Does every developer need a Claude account?
No. One install can use shared accounts for everything. If each person has an account, people can sign in to the console and add their own: work then runs on the account of whoever approved it, with the shared accounts as the fallback. Use API keys for shared accounts; a subscription token is one person's plan ([Agents and Sandbox](Agents-and-Sandbox)).

### Is there a hosted or managed edition?
This repository is the free Community edition. The docs list single sign-on, groups and roles finer than owner, team approver and member as not included, and call them "planned for a managed edition". This wiki promises nothing about it.

## Safety and control

### Can it deploy or merge to production?
It never deploys, tags or releases by itself. It merges the reviewed pull request into the branch you set for the repository (the default branch unless you name another, such as `dev`). If you set a promote workflow, the **Release to production** button on a merged ticket only starts that workflow, and only for an owner or team approver ([Repositories and Settings](Repositories-and-Settings)).

### Can the agent push code or read my secrets?
No. Agents hold no tokens and never push or merge. The daemon pushes and merges with short-lived tokens limited to one repository. In the Docker sandbox the agent has no secret, a read-only root, no capabilities and a network that reaches only the model API ([Safety Model](Safety-Model)).

### Can text in an issue make the agent do something dangerous?
Ticket text, comments, diffs and chat messages are treated as untrusted data. Risk levels come from fixed rules on the text and the real diff, and the model can raise a level but never lower it. Approvals are bound to a hash of the exact plan or diff. A prompt-injection test set runs against every role. None of this is a guarantee; [Safety Model](Safety-Model) lists the residual risks.

### Does my code leave my machine?
The agent is the Claude Code CLI, so what it reads goes to the model provider as part of the prompt. The egress allowlist (default `api.anthropic.com`) limits where else the sandbox can connect. Choose a provider you trust.

### What stops a bad change from merging?
tasklane merges only a commit that a reviewer agent approved and your CI passed, and only if that commit is still the head of the pull request. Branch rules on the server (GitHub's) still apply. See [How It Works](How-It-Works).

### How do I make sure a person approves everything?
Set the repository to `triage` mode: every plan waits for a person. In `full` mode, a ticket goes from issue to merge with nobody asked since alpha.5; tick **Ask a person about risky tickets** to be asked about risky ones ([Autonomy and Approvals](Autonomy-and-Approvals)).

### Why did a ticket in a `full` repository not ask me?
Since alpha.5 `full` means hands-off. Risk is still recorded on the ticket, but it holds nothing back unless **Ask a person about risky tickets** is ticked for that repository. Tickets made from security alerts, apps or AI tools always wait for a person.

### Who can approve what?
An owner can approve any level, a team approver up to level 2, and a member cannot approve. A level 1 ticket needs nobody where the repository's mode lets it run by itself, but in `triage` mode every plan waits for an owner or a team approver. A person who is not registered cannot approve, whatever buttons they see ([Autonomy and Approvals](Autonomy-and-Approvals)).

### How do I stop everything?
**Pause all work** (bottom left of the console, owners only) stops job pickup at once (running jobs finish their current step). Setting a repository to `watch` stops all activity for it. **Stop and restart now** on a ticket ends a run in progress ([Tickets and Pull Requests](Tickets-and-Pull-Requests)).

## Running it

### What do I need to run it?
Docker with Compose, a GitHub account where you may create an App, and an Anthropic API key or a subscription token. [Getting Started](Getting-Started) walks through it.

### Does it need a public address?
No. For a local try it polls the ticket source every 60 seconds. GitHub webhooks need a public `https` address; set `TASKLANE_PUBLIC_URL` ([Getting Started](Getting-Started)).

### Can I run it without Docker?
The daemon runs from source with Postgres 14+ (see [Development](Development)). The agent sandbox needs Docker; without it the engine refuses to run unless you set `TASKLANE_ALLOW_UNSANDBOXED=1`, which is only for a host that holds nothing else ([Agents and Sandbox](Agents-and-Sandbox)).

### How do I back it up and upgrade it?
`pg_dump` the database and keep the `secrets` folder of the data directory. To upgrade, pull, rebuild and restart; take the dump first ([Operations](Operations), [Releases](Releases)).

### What happens when I restart the daemon during a run?
It stops claiming jobs, waits up to 120 seconds (`TASKLANE_DRAIN_SECS`), then puts what is still running back in the queue without using an attempt. With the split compose file the console restarts in seconds ([Operations](Operations)).

### How many tickets run at once?
By default two workers and one development run at a time. Raise `TASKLANE_MAX_DEV` only after you measure your CI capacity ([Configuration Reference](Configuration-Reference)).

### Where is my data kept?
In Postgres (queue, tickets, approvals, audit log, people, notes) and in the `/data` volume (git checkouts, live agent logs and the secrets saved from the console, as files with restricted permissions) ([Architecture](Architecture)).

### Can two installs work on the same repository?
Yes, without collision: the first to claim a repository through an atomic ref on GitHub owns it, and the other stays out of the way. The supported setup is one install per organization ([Operations](Operations)).

## Working with tickets

### What if my repository has no CI?
If GitHub reports no workflow at all and the pull request has no checks, tasklane treats CI as passed and says so in the ticket history. Nothing ran the tests, so run them another way or set a test command in the repository's settings ([Operations](Operations)).

### Where do pull requests go, and when does the issue close?
To the default branch, or to the branch you set under **Branch pull requests go to**. The issue is closed only when the merged commit is part of the default branch ([Repositories and Settings](Repositories-and-Settings)).

### Can I talk to an agent while it works?
You can leave a message on any unfinished ticket; it reaches the next run, with your name, and never overrides the safety rules. A run is one request to the model, so a message takes effect at the start of a run. **Stop and restart now** starts the run again at once with the message ([Tickets and Pull Requests](Tickets-and-Pull-Requests)).

### What happens with duplicate issues?
A new ticket whose title closely matches an earlier one of the same repository is held for a person to confirm or reject before any model run. The match is plain word overlap; an optional model suggestion can only name one of the 30 most recent tickets ([Tickets and Pull Requests](Tickets-and-Pull-Requests)).

### Can the agent run my tests?
Only where it has a runtime. The shared sandbox image has Node and no network. A prepared environment gives a repository's developer Python, PHP, Node or Go with its dependencies installed, so it can run the same checks CI runs ([Prepared Environments](Prepared-Environments)).

### Does tasklane write on public issues?
It writes one status comment per ticket and edits it in place, and a new comment only when a person is needed or the work ends. When a ticket stops with an error, the issue gets a fixed sentence; the reason is shown only in the console ([Tickets and Pull Requests](Tickets-and-Pull-Requests)).

### Can I tell the agents about my team's conventions?
Yes: notes for every repository or one, documents the agents read first, documents tasklane fetches for them, and read-only tools. Only people write them ([Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools)).

## Extending and connecting

### Can my developers use their own AI tool with it?
A developer's Claude Code, Cursor, Codex or Gemini CLI can connect to `POST /mcp` with a personal token to check tickets, hand work over and answer the agent. Only Claude Code was tried. It cannot approve or merge ([MCP for Developers](MCP-for-Developers)).

### Can my own app have a report button?
Yes. The app's server signs a call, and the report becomes an issue that always waits for a person ([Reports from Your Apps](Reports-from-Your-Apps)).

### Can a SIEM send alerts or read the audit log?
Yes, when you set a secret or a token for each direction. Alerts become tickets that always wait for a person; the audit log is polled as JSON lines, CEF or syslog ([Security Pipeline](Security-Pipeline)).

### Do I need GBrain?
No. It is an optional memory you run yourself; a fresh install never calls it ([GBrain Optional Memory](GBrain-Optional-Memory)).

### How do I add a ticket source or an agent engine?
Write a small program that speaks JSON lines over stdin and stdout, start from `plugins/_template`, and register it with an environment variable ([Writing a Plugin](Writing-a-Plugin)).

## Getting involved

### Where do I report a bug or ask for a feature?
In a GitHub issue ([Support and Community](Support-and-Community)). Report a security problem privately, not in an issue.

### How do I contribute?
Real-world test reports and new ticket-source or agent-engine plug-ins are the most useful contributions ([Development](Development)).

## See also

- [Troubleshooting](Troubleshooting) when something does not work
- [Concepts](Concepts) for the vocabulary
- [Home](Home) for all pages

Source of truth in the repository: [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docs/autonomy.md](https://github.com/kunci115/tasklane/blob/main/docs/autonomy.md).
