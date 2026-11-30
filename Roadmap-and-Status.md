# Roadmap and Status

tasklane is **pre-release software: 0.1.0-alpha.6**. This page says what has run for real, what has only run against stand-in services, what is built, what is listed as next and what is not part of this repository, using the repository's own README and roadmap. "Run for real" means it ran against live GitHub and live Claude, not only in tests. The roadmap has no dates, and this wiki adds none and promises nothing beyond what the repository says.

> **Warning:** read the three lists below before you point tasklane at real work. Run a supervised dry run on a throwaway repository first.

## What has run for real, and what has not

**Verified.** The whole pipeline from issue to merge runs in tests against a real Postgres and git. Two supervised runs against live GitHub and live Claude (one-click App creation, a subscription token, the Docker sandbox) took issues to merged pull requests. Two installs on one repository were run side by side, and the developer was shown to act on reported feedback inside the sandbox. Those runs found and fixed seven bugs, which the CHANGELOG lists. GitHub webhooks have run for real (issue and comment events through a tunnel).

**Run live with stand-ins.** A real daemon on a scratch database, with the test plug-in as ticket source and engine and a pretend `docker`, was driven through every console page, the pipeline (hands-off `full`, `triage` with approval and rejection from the console, `full` with the risky-ticket setting), MCP with its tools and the installer for Claude Desktop, the report and alert APIs, `/metrics`, the audit export, Ask the AI streaming, the disk cleaner, pause and resume, and the watchdog. 106 checks passed. The optional GBrain gateway and the MCP tools that use it were also run against a real GBrain 0.60 (reads, one-source isolation, notes with their censoring), not with a model.

**Not yet run for real.**

- Telegram (a fake API only) and more than one approver.
- The newest features, tested against a stand-in ticket source and model only: the Pull requests page (AI review and Merge), New project and planning it with the AI, the branch pull requests go to, closing an issue once its change reaches the default branch, people with their own sign-in and model account, the developer's browser, messages to a running agent, pictures and PDFs in issues, and the SIEM endpoints.
- Cursor, Codex and the other AI tools over MCP (only the Claude Code CLI was tried), the installer for Claude Desktop in the app itself, the GBrain tools with a model, and the Docker route of the GBrain tutorial.
- The Knowledge page's tool broker with the Claude CLI in Docker (it was exercised with a fake agent and a real local HTTP server).
- Also listed in the roadmap: the generic engine with a real non-Claude agent, a real GitLab, the real Obscura binary, and a repository that uses GitHub's merge queue.

