# tasklane

tasklane is a self-hosted pipeline that turns GitHub issues into reviewed pull requests with AI coding agents, and keeps a person in charge of the steps you choose. You run one daemon and one Postgres database, connect a GitHub App and an AI agent, and decide for each repository how much a person has to approve. This wiki describes release **0.1.0-alpha.5** (2026-11-30).

> **Note:** tasklane is **pre-release (alpha)**. The whole pipeline from issue to merge runs in tests against a real Postgres and git, and two supervised runs against live GitHub and live Claude took issues to merged pull requests. Several newer features have only run against stand-in services. [Roadmap and Status](Roadmap-and-Status) says exactly which, and it is worth reading before you point tasklane at real work. Do a supervised dry run on a throwaway repository first.

## What it is, in five lines

1. You open an issue (or an app, a chat or an AI tool opens one for you).
2. A read-only agent reads the issue and the code and writes a plan; fixed rules, not the model, set the risk level.
3. A person approves the exact plan when you want that, always in `triage` mode and, if you ask for it, for risky tickets in `full` mode.
4. A developer agent writes the change in an isolated git workspace; tasklane opens the pull request, a second agent reviews it, your CI runs, and tasklane merges **only the commit that was reviewed**.
5. It merges into the branch you set for the repository (the default branch unless you name another one, such as `dev`). It never deploys or releases by itself; promotion is yours.

## The pipeline

![How tasklane handles an issue: triage, risk level, approval when needed, development, re-check, pull request, CI, review, merge](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/img/how-it-works.svg)

*The picture shows the steps in order: GitHub issue, triage agent (read-only), risk level from fixed rules, approval of the exact plan or diff when a person is needed, developer agent in an isolated git worktree, re-check of the real diff, pull request, reviewer agent, your CI, merge of the reviewed commit. [How It Works](How-It-Works) has the exact order, the states and the retries.*

## What tasklane is, and is not

| tasklane is | tasklane is not |
|---|---|
| The layer around a coding agent: a durable job queue, deterministic risk rules, approvals, retries, an audit trail and a web console | Another coding agent. The agent (Claude through the Claude Code CLI today) is one replaceable part |
| A product you run: one daemon, one Postgres, a console served by the daemon | A hosted service or a framework you embed |
| Self-hosted, Apache-2.0 licensed, free; you pay your model provider for tokens | A way to deploy. It merges the reviewed pull request into the branch you chose and stops. It never deploys, tags or touches production |
| Extensible through plug-ins (ticket source, agent engine, chat channel) that speak JSON lines over stdio | A SIEM, a scanner or a monitoring tool. It turns signed alerts into tickets and exports its audit log, nothing more |

## Start here

| You want to | Read |
|---|---|
| **Evaluate** it: what it does, what it risks, what is proven | [Concepts](Concepts), [How It Works](How-It-Works), [Autonomy and Approvals](Autonomy-and-Approvals), [Safety Model](Safety-Model), [Roadmap and Status](Roadmap-and-Status), [FAQ](FAQ) |
| **Install** it | [Getting Started](Getting-Started), then [Operations](Operations), [Configuration Reference](Configuration-Reference) and [Troubleshooting](Troubleshooting) |
| **Use the console** day to day | [The Console](The-Console), [Tickets and Pull Requests](Tickets-and-Pull-Requests), [Repositories and Settings](Repositories-and-Settings), [Chat and Telegram](Chat-and-Telegram) |
| **Connect your own tools** | [MCP for Developers](MCP-for-Developers), [Reports from Your Apps](Reports-from-Your-Apps), [Security Pipeline](Security-Pipeline) |
| **Extend or contribute** | [Writing a Plugin](Writing-a-Plugin), [Architecture](Architecture), [Development](Development), [Support and Community](Support-and-Community) |

## All pages

**Start**: [Getting Started](Getting-Started), [Concepts](Concepts), [How It Works](How-It-Works), [Autonomy and Approvals](Autonomy-and-Approvals), [Safety Model](Safety-Model)

**Using tasklane**: [The Console](The-Console), [Repositories and Settings](Repositories-and-Settings), [Tickets and Pull Requests](Tickets-and-Pull-Requests), [Agents and Sandbox](Agents-and-Sandbox), [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools), [Prepared Environments](Prepared-Environments)

**Connect**: [MCP for Developers](MCP-for-Developers), [Reports from Your Apps](Reports-from-Your-Apps), [Security Pipeline](Security-Pipeline), [Chat and Telegram](Chat-and-Telegram), [GBrain Optional Memory](GBrain-Optional-Memory)

**Run it**: [Operations](Operations), [Configuration Reference](Configuration-Reference), [Troubleshooting](Troubleshooting), [FAQ](FAQ)

**Build on it**: [Writing a Plugin](Writing-a-Plugin), [Architecture](Architecture), [Development](Development)

**Project**: [Roadmap and Status](Roadmap-and-Status), [Releases](Releases), [Support and Community](Support-and-Community)

## Support and license

- Questions and ideas: [GitHub Discussions](https://github.com/kunci115/tasklane/discussions). Bug reports: [GitHub Issues](https://github.com/kunci115/tasklane/issues) (see [Support and Community](Support-and-Community)). Security problems go through GitHub's private "Report a vulnerability" feature, never a public issue.
- tasklane is free and open source under the Apache-2.0 license. If it is useful to you, you can support its development on Ko-fi: <https://ko-fi.com/tasklaneproject>.
- The three typefaces bundled in the console are under the SIL Open Font License 1.1; see [Support and Community](Support-and-Community#license-and-third-party-notices).

## See also

- [Getting Started](Getting-Started) for the install and the first-run checklist.
- [Releases](Releases) for what changed in each alpha.

Source of truth in the repository: [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docs/roadmap.md](https://github.com/kunci115/tasklane/blob/main/docs/roadmap.md), [LICENSE](https://github.com/kunci115/tasklane/blob/main/LICENSE).
