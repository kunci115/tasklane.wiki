# Repositories and Settings

Each repository tasklane can see has a mode, a set of settings that shape how its agents behave, notes, and an optional rules file in the repository itself. This page explains every one of them: the mode switch, the card buttons, each field in **Settings and protected paths** with its limits and default, branch settings, the promote workflow, review rules, hidden and archived repositories, and `.tasklane.yml`, which can only make tasklane stricter. Open **Repositories** in the console to follow along (owners only).

## The mode switch

Every card has a switch with three buttons: `watch`, `triage`, `full`. The change applies at once and is written to the audit log (`service.mode`).

| Mode | Effect | Details |
|---|---|---|
| `watch` | No reading, no model runs. Issues are ignored; jobs already queued for the repository wait until it is switched on. The ownership claim on the ticket source is given back | Archived repositories start here |
| `triage` | Plans every ticket and waits for a person to approve it. New repositories start here | [Autonomy and Approvals](Autonomy-and-Approvals) |
| `full` | Hands-off: issue to merge without a person, unless something fails. With **Ask a person about risky tickets** it stops at risky tickets | Switch it on when you trust a repository |

A repository's own `.tasklane.yml` can lower the mode with `mode_cap` (it can never raise it). Changing the mode does not touch tickets already waiting for approval.

> **Warning:** **Import open issues** turns every open issue into a ticket. In a hands-off `full` repository those tickets then run without anyone being asked. Import in `triage`, or be ready for a lot of pull requests. At most 25 triage jobs wait at once; the rest are "held back" and the card says so (press the button again later).

## The repository card

| Element | What it is |
|---|---|
| Name, `private` or `public`, language, "N need you" | `public` is shown as a warning: anyone can open issues on a public repository |
| `N open`, `N merged`, tokens (30 d), `active N ago` | Ticket counts, the model tokens used in the last 30 days, last activity |
| Pill `working on its own` / `asks first` / `idle` | `full` / `triage` / `watch` |
| **Import open issues** | Turns issues that were open before GitHub was connected into tickets (oldest first, up to 2000 looked at). It runs in the background and the card says what it did: "Import finished: N new ticket(s)" |
| **Hide from list** / **Show in list** | Keeps the repository out of the lists without stopping it (see below) |
| **Handled by another tasklane install** and **Take over** | Shown when another install owns the repository. **Take over** removes the other claim; a person decides, never automatic |
| **Settings and protected paths** | Opens the panel described next |

## Settings and protected paths

Press **Settings and protected paths** on a card. Everything below is saved with the single **Save** button.

### Protected paths (read-only list)

Shows the paths tasklane detected for the repository: a default list (`.github/workflows/`, `Dockerfile`, `migrations/`, `db/migrate/`, `terraform/`) plus every pattern in the repository's `CODEOWNERS`, read when the repository was first registered. "Changes to these always need approval of the exact diff, on top of the built-in list (CI config, Dockerfiles, migrations, keys)", in `triage` mode or in `full` mode with the careful setting. The console does not edit this list; add paths in `.tasklane.yml`.

### Fields