[docs/real-run-checklist.md](https://github.com/kunci115/tasklane/blob/main/docs/real-run-checklist.md) is a ten-step checklist for running the newest features once on a **throwaway organization**: connect GitHub and import open issues; review a pull request by hand; merge from the console; plan a new project; set the branch pull requests go to and watch the issue close after a merge commit; an issue whose work already exists; a knowledge note; and the Claude Desktop installer. Record what happened in an issue and remove the throwaway organization afterwards.

## Built

Each row is from `docs/roadmap.md`.

| Part | Status |
|---|---|
| Sync and registry (repository discovery, facts, ETags, webhooks) | Built; webhooks run for real |
| Postgres queue: `SKIP LOCKED` claim, leases, heartbeat, fencing tokens, reaper, checkpoints | Built and tested with injected races |
| State machine and approvals bound to a plan or diff hash | Built; run for real |
| Triage, developer and reviewer agents; deterministic risk floor; re-score of the real diff | Built; run for real |
| Runners: pull request, CI wait, merge of only the reviewed commit | Built; run for real |
| Admission control, retry and token budgets, stale tickets | Built |
| Console: setup, approvals, tickets, repositories, live map, replay, health | Built |
| Chat bridge (Telegram): `/ask`, `/task`, approvals by button, outcomes announced to the reporter's group | Built; tested against a fake API only |
| Changes asked for on the pull request by collaborators go back to the developer | Built; tested against a fake source only |
| Duplicate proposals (word overlap, optional model suggestion; a person decides) | Built |
| Per-repository notes and a `.tasklane.yml` that can only tighten | Built |
| Two installs on one repository (ownership claim) | Built; run for real |
| Agent sandbox: Docker container, egress allowlist proxy, optional screenshots with Obscura | Built; Obscura tested with a stand-in only |
| A GitLab ticket source (issues and merge requests) | Built; tested against a fake GitLab only |
| A generic engine for any command-line coding agent | Built; tested with a stand-in agent, not yet with Codex, Gemini or Aider |
| The plug-in protocol with a protocol version check, a guide and a tested template | Built |
| Operations: `tasklane doctor`, opt-in `/metrics`, a `runs` record of every model run, cleanup of stale tickets and orphaned containers | Built |
| The fix loop: red CI or a reviewer's "changes" sends the ticket back to the developer, limited by attempts and CI runs, then a person | Built; the loop ran for real, the check text is tested against a fake GitHub only |
| Evaluations of the model roles (41 cases, baseline comparison) and outcome metrics | Built; a first baseline from a real model run is committed (120 of 123 runs passed), to be written again when a prompt, the model or the engine changes |
| Several model accounts with an automatic switch when one runs out of usage | Built; tested with a stand-in CLI, not with real usage limits |
| Credit in the GitHub history for the person the agent works for, plus requested-by and approved-by trailers | Built; tested against a fake source. A real contribution graph was not checked |
| Threat-model tests (prompt-injection set for every role, lease races, approval binding) | Built |

## Next

These are the rows of the roadmap's "Next" table. They are directions, not commitments or dates.

| Part | Notes |
|---|---|
| More ticket sources (Gitea, Jira) | GitLab exists; others are the best way to contribute |
| A reviewer agent that looks at screenshots of the change | Needs a runner step that starts the preview at the pull request's head |
| Plans that list the files they will touch; a diff outside that list asks a person. Test-first as a repository rule | An idea from the "agent skills" workflow |
| Merge queue support (drive GitHub's native queue instead of refusing) | Today a repository with a merge queue fails the ticket with a clear message |
| Update with rollback, Kubernetes manifests, a public container image | Operations |

> **Note:** a container image is now published for each release (`ghcr.io/kunci115/tasklane:<tag>`, built by the release workflow), although the roadmap still lists "a public container image" under Next. The repository's compose files build from source; running the pulled image through them has not been verified.

## Not in this repository

The roadmap says some parts of the original design are scale and governance features that are not part of the free Community edition: the ticket gateway's attachments and push notifications, the device tool broker and its adapters, and managed shared memory. The interfaces they would use are public in `docs/design/03-plugin-interfaces.md`. The operations guide adds single sign-on, groups and roles finer than owner, team approver and member to the "not included" list.

## Limits you will meet

- GitHub is the only source that has run for real. GitLab is experimental, and the console does not show links to GitLab issues and merge requests yet.
- A repository that merges through GitHub's merge queue fails its tickets with a clear message.
- Prepared environments exist for Python, PHP, Node and Go, not for Rust: the developer of a Rust project writes code it cannot test in the sandbox, and the repository's CI runs the tests.
- Anyone who can open an issue on a repository tasklane watches can cause a triage run (a read-only model run, so cost). Their tickets never run unattended, and at most 25 triage runs wait at once.
- Mounting the Docker socket for the sandbox is as powerful as root on that machine; use a machine you dedicate to tasklane.
- The console's **Stop** for a running agent only reaches a run on the same host and process namespace.
- A downgrade path and a rolling upgrade are not among the things that were tested for alpha.6 ([Releases](Releases)).

## Where the newest status lives

The README's "Project status" section, [CHANGELOG.md](https://github.com/kunci115/tasklane/blob/main/CHANGELOG.md) and the GitHub releases page. If this wiki and the repository differ, the repository is right.

## See also

- [Releases](Releases) for what each alpha changed
- [Safety Model](Safety-Model) for the residual risks
- [Support and Community](Support-and-Community) for how to report what you saw in a real run

Source of truth in the repository: [docs/roadmap.md](https://github.com/kunci115/tasklane/blob/main/docs/roadmap.md), [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/real-run-checklist.md](https://github.com/kunci115/tasklane/blob/main/docs/real-run-checklist.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md).
