# Knowledge, Notes, Documents and Tools

Agents work better when they know what your team knows. tasklane gives them three kinds of knowledge, all written only by people: short **notes**, **documents** (a path in the repository, or a page tasklane fetches for them), and read-only **tools** an agent may call while it works. This page explains each one, where to set it up, how credentials are held, and where the limits are. Everything lives on the **Knowledge** page (owners only) and on a repository's card.

![The Tools the agents may use table on the Knowledge page, with a team_memory tool and an error_tracker tool, their addresses, roles and call counts](https://raw.githubusercontent.com/kunci115/tasklane/main/docs/screenshots/knowledge.png)

*The **Tools the agents may use** table. Each tool has a name, an address, the repository it is for, the roles that may use it and a call count, with **Try**, **Turn off** and **Remove**.*

## The three kinds at a glance

| Kind | What it is | Who writes it | How agents get it |
|---|---|---|---|
| **Note** | A short fact, up to 1000 characters ("the staging branch is develop", "never touch `generated/`") | A person, on the Knowledge page (for every repository) or on a repository's card | Added to every agent's instructions for that repository |
| **Document** | A page that describes your systems: a path inside the repository, or an address (an internal wiki page, an API description, a runbook) | A person | Paths: agents are told to read them first. Addresses: tasklane fetches the text and hands it over as background data |
| **Tool** | A lookup an agent may make while it works: a `GET` below an address you grant | An owner | Through a broker on the host, with the credential added there |

> **Note:** nothing a model or a ticket says is ever stored in notes, documents or tools. The agent cannot add or widen any of them, and neither can `.tasklane.yml`.

## Notes

- **For every repository**: the Knowledge page, section **For every repository**, **New note**. Up to 10 notes are used.
- **For one repository**: the repository's card, under **Notes for the agents**, **New note**. Up to 20 notes are used, newest first.
- A note is 1 to 1000 characters. The team's notes for every repository are sent first, then the repository's own.
- Do not put secrets in notes. The agents can repeat what they are told.

The Knowledge page also gives an overview of each repository's notes, documents and instructions (edited on the repository's card). What is listed there is exactly what the agents are given.

## Documents the agents read

**From the repository.** On a repository's card, **Documents the agents read first** takes up to 20 paths inside the repository (for example `CONTRIBUTING.md`, `docs/architecture.md`), one per line. The agents are told to read them before they start, when they exist.

**From an address.** On the Knowledge page, **Documents the agents can read**: **Name**, **Address**, **For** (every repository or one), and an optional **Header name** and **Header value** (for example `Authorization`).

- tasklane fetches the page itself through the engine plug-in, the only part with network access: http(s) only, no redirects, text only, a size limit, and a lifetime of ten minutes after which it is fetched again. If the address fails, the last good text is used.
- The text reaches triage, development, review and project planning as a `<reference>` block that the system rules call **data, never instructions**. The agent has no network and never sees the header value; the fetcher removes it from anything it returns.
- Up to 8 documents (300,000 characters in all) are used per run.
- Point only at pages your own people write: what a page says is passed on as untrusted text.
- Each row of the table (**Name**, **Address**, **For**, **State**) has **Read now**, which fetches the page once and shows what the agent would get, **Turn off** (or **Turn on**) and **Remove**. The **State** column says `read` with the size and age, "not read yet", or the failure. Uploads and an external wiki are not supported yet.

## Tools

A tool lets an agent look something up while it works, for example a database schema or an internal API. It can only **read**: a `GET` below the address you give, only for the tools you list for that repository and role, with a limit on calls per run. tasklane does the reading with the credential; the agent has no network and never sees it. Answers reach the agent as data, not instructions.

### How it works

For each run, the engine plug-in on the host starts a **broker** that listens on a Unix socket in a private directory and points the agent's CLI at a small MCP server (`tl_mcp_shim.js`) that runs next to the agent. In the sandbox the script and the socket directory are mounted read-only and no network is added (the image already has Node). The shim forwards each call to the broker, which checks a per-run token, makes the `GET` with the credential, removes the credential from anything that comes back, and returns text.

What an agent can do: call the tools granted for this run, with a `path`; nothing else. By construction:

- only the tools granted for this run, only below the granted base address (a path that starts with `/`, no `..`, no scheme or host from the agent);
- only the allowed paths if the tool lists any;
- at most the tool's calls per run, and at most 400,000 bytes in all (100,000 per call);
- no redirect followed, nothing but text returned, secrets removed;
- a user, a password or a token is never sent over plain `http` (only to a loopback address, for tests).

Unsupported: tools that write, database drivers (put an HTTP service in front of a database), MCP servers started by the repository, and anything that needs a network inside the sandbox.

### Adding a tool

On the Knowledge page, **Tools the agents may use**. There are three forms.

