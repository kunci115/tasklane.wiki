# MCP for Developers

A developer can connect the AI tool they already use (Claude Code, Cursor, Codex, Gemini CLI, an editor's assistant) to tasklane over the Model Context Protocol, to ask where tickets stand, hand work over and answer the agent's questions without opening the console. The endpoint is `POST /mcp` on the console's address, the token is personal, there are six tools, and **no tool can approve, merge, release, stop, retry or change a setting**. A ticket made this way always waits for a person to approve its plan. This page covers setup, the tools, the Claude Desktop installer, limits and audit.

> **Note:** this was run with the real Claude Code CLI (2.1.314) against a scratch instance: it connected over HTTP with a token, listed the tools, made a ticket and read it back. Cursor, Codex, Gemini CLI and the editors were **not tried**; they take the same address and header. The installer for Claude Desktop is tested up to the file (its program was run by Node against the server) but the file was **not opened in the Claude Desktop app itself**.

## Give somebody access

1. Under **People**, add the person (a GitHub login, role `member`: a member cannot approve anything) and press **Create a sign-in** for them.
2. They sign in to the console and open **My account**. Under **AI tools (MCP)** they write a **Label (which machine or tool)** (up to 40 characters) and press **Create a token**.
3. The page shows the token **once**, with the commands to put it in a tool. Only its SHA-256 is kept, so a lost token is replaced, not recovered.

An owner who wants a token for themselves needs nothing first: the admin token has a **My account** page too. A person holds up to 10 tokens, one per machine or tool, each listed with the day it was last used and revoked on its own. A token is `tlm_` followed by 64 hexadecimal characters. It acts as **one person, with that person's role**, and it does not open the console.

## Connect a tool

**Claude Code**

```bash
claude mcp add --transport http orchestrator https://tasklane.example.com/mcp --header "Authorization: Bearer tlm_<your token>"
```

Then ask the tool to list the orchestrator's repositories. `claude mcp list` (or `/mcp` in Claude Code) shows whether it connected.

**Other tools** take the same address and the same `Authorization` header in their own settings, as JSON the way Cursor and Gemini CLI read it (the key for the address is `url`, or `httpUrl` in Gemini CLI):

```json
{"mcpServers": {"orchestrator": {"url": "https://tasklane.example.com/mcp", "headers": {"Authorization": "Bearer tlm_<your token>"}}}}
```

Where each tool keeps it differs (`bearer_token_env_var` in Codex, `servers` with `type: http` in VS Code); read the tool's MCP page. A tool that only speaks stdio can reach the endpoint through a bridge such as `mcp-remote`.

### A person without a terminal: Claude Desktop

The token page also shows **Download the installer**: a file, `tasklane.mcpb`, that holds that token and the console's address. The person opens it (double-click, or drag it onto the Claude Desktop window, or Settings, Extensions, Advanced settings, Install Extension), reads who it acts as and presses **Install**, then asks in a new chat for the orchestrator's repositories.

- It runs a program of about 140 lines (`assets/mcp-bridge.js`) with the Node that Claude Desktop brings; the program turns each line of MCP into one `POST /mcp`. The file is a zip you can open and read before installing.
- It is made in the server's memory when the token is made, kept for **15 minutes and three downloads**, for the person it was made for, and never written to disk. After that they make another token. It holds the token, so they delete it once it is installed.
- The computer must be able to reach the console's address. On a Team or Enterprise plan of Claude an admin may have limited which extensions can be installed (then the option is missing). Claude Desktop's own connector (Settings, Connectors) cannot be used: it runs from Anthropic's cloud and cannot reach a console on a private network.
- The file is not signed, so Claude Desktop may call its publisher unknown. Windows was not tried (the program was run on Linux).

## The tools

Every argument object is closed: an unknown field is an error the model can read. A failure the model can act on comes back as a result with `isError` ("there is no repository called x; these exist: ..."), not as a protocol error; a database message never reaches the model.

| Tool | Arguments | What it answers | Writes |
|---|---|---|---|
| `list_repositories` | none | The repositories with `repo`, `mode`, `takes_tickets`, `open_tickets` | no |
| `list_tickets` | `repo`, `status` (`active` default, `waiting`, `finished`, `all`), `mine`, `limit` (1 to 50, default 20) | Tickets, newest first, with state in plain words, `waiting_for`, risk level, pull request | no |
| `get_ticket` | `id`, or `repo` and `issue` | State and what happens next, the risk and why, the plan (cut at 4000 characters), the questions while it waits for an answer, approvals, pull request link, branch, attempts, the last error (cut at 600), the last 12 events | no |
| `create_ticket` | `repo`, `title` (one line, 200), `description` (Markdown, 8000) | The new ticket. The same title again in a day returns the first ticket with `created: false` | An issue on the source, a ticket, a triage job |
| `reply_to_agent` | `id`, `message` (up to 10000) | `answered` (the ticket waited for an answer: it goes on the issue and back to triage) or `queued` (the agent reads it at its next run) | A message |
| `orchestrator_status` | none | Who you are and your role, tickets made today against the limit, whether work is paused, jobs running and queued, tickets by state, how many wait for a person | no |

`repo` is `owner/name` in any case, or the name alone when one repository has it. A repository that is only watched takes no ticket. Hidden and archived repositories do not exist here, as in the console.

Four more tools exist **only when an operator sets them up** (see [GBrain Optional Memory](GBrain-Optional-Memory)): `knowledge_search`, `knowledge_recall`, `knowledge_page` (set `TASKLANE_MCP_KNOWLEDGE_URL`) and `knowledge_note` (set `TASKLANE_MCP_NOTES_URL` and `TASKLANE_MCP_NOTES_KEY_FILE`). Without those settings the endpoint lists six tools and a call of one of the four is "no such tool".

## What a token can and cannot do

It **can**: read the tickets of every repository the console shows (not the hidden or archived ones), make tickets, and answer the agent on the tickets the person made (owners and team approvers on any ticket).

It **cannot**: approve, reject, merge, release, stop or retry anything, or change a setting or a tool credential. What a tool says about a ticket is bounded and labelled as data: answers carry no diff, no issue body and no log, and long text is cut.

A ticket made through MCP:

- **always waits for a person to approve its plan**, whatever the repository's mode or level; its reason says "made through an AI tool (MCP): a person decides", and the Telegram request says `From: AI tool (MCP)` and whose it is;
- carries the label `from-mcp` on the issue and the text "Reported through MCP, by *who*";
- counts against **30 tickets a person a day** (a constant in the code, not a setting);
- when the agent asks a question on it, the owners get it on Telegram, like a ticket made in the console, because the person's tool may be closed.

## Limits and errors

| What | Limit |
|---|---|
| A request | One JSON-RPC message or a batch of at most 20, at most 128 KiB |
| Protocol versions | `2025-06-18`, `2025-03-26` and `2024-11-05`; a client asking for another gets the newest. A `MCP-Protocol-Version` header that names none of them is a `400` |
| Transport | Plain Streamable HTTP: one `POST`, one JSON answer, no stream, no session. A notification gets `202` and no body. `GET` and `DELETE` answer `405`, which is normal: the client tried to open a stream and carries on with `POST` |
| `401` | The token is wrong, revoked or not sent as `Authorization: Bearer` (all four cases look the same) |
| `403` | The request carried an `Origin` of another address (a browser, or a proxy that rewrites `Host`). A web page is never an MCP client, so this is checked before the token |

## Audit and revoking

Every call of a tool is a row in the audit log under the person's name: the tool, whether it worked and which token made it (its id and the label), never what was asked or answered. The audit has `mcp.token_created`, `mcp.token_revoked`, `mcp.tokens_revoked`, `mcp.installer_downloaded`, `mcp.ticket_created` and `mcp.call`. **People** shows each person's calls of the last seven days, **My account** the calls of each token, and **Activity** has an **AI tools** tab that says who used what ("the AI tool “manager laptop” used create_ticket"). Give each token a label that names the person or the machine: it is how the audit tells them apart, for example when an owner's token sits on a manager's laptop.

To take access away, the person presses **Revoke** on **My account** (a lost laptop). For somebody who left, an owner presses **Revoke all** in the *AI tools* column of **People** and **Remove**; removing a person removes their tokens. A revoked token stops working on the next call.

## Risks, plainly

- The token crosses the network as it is: plain HTTP on a LAN, like the console. Do not make the console reachable from outside before it is behind HTTPS. Whoever holds a token can read the tickets of every visible repository, make up to 30 tickets a day and answer on that person's tickets until it is revoked.
- A tool may read hostile text on the way and be told to file work. The one gate between that and code is the person who approves the plan; nothing here approves anything.
- A description that mentions a person or a team can notify them on GitHub: the description is the task, so it is not fenced the way an app's report is. The daily limit bounds it.
- There are no permissions per repository: everyone sees every visible repository, as in the console.

## See also

- [Reports from Your Apps](Reports-from-Your-Apps) for the same idea from an app instead of a person
- [Security Pipeline](Security-Pipeline) for the audit log and its export
- [Operations](Operations) for the settings

Source of truth in the repository: [docs/design/15-mcp-for-developers.md](https://github.com/kunci115/tasklane/blob/main/docs/design/15-mcp-for-developers.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-server/src/mcp.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/mcp.rs), [crates/tasklane-server/src/mcp/tools.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/mcp/tools.rs), [crates/tasklane-server/assets/mcp-bridge.js](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/assets/mcp-bridge.js).
