# The Console

The console is the web interface the daemon serves itself: setup, approvals, tickets, repositories, people, a live map of the agents at work, replay, a conversation with the AI about a repository, and health. This page walks through every page with the exact labels you will see. It is server-rendered HTML with a little JavaScript, responsive (laptop, tablet, phone), light and dark, and installable as an app. Pages refresh by themselves every few seconds while the tab is open, and still work without JavaScript. All data in the screenshots is invented.

## Who sees what

An owner (and anyone signed in with the admin token) sees the full menu. A **member** (a person an owner created a sign-in for, with the role `member`) sees only the work and their own account.

| Menu item | Owner | Member |
|---|---|---|
| Overview, Live map, Tickets, Pull requests, Ask the AI, My account | yes | yes |
| Repositories, New project, Connections, Model accounts, Knowledge, People, Chat groups, Activity, Health & setup | yes | "Owners only" |
| **Pause all work** | yes | no |

Members can look at pull requests but cannot press **Review with AI**, **Merge** or the merging switches. Whether a person may **approve** depends on their role, not on the menu: see [Autonomy and Approvals](Autonomy-and-Approvals).

## The frame

The left menu lists the pages. At the bottom: **Pause all work** (or **Resume work** while paused), the state `Running` or `Paused`, a button for light and dark, and sign out. **Pause all work** asks you to confirm; running steps finish, nothing new starts. A badge on **Overview** counts tickets that need a person. To install the console as an app, open it in Chrome or Safari and choose "Install" or "Add to Dock".

## Overview

![Overview: four counters, the Needs you list and the Pipeline board with the columns New, Needs you, Working, Checking and Done](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/overview.png)

*The Overview. Top: four counters, "waiting for your decision", "in progress", "merged in the last 7 days" and "stopped, need a person". Below, **Needs you**: a list of tickets that wait for a person, each with a **Review** or **Look** button. At the bottom the **Pipeline** board with five columns.*

- The header says "Live. This page updates by itself." (refresh every 5 seconds) and has an **Open tickets** button.
- Until the install is complete a **Getting started** card shows at the top (see [Getting Started](Getting-Started)).
- **Needs you** lists up to eight tickets: "Waiting for approval" with **Review**, or "Stopped and needs a person" with **Look**; "and N more" links to the full list. It also holds possible duplicates and merged tickets that are not finished.
- **Pipeline** columns: **New**, **Needs you**, **Working**, **Checking**, **Done**. Each column keeps one height and scrolls inside, with compact cards (title, repository, level pill, age). Up to 40 tickets per column (30 in **Done**) and a link "+N more, see all tickets". Closed tickets leave the board after 7 days.

## Live map

The Live map draws repositories, tickets and agents. Two switches at the top: **Galaxy** or **Office** (the choice is remembered, and `/map?view=office` opens the office), and **Live** or **Replay**.

![The galaxy view: repositories on a lower tier, agents on an upper tier, tickets as coloured dots, a legend and a Working now panel](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/live-map.png)

*Galaxy, live. The legend names the agents (Triage agent, Developer agent, Reviewer agent, CI, PR and merge, You (approvals)) and the ticket colours (Needs you, Failed, Merged, Pull request). The **Working now** panel on the right lists what each agent is doing. The buttons on the left zoom, turn and reset the view.*

**Galaxy.** Repositories sit on the lower tier, agents on the upper one. Dots are tickets coloured by state; diamonds are open pull requests, tied to their repository and, when tasklane opened them, to their ticket. A line from a dot or a diamond to an agent means that agent has it. Agents glow while they work. Tickets waiting for you gather at the **You (approvals)** node, so a pile-up is visible at a glance. Drag to turn the map, scroll or pinch to zoom, right-drag or Shift-drag to move it, double-click to reset, click a ticket to open it and a diamond to open the pull request on GitHub.

![The office view: desks for triage, developers, review, release, a CI lab, an inbox, a break room and an amber approvals desk, with cards saying who works on which ticket](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/office.png)

