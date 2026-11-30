# Releases

Every tasklane release so far is a pre-release (`0.1.0-alpha.N`). This page lists them with what each added, says how to install and upgrade, and records what was tested for the newest one. The full list of changes is the [CHANGELOG](https://github.com/kunci115/tasklane/blob/main/CHANGELOG.md), and each release has a page on GitHub; this page does not replace either. The newest release is **0.1.0-alpha.6, published 2026-11-30** ([release notes](https://github.com/kunci115/tasklane/releases/tag/v0.1.0-alpha.6)).

## The releases

| Version | Date | What it added |
|---|---|---|
| **0.1.0-alpha.6** | 2026-11-30 | A small follow-up to alpha.5: the documents, the overview picture and the two mode cards of the Repositories page say what the code does, the examples and a screenshot use neutral names, and some tests are steadier. No new migration; nothing runs differently |
| 0.1.0-alpha.5 | 2026-11-30 | The biggest so far: about 90 changes and 22 new database migrations. A reviewer that reads the repository and runs **before** CI, review rules per repository, priorities and tickets that wait for others, branches brought up to date by tasklane, several agents at once, restart without taking the console down. A phone layout, a live agent log, Ask the AI that streams, an office view, weekly results, a disk cleaner. New: MCP for developers' AI tools, a report button for apps, prepared environments (Python, PHP, Node, Go), a watchdog, GBrain as an optional memory. **`full` now means hands-off** |
| 0.1.0-alpha.4 | 2026-11-11 | The security pipeline (signed alerts in, hash-chained audit out), the Ask the AI page, pictures and PDFs in issues, a real browser for the developer, **Message to the agent** on every unfinished ticket |
| 0.1.0-alpha.3 | 2026-11-10 | Tools the agents may use and documents they can read (Knowledge page), sign-in for people with their own token and their own model account, the admin token changeable in the console, **Plan it with the AI** and **New project**, **Import open issues**, **Branch pull requests go to**, the Pull requests page with **Review with AI** and **Merge**, a Big-O line in reviews |
| 0.1.0-alpha.2 | 2026-11-10 | The developer really receives feedback (failed checks, reviewer notes, people's comments), pull request feedback from people, repository rules and notes, duplicate proposals, a generic agent engine and a GitLab source (both experimental), an autonomy guide, `tasklane doctor`, `/metrics`, fixes from an independent security review |
| 0.1.0-alpha.1 | 2026-11-09 | The first pre-release: the pipeline from issue to merge, a token budget per ticket, stale tickets closed, two installs on one repository, the live map, guided setup in the console |

The CHANGELOG also has an entry for `0.0.1`, the first pre-release of the pipeline in tests, with no date.

## Install a release

A release is a tag `v<version>`. The tag builds an image, `ghcr.io/kunci115/tasklane:<tag>`, and a GitHub release. A tag with a hyphen is a pre-release and does not move the `latest` image, so pin the tag:

```bash
docker pull ghcr.io/kunci115/tasklane:v0.1.0-alpha.6
```

Or install from a clone, which is how [Getting Started](Getting-Started) does it:

```bash
git clone https://github.com/kunci115/tasklane && cd tasklane
git checkout v0.1.0-alpha.6
docker compose -f docker-compose.prod.yml up -d --build
```

> **Note:** the compose files in the repository build the image from source (`build: .`). Running the pulled image through them was not verified for this page.

## Upgrading

1. **Back up the database** with `pg_dump` ([Operations](Operations)).
2. Pull or check out the new version and rebuild. Migrations run when the daemon starts.
3. Run `tasklane doctor` and read the notes of the release.

Migrations are written to be expand-only: they add columns and tables and do not drop or rename in the same release, so the old binary keeps working until it has exited.

### Upgrading to alpha.6

- There are no new migrations: the database is the one alpha.5 uses (45 files). Back it up as always.
- Nothing runs differently. The only change in the program is the wording of the `triage` and `full` cards on the Repositories page; the rest is documents, the overview picture, a screenshot and tests.
- Coming from alpha.4 or older? Read the alpha.5 notes below as well.

### Upgrading to alpha.5

- The 22 new migrations take the schema from 23 to 45 files. None of them drops a table, column or index, renames anything or deletes rows; two relax a constraint on `runs`.
- **`full` now means hands-off.** A ticket in a `full` repository goes from issue to merged pull request with nobody asked. If you relied on `full` to stop at risky tickets, tick **Ask a person about risky tickets** in those repositories' settings after upgrading. `triage` mode, and tickets made from security alerts, apps or AI tools, still wait for a person.
- **Review comes before CI.** The order is now develop, pull request, review, CI, merge.
- The admin token you set in **My account** needs 5 characters, not 24 (`TASKLANE_ADMIN_TOKEN` in the environment still needs 24).
- A console session ends 30 days after it was last used (it used to end after 8 hours).
- Why CI failed reaches the developer on GitHub Actions only if the App has **Actions: Read**, which new Apps get; add it by hand to an existing App.

### What was tested for alpha.6

- The full CI on the release commit: Rust (format check, clippy, tests against Postgres), the Python plug-ins, the schema and the image build.
- A fresh install through `docker-compose.prod.yml`: first start, the admin token printed once, sign-in, every console page, the two changed cards on the Repositories page, `tasklane doctor` (45 migrations applied, two warnings: no Docker sandbox chosen, no public address set), and a restart. The same admin token worked after the restart.
- A live run of the whole app against stand-in ticket source and engine: 106 checks.
- An upgrade of a database written by alpha.5, with tickets, runs, people and messages in it: the migrations applied (45, as before), every row stayed as it was, and every console page and ticket page answered.

Not among the things tested: a downgrade path and a rolling upgrade. Not run for real: the same list as for alpha.5 below.

### What was tested for alpha.5

- The full CI on the release commit: Rust (format check, clippy, tests against Postgres), the Python plug-ins, the schema and the image build.
- A fresh install through `docker-compose.prod.yml`: first start, the admin token printed once, sign-in, every console page, `tasklane doctor`, and a restart. `tasklane doctor` reported 45 migrations applied with only two warnings (no Docker sandbox chosen, no public address set). The daemon stops in 1 to 3 seconds when idle, and the same admin token works after a restart.
- A live run of the whole app against stand-in ticket source and engine: 106 checks.
- An upgrade of a database written by alpha.4, with tickets, runs, people and messages in it: the migrations applied, every row stayed as it was, and every console page and ticket page answered.

Not among the things tested: a downgrade path and a rolling upgrade. Not run for real: Telegram, more than one approver, and the newest features against real GitHub and Claude ([Roadmap and Status](Roadmap-and-Status)).

## Behaviour that changed between alphas

| Since | Change |
|---|---|
| alpha.2 | Approving a ticket in a `triage` repository no longer switches the repository to `full`. You switch it yourself |
| alpha.3 | Merge from the console applies the same rules as tasklane's own work: a fork, a stranger's pull request, protected paths or a large change are never merged from the console. When a ticket stops with an error the comment on the issue is a fixed sentence, and the reason is shown only in the console |
| alpha.5 | `full` is hands-off; review comes before CI; a `watch` repository's jobs wait instead of being picked up and put back |

## See also

- [Development](Development) for how a release is cut
- [Roadmap and Status](Roadmap-and-Status) for what has run for real
- [Operations](Operations) for backup and upgrade

Source of truth in the repository: [CHANGELOG.md](https://github.com/kunci115/tasklane/blob/main/CHANGELOG.md), [.github/release-notes/v0.1.0-alpha.6.md](https://github.com/kunci115/tasklane/blob/main/.github/release-notes/v0.1.0-alpha.6.md), [.github/workflows/release.yml](https://github.com/kunci115/tasklane/blob/main/.github/workflows/release.yml), [CONTRIBUTING.md](https://github.com/kunci115/tasklane/blob/main/CONTRIBUTING.md).