| Label | Default | Limits and effect |
|---|---|---|
| **Instructions for the agent** | empty | Up to 4000 characters, given to every agent that works on this repository. Example: "follow the existing code style; never change generated files" |
| **Test command the agent may run** | empty (or the prepared environment's command) | One command, up to 200 characters, one line, no parentheses. It is the **only** command beyond `git status`, `git diff` and `git log` the developer may run, matched exactly as typed. Do not put secrets in it: the agent can see it |
| **Preview: command that starts the app** and **Preview: port** | empty | Both or neither. The command is one line up to 300 characters; the port is 1024 to 65535. The sandbox starts the command before the agent so the agent can take a screenshot of the app. Needs the sandbox image built with Obscura and the egress-limited network (see [Agents and Sandbox](Agents-and-Sandbox)) |
| **Let the developer use a browser** | off | Needs the preview. Gives the developer a headless browser (open, click, type, read the page, console messages, network requests, screenshots) limited to the preview address, with 300 calls per run. If you tick it without a preview, everything else is saved, the browser stays off and the page says why |
| **Let the agents look at pictures and PDFs in the issue** | **on** | Screenshots and PDFs shown in the issue or its comments (up to 5 files, 5 MB each, type checked from the bytes) are downloaded by tasklane and opened by the agent. Files from people with no link to the repository are seen by triage only, never by the developer. Turn it off if issues may hold private pictures |
| **Ask a person about risky tickets, even in full mode** | off | In `full` mode, a risky ticket (level 2 or 3 by the text rules, an author who is not a collaborator, a protected path, a very big change, a reviewer who wants a person to decide) waits for approval of that exact plan or diff. Stored as `ask_on_risk` |
| **Ask instead of assuming (for repositories that handle money or data)** | off | Triage puts anything the work depends on that nobody settled into questions, and the ticket waits for the reporter; the developer changes only what the ticket asks, takes the narrower reading and ends with a `REMAINING:` line; the reviewer says what it could not verify. It changes what the agents are told; it adds no check, so a model can still assume |
| **Review rules for this repository** | empty | One rule per line, up to 10 lines of up to 200 characters, for example "Every new table has a migration". The reviewer checks them besides its fixed list; a broken rule is a `repo_rules` finding that sends the work back |
| **The reviewer may not block on** | empty | Categories, separated by commas, that are only noted on the issue and never sent back, for example `performance, missing_tests`. The seven categories are fixed: `ticket_mismatch`, `bug`, `security`, `missing_tests`, `breaks_existing`, `repo_rules`, `performance`. Any other word is refused with that list |
| **Branch pull requests go to** | empty (the default branch) | See "Branch settings" below |
| **Branch name pattern** | empty (`tasklane/{id}`) | See below |
| **Promote workflow** | empty | See below |
| **Documents the agents read first** | empty | One path inside the repository per line, up to 20, letters, digits and `. _ / -` only, no `..`. The agents are told to read them before they start, when they exist (for example `CONTRIBUTING.md`) |
| **Model** | empty (the connected account's default) | Up to 100 characters from letters, digits and `. _ : [ ] / -`. Set a name such as `claude-sonnet-5-5` to pin the model; the ticket page shows the model each run reported |

### Notes for the agents

Under the settings, **Notes for the agents** holds short facts every agent is told about this repository, for example "the staging branch is develop". **New note** takes 1 to 1000 characters; **Add note**, **Edit** and **Remove** are on each. Up to 20 notes are used, newest first, together with the notes for every repository (up to 10). Only people write notes: nothing a model or a ticket says is ever stored there. Do not put secrets in notes; the agents can repeat what they are told. See [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools).

### Environment for the developer

The runtime and dependencies of the repository, installed so the developer can run the tests. Off until an owner presses **Prepare environment**; then **Check again** and **Turn off** appear. If the server is not set up for it the card says it needs `TASKLANE_ENV_NETWORK` and `TASKLANE_ENV_PROXY`. See [Prepared Environments](Prepared-Environments).

## Branch settings

**Branch pull requests go to** is the branch tasklane opens pull requests against and merges into. Empty means the repository's default branch. Up to 100 characters from letters, digits and `. _ / -`; the branch must exist (the form checks it with the source). When it is not the default branch (for example `dev`), the issue stays open after the merge and tasklane closes it, with a note, once the merged commit is part of the default branch. The check runs on every sync pass. A squash merge of `dev` into `main` hides the original commit; close those issues by hand.

**Branch name pattern** says how tasklane names the branch it works on. Use it when the repository's CI checks branch names. Placeholders: `{id}` (the ticket's number in tasklane), `{issue}` (the issue number), `{slug}` (the title in short, lower case, up to 40 characters) and `{type}` (`fix` for an issue with a bug label, otherwise `feature`). The pattern needs `{id}` or `{issue}`, may use `{slug}` once, and is at most 100 characters. Example: `{type}/{issue}-{slug}` gives `feature/123-short-title`. The agent is told which branch it is on and does not make another.

A ticket keeps the branch and target it started with: changing the settings later cannot move work that is under way. If a ticket failed because of them (CI refused the branch name, or the pull request went to the wrong branch), change the settings and press **Try again**: the work starts again on a new branch cut from the new target, and when the new pull request opens tasklane closes the old one with a note and removes its branch.

## Promote workflow and the release button

**Promote workflow** is the file name, under `.github/workflows`, of the workflow that moves the release branch forward and creates the production tag, for example `promote-to-production.yml`. Set it, and the ticket page of a merged change shows a **Version bump** choice (`minor`, `patch`, `major`) and a **Release to production** button (owners and team approvers). It presses "Run workflow" on the default branch for you; the workflow keeps all its own checks. A second press within a minute is held back so one tag is not made twice. It needs the GitHub App to have **Actions: Read and write**; without it the button is refused with that reason and the by-hand steps below it still work. Every press is in the audit log as `release.promote_started`. tasklane itself never makes a tag. It looks for the release tag of a merged change every ten minutes (for changes merged in the last 90 days) and shows it on the ticket.

## Hidden and archived repositories

- **Archived** is set by the sync when the ticket source no longer lists a repository (you switched account or App, or access was removed). The repository leaves every list; it comes back by itself when listed again. **Show archived** brings archived ones into view.
- **Hidden** is a person's choice. **Hide from list** keeps a repository out of the Repositories list, the live map and its replay, the Tickets list, the Overview, Knowledge, Ask the AI, Pull requests, the chat group form and MCP; it **keeps working** as before, with its tickets, runs and approvals untouched (the ticket page itself still opens by its link). **Show hidden** brings them back into view; **Show in list** undoes it.
- `TASKLANE_HIDDEN_REPOS` hides full repository names (`acme/legacy,acme/sandbox`) the same way, with no button. It is read once at start; change it in the environment and restart.

## `.tasklane.yml`: rules a repository sets for itself

A repository may carry `.tasklane.yml` on its default branch. It can only make tasklane **stricter** in that repository, so a contributor cannot loosen anything by editing it. The file is read before each triage and each development run; if it cannot be read, the last known rules stay.

```yaml
protected_paths:        # extra paths that always need approval of the exact diff
  - payments/
  - config/prod.yml
max_diff_lines: 200     # a smaller diff limit than the install's (never a larger one)
mode_cap: triage        # the most this repository may be set to: watch, triage or full
always_ask: true        # every ticket waits for a person's approval
```

| Key | Accepted | Effect |
|---|---|---|
| `protected_paths` | A list of up to 50 entries of up to 200 characters, no `*`, no `..` | Added to the protected list. A directory (`payments/`) matches anywhere in the tree; a file name or a name prefix matches the last path part. Patterns with `*` are ignored |
| `max_diff_lines` | A number from 10 to 100000 | A smaller changed-lines limit than the install's 800. A larger value has no effect |
| `mode_cap` | `watch`, `triage` or `full` | Lowers the effective mode if the console's mode is higher |
| `always_ask` | `true` | Every ticket waits for approval, in any mode |

Other keys (a test command, auto-merge, instructions for the agent) are ignored **on purpose**: they would let repository content steer or loosen the pipeline. Only the first 500 lines are read; the format is a small subset of YAML (`key: value` lines and `- item` lists, comments after ` #`). Instructions for the agent and recorded notes are set in the console, not in the repository. The file is itself a protected path, so a change cannot remove a repository's own tightening without a person seeing it.

## Merging from the Pull requests page

A per-repository switch, **Merging from here**, lives on the **Pull requests** page, not on the card. It is off for every repository, and can be turned on only for a repository in `full` mode. See [Tickets and Pull Requests](Tickets-and-Pull-Requests).

## See also

- [Autonomy and Approvals](Autonomy-and-Approvals) for the modes and the risky-ticket setting
- [Agents and Sandbox](Agents-and-Sandbox) for preview, browser and model accounts
- [The Console](The-Console) for the rest of the pages

Source of truth in the repository: [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docs/autonomy.md](https://github.com/kunci115/tasklane/blob/main/docs/autonomy.md), [crates/tasklane-server/src/console/repos.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/console/repos.rs), [crates/tasklane-orchestrator/src/branch.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-orchestrator/src/branch.rs), [plugins/source-github/source_github.py](https://github.com/kunci115/tasklane/blob/main/plugins/source-github/source_github.py).