*Office. The strip above the room counts "3 agents working", "8 need you", "1 waiting" and "1 merged in 24 h" and has a **Full screen** button. The zones are INBOX, TRIAGE, YOU · APPROVALS, BREAK ROOM, DEVELOPERS, CI LAB, REVIEW and RELEASE. A card over a desk names the agent, the time on the task, the ticket and what it is doing now.*

**Office.** The same work as a small office seen from above. An agent sits at its desk while it has a task, with a card that names the ticket, the time on it and what it is doing this moment (read from the live log of the run); it waits in the break room otherwise. Tickets waiting for a step lie on trays where they wait, the ones that need a person pile up on the amber desk of "You" with a bell, tickets in CI light the lamps of the CI lab, and a merge is stamped and adds a box to the pallet of the day. The names and faces are decoration: they say nothing about a model or a run. Hovering a card shows the ticket's title, state and level; clicking opens the ticket. The office is live only (no replay) and costs the server nothing while nobody has the view open.

> **Note:** the Office view reads its data from `/map/office`, which is not on the list of requests a member may make (the map, its data and the replay are). In this release `/map/office` answers a member with 403 ("Owners only"), so the Office view cannot load its data for a member; treat it as an owner's view.

![Replay: the galaxy with a time slider, a Play button, a speed selector at 1200x and a range selector at last 24 hours](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/replay.png)

*Replay. A **Play** button, a time slider with the clock ("Nov 30, 09:43:55 AM" in this picture), a speed selector and a range selector.*

**Replay** plays back the galaxy. Speed: 1x, 10x, 60x (the default), 300x or 1200x. Range: last hour, last 6 hours, last 24 hours (the default) or last 7 days. Idle time is skipped. Replay data holds only the event type and a few state fields, never ticket text.

## Tickets

**Tickets** opens on what is still open. Tabs, each with its count: **Open** (in work or waiting for a person), **Needs you**, **In progress**, **Failed**, **Done** (merged or closed) and **All**. The search box ("Search by title, number or repository") filters the current tab; with tickets in more than one repository a **Repository** box shows one repository only. The table has the columns **Ticket**, **Repository**, **State**, **Level** and **Updated**, 25 rows per page with a pager. A merged ticket that left work for a person shows as "Merged, not finished" and counts under **Needs you**; a closed ticket says how it closed ("Closed: done", "Closed by a person", "Closed: duplicate", "Closed: nobody answered").

### A ticket page

The page has the repository and issue number in the crumbs, the title, the state and level pills, and the buttons **Issue** and **Pull request** (links to the source). Then, top to bottom:

| Card | Shows |
|---|---|
| Stepper | `Plan`, `Approval`, `Develop`, `Pull request`, `Review`, `CI`, `Merged`, with where the ticket stands |
| **Answer the agent's question** | When triage asked questions: the questions and one box. It appears by itself the moment the agent asks |
| **Your decision** | When a person is needed: whether you approve a plan or the exact change, why, **Approve** and **Reject**, and a reference |
| **Is this a duplicate?** | Possible duplicate: **Yes, close it as a duplicate** or **No, handle it as a new ticket** |
| **Nothing needed changing** | The developer found nothing to do: **It is done: close the issue**, **Try again**, **Close the ticket only** |
| **This ticket stopped** | A failed ticket: the reason, **Try again** and **Close it** |
| **Merged, but not finished** | Something is left for a person: **It is done: close the issue** |
| **Live agent log** | What the agent says and which tool it calls, refreshed every two seconds ("running" or "last run") |
| **Order in the queue** | The priority and where it came from; owners and team approvers can **Set** another number (0 to 100) or press **Back to the rules** |
| **Message to the agent** | Send a message to the next run, or **Stop and restart now** while a run may be going on |
| **Where it goes** | The branch it merges into, whether it reached the default branch, the release tag, and the steps to put it live |
| **Plan**, **The change** | The plan text and the full colour diff, with **Expand or collapse all** |
| **What happened** | A timeline in plain sentences: "Picked up the issue", "Planned it as level 2", "Approved by a person", "Pull request #64 opened"... |
| **Details** | Repository, issue, opened, reported by, branch, attempts, model tokens and the model that ran |