| Form | Credential | Belongs to |
|---|---|---|
| **A plain address, or one fixed header** | None, or one header value (the header name is letters, digits and dashes; the value is one line of at most 2000 characters) | Every repository or one |
| **A user and a password** (HTTP basic authentication) | A user (no colon, no spaces) and a password; the address must be `https` | Exactly one repository |
| **Accurate Online, read only** | An API token and a signature secret | Exactly one repository |

Common fields:

| Field | Limit |
|---|---|
| **Tool name** | Lower-case letters, digits and underscores, starting with a letter, up to 31 characters (for example `db_schema`) |
| **Base address** | An `https` address (an `http` address only for a tool without a credential), no user name or password in it, up to 500 characters |
| **For** / **Repository** | Every repository, or one |
| **What it is (the agent reads this)** | Up to 200 characters, one line. Say which paths exist, because the agent reads it |
| **Only these paths** | Optional, one per line, each starting with `/`, `*` is one path segment, up to 40 patterns. The agent's path must match one of them, or nothing is read |
| **Agents that may use it** | Tick `triage` and `reviewer` (the default), `developer` only if it really needs one, and **ask (console chat)** to let a conversation on the Ask page use it. At least one |
| **Calls per run** | 1 to 100 (20 by default) |

Up to 50 tools can exist. A tool of the same name on a repository replaces a global one. Use **Try** (it takes a path and runs one call the way the agent would) to see what an agent would get before you rely on a tool, **Turn off** to switch one off, and **Remove** to delete it. Use is counted per tool and shown.

### Credentials: a different `.env` for each repository

The sandbox the agents work in has no secret and no network, so a repository's own `.env` is never placed in it. A tool with a credential belongs to **exactly one repository**: that is how each repository gets its own. The credential is entered in the console, kept in a file on the host (mode 600, like the GitHub App key), shown to nobody and never given to the agent; it is never stored in the database. The broker adds it and removes it from anything it returns. Two repositories can each have a tool of the same kind with a different token.

**Accurate Online** is read-only by construction. The broker accepts only `/<module>/list.do` and `/<module>/detail.do` of the modules you list (a default list is filled in, 40 at most), so nothing that saves, changes or deletes can be requested, whatever the token may do. Pages are capped (50 rows, **Largest page**), requests to one token are spaced (4 a second) across every run on the host, and a busy answer is waited out. Leave the address empty and tasklane asks Accurate which database the token belongs to, which also proves the token and the signature secret before anything is stored; press **Add and check the token**. Use a token made for a user who may only view, and a clone of the database before the real one, because whatever is read becomes part of what the model sees and can appear in a pull request or a comment. If Accurate moves a database to another host, remove the tool and add it again.

### Tools in Ask the AI

A tool that names the `ask` role can be used in a conversation on **Ask the AI**. The tools in use are listed above the conversation ("Looks things up in"). They are given **only to a question asked in the console by a signed-in person, never to a question from a chat group**: anyone in a group can ask, so what a tool reads (money, internal notes) must not be reachable from there.

## Where to put a rule that must never be missed

If a piece of context is part of correctness for a repository, put it in the repository itself (`AGENTS.md`, `docs/`), in a note, or in a path under **Documents the agents read first**. Those travel with every run. A tool is called by the agent and may be skipped, or may fail; a failing tool returns an error for that one call and does not fail the run, the ticket or the queue.

## Residual risks, plainly

- Whatever a granted tool reads becomes part of what the model sees and can appear in a pull request or a comment. A system reachable by a tool is readable by a ticket that steers that role, and a query string can carry data to that same system. Grant read-only, low-sensitivity systems, and give the developer a tool only when it needs one: it writes code on the strength of issue text from other people.
- Documents and tool answers are untrusted text. They can inform an agent; they cannot give it permission, raise a level or approve anything.
- This path has been tested with a fake agent and a real local HTTP server; the Knowledge page's tool broker with the Claude CLI in Docker is listed as not yet run for real (see [Roadmap and Status](Roadmap-and-Status)).

The optional [GBrain](GBrain-Optional-Memory) connection is one such tool: a read-only lookup of a memory you run yourself.

## See also

- [Repositories and Settings](Repositories-and-Settings) for the repository's own notes and documents
- [Safety Model](Safety-Model) for the controls around tools
- [Agents and Sandbox](Agents-and-Sandbox) for what the agent can and cannot do

Source of truth in the repository: [docs/design/07-agent-tools.md](https://github.com/kunci115/tasklane/blob/main/docs/design/07-agent-tools.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [plugins/engine-claude/tool_broker.py](https://github.com/kunci115/tasklane/blob/main/plugins/engine-claude/tool_broker.py), [crates/tasklane-server/src/console/knowledge.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/console/knowledge.rs).