![A ticket page waiting for a decision, with the stepper, the Your decision card, the live agent log, the queue priority, a message box, Where it goes, the plan, the diff, a timeline and a Details card](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/approve-a-change.png)

*A ticket page for "Add an index for payout lookups" at level L2. The **Your decision** card names the reasons (a database migration and a protected path) and offers **Approve** and **Reject**.*

How to use these cards is in [Tickets and Pull Requests](Tickets-and-Pull-Requests).

## Repositories

![The Repositories page: three tiles explaining watch, triage and full, filter tabs, and repository cards with a mode switch, counts, Import open issues and Settings and protected paths](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/repositories.png)

*Repositories. Three tiles describe `watch`, `triage` and `full`; the tabs **All**, **Full**, **Triage**, **Watch** filter by mode; each card has a mode switch (`watch`, `triage`, `full`), counts, **Import open issues**, **Hide from list** and **Settings and protected paths**.*

The page offers a search ("Search repositories"), **Show archived** and **Show hidden**, 12 repositories per page. A line says which install this is ("This install is called ...") and why: it claims a repository on the ticket source the first time an issue arrives, so a second tasklane on the same repository stays out of its way. A card shows the name, `private` or `public`, the main language, "N need you", open and merged counts, the model tokens of the last 30 days, "active N ago" and a pill: `working on its own` (full), `asks first` (triage) or `idle` (watch). Every setting is in [Repositories and Settings](Repositories-and-Settings).

> **Note:** in release 0.1.0-alpha.5 the `triage` card still says "The first approval switches the repository to full", and the `full` card still describes the behaviour from before alpha.5. Neither is true: an approval never changes the mode, and `full` is hands-off. The cards are corrected on `main` and will be right in the next release. See [Autonomy and Approvals](Autonomy-and-Approvals).

## Ask the AI

![Ask the AI: a conversation about a repository with a streamed answer that has a list and a table, a question box, and a Tell the agent working on a ticket section below](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/ask.png)

*Ask the AI about a repository. The header says "It reads the code and the team's notes, and looks things up in the tools shown below. It changes nothing." A line "Looks things up in" names the tools this conversation may use. The answer is formatted (here a list and a table). The box says "Ask about this repository"; below it, "Enter sends, Shift+Enter adds a line. The answer appears as it is written." and the section **Tell the agent working on a ticket**.*

Pick a repository and press **New conversation**. The answer appears as it is written, with what the AI looked at shown live and folded into one line when done; **Stop** ends it; a closed or reloaded page reattaches and carries on; **Ask again** follows a failure or a restart. A conversation belongs to the person who started it; the page shows the last 200 messages while the AI still sees the earlier ones. **Draft the issue** turns the conversation into a title and a description you edit, and **Create the issue** opens it on the repository, where it is triaged like any other. Owners and team approvers can also send a message from the conversation to an unfinished ticket of the same repository. Tools (Knowledge page) are available here only if ticked **ask (console chat)**, and only for a signed-in person, never for a Telegram group.

## New project

Start from nothing. The form asks for **Organization**, **Repository name**, **One-line description**, **Template** (`Blank`, `Python (.gitignore)`, `Node (.gitignore)`, `Rust (.gitignore)`, `Go (.gitignore)`, `PHP (.gitignore)`), **Who can see it** (`Private (recommended)` or `Public`) and **Brief for the first ticket (optional)**. **Create the project** makes a private repository by default with a README, a `.gitignore` for the template and a `.tasklane.yml` that keeps `.github/` behind a person, registers it in `triage` mode and turns the brief into the first ticket. **Plan it with the AI first** asks what it needs (up to five questions), then proposes up to eight small tickets you edit or untick; nothing exists until you confirm. It needs the App to be installed on an organization with all repositories and to have the Administration permission (write), which tasklane does not request by default; a personal account cannot be used because GitHub Apps cannot create repositories there.

## Pull requests

Open pull requests in every watched repository, whoever opened them, read from the ticket source (refreshed at most once a minute; **Refresh** forces it). Columns: **Repository**, **Pull request**, **By**, **Branch**, **Updated**, **AI**. **Review with AI** (or **Review again**) has a read-only reviewer read the diff and post its opinion as a comment on the pull request; the row then shows a verdict (`no changes needed`, `changes asked`, `needs a person`, `failed`) with the notes and a Big-O analysis. The **Merge** button appears only under strict conditions, described in [Tickets and Pull Requests](Tickets-and-Pull-Requests). The section **Merging from here** lists, per repository, whether merging from this page is `on` or `off` (off for every repository until switched on, and only possible for a repository in `full` mode).

## Connections

Where tasklane gets its tickets and how its agent works. A **GitHub** card (`connected`, `one step left` or `not connected`, with **Connect GitHub**, **Install the App**, **Disconnect**), an **Agent (Claude)** card (`ready`, `choose isolation` or `not connected`, with **Connect the agent** or **Change settings**), and a **Chat** card that points to **Chat groups**. Secrets are saved on the server and never shown again. The flows are in [Getting Started](Getting-Started).

## Model accounts

The accounts the agent works with, first to last: **#**, **Account**, **Kind**, **Token** (last four characters), **State** (`ready`, `disabled`, or sleeping with the time left) and **Last problem**. Actions: **Up**, **Down**, **Disable** or **Enable**, **Use now** and **Remove**. **Add an account** takes a **Name**, a **Kind** (`Claude subscription token` or `Anthropic API key`) and a **Token**. See [Agents and Sandbox](Agents-and-Sandbox).

## Knowledge

![The Tools the agents may use table on the Knowledge page, with a team_memory tool and an error_tracker tool, their addresses, repositories, roles, call counts and the buttons Try, Turn off and Remove](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/knowledge.png)

*The **Tools the agents may use** table. Columns: Tool, Address, For, Roles, Used. Each row has a path box with **Try**, and **Turn off** and **Remove**. The first tool in this picture reads an optional [GBrain](GBrain-Optional-Memory).*

What you tell every agent: notes for every repository, an overview of each repository's notes and documents, **Documents the agents can read**, and **Tools the agents may use**. Only people write these. See [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools).

## People

Who can approve changes ("Being in a chat group never gives that right"). Tiles for the roles `owner`, `team approver` and `member`; a table with **Where**, **Identity**, **Role**, **Credit in GitHub history**, **Console sign-in** and **AI tools**; and **Add a person** (**Where they approve**: Telegram or GitHub, **Their id there**, **Role**). A Telegram id is a number. **Create a sign-in** makes a console token for a person (shown once). **Revoke all** removes a person's AI tool tokens. **credit me** is the opt-in for commit credit; see [Tickets and Pull Requests](Tickets-and-Pull-Requests).

## Chat groups

Register Telegram groups: three steps (add the bot, register the group, use it), a table (**Channel**, **Group id**, **Repository**, **Questions per day**) and the form **Register a group**. See [Chat and Telegram](Chat-and-Telegram).

## Activity

![The Activity page on the AI tools tab, listing calls an AI tool made through MCP with the token's label](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/ai-tools.png)

*Activity, tab **AI tools**: "Everything tasklane and people did, newest first." Each row says when, who and what, for example "the AI tool “live test” used knowledge_note", with the ticket if there is one.*

Everything tasklane and people did, newest first, 200 rows. Tabs: **All**, **Tickets**, **Chat**, **Settings** (changes to a repository's mode, visibility, profile and environment) and **AI tools** (calls made through MCP, under the person's name and the label of the token).

## Health and setup

![Health and setup: the setup checklist, the connections table, the work queue and the results of the last 30 days](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/health-and-setup.png)

*Health & setup. Left: the **Setup checklist**. Right: **Connections** (Database, Ticket source, Agent engine, Agent isolation), **Work queue** (waiting, running now, gave up) and **Results, last 30 days**.*

Cards, in order:

- **Setup checklist**: the same five steps as the Getting started card.
- **Connections**: `Database` (`connected`), `Ticket source` and `Agent engine` (`running` with the plug-in's name and version), `Agent isolation` (`sandboxed` or `not sandboxed`).
- **Work queue**: jobs waiting, running now and "gave up", and "Nothing is stuck." or how long the oldest waiting job has waited.
- **Results, last 30 days**: merged, merged on the first try, median time to merge, needed a person after failing, times CI came back red, approved and rejected by people; and a **By week** table (Monday to Sunday, UTC, the last eight weeks) with **Week**, **Merged**, **First try**, **Median time to merge**, **Tokens a ticket**, **Needed a person**, **CI red** and **Approved / rejected**. "First try means one development attempt, no red CI and no change requested by the reviewer."
- **Last 24 hours**: runs by role with **Runs**, **Median**, **Slowest 1 in 20**, **Longest** and **Tokens**.
- **Disk**: free space, how the disk is doing (`Enough room`, `Getting low`, `Low`, `Almost full`), the cleaner (`On` or `Dry run`), what it would remove, and the owner's button **Run now (plan only)**.
- **Recent failures**: the last five failed tickets with their reason.

![The Last 24 hours table by role and the Disk card showing free space, the dry-run cleaner, a table of images, build cache and volumes, and the last pass](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/health-disk.png)

*The **Last 24 hours** card (roles dev, reviewer, triage and a total) and the **Disk** card: "166 GB free", the pill "Enough room", and "Dry run: cleaner only plans, deletes nothing", with a table of what each class holds and what is planned to be removed.*

What the numbers mean is in [Operations](Operations).

## My account

![My account: signed in as the admin, the Admin token form, and the AI tools (MCP) card with a token table and a Create a token button](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/my-account.png)

*My account for the admin sign-in: **Signed in as** the admin with the role `owner`, the **Admin token** form (New token, Again, Change) and the **AI tools (MCP)** card with a table of tokens (Label, Token, Made (UTC), Last used (UTC), Calls, 7 days) and **Create a token**.*

Who you are signed in as, and the model account that does your work. A person who signed in with their own token can add **Your model account** (a Claude subscription token or an API key) here. The admin sign-in can change the admin token (at least 5 characters; a short token is easy to guess and the lockout is what protects it; the one in the environment stops working until the stored hash is removed). Everyone can make AI tool tokens; see [MCP for Developers](MCP-for-Developers).

## On a phone

![The Overview on a phone: the menu as a row of tabs, the counters stacked, the Needs you list and the Pipeline columns](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/phone.png)

*The Overview on a phone. The menu becomes a scrolling row of tabs with **Pause all work** and the theme and sign-out buttons above it; the counters stack; the pipeline columns scroll sideways.*

The ticket page stacks its two columns below 980 pixels, and the Tickets list shows each ticket as a block. Open the console in Chrome or Safari and choose "Install" or "Add to Dock" to use it as an app.

## See also

- [Tickets and Pull Requests](Tickets-and-Pull-Requests) for working a ticket
- [Repositories and Settings](Repositories-and-Settings) for every per-repository switch
- [Operations](Operations) for the Health numbers

Source of truth in the repository: [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-server/src/console/](https://github.com/kunci115/tasklane/tree/main/crates/tasklane-server/src/console), [docs/design/12-office-view.md](https://github.com/kunci115/tasklane/blob/main/docs/design/12-office-view.md).
