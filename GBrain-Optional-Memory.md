# GBrain Optional Memory

[GBrain](https://github.com/garrytan/gbrain) is a separate memory service: pages, facts and search over Postgres, reached by MCP. tasklane does **not** need it, and a fresh install never calls it. This page is for a team that already runs GBrain, or wants to, and would like its agents (and, with one setting each, its developers' AI tools) to look things up there. **You set GBrain up yourself.** If you do not, nothing changes: that is the default. The connection was written against GBrain 0.60 and run against one source; the Docker route has not been tried.

## Short answers

| Question | Answer |
|---|---|
| Is GBrain required? | **No.** tasklane has no setting that must be set and calls nothing of it until you run the gateway and register a tool for it |
| What does tasklane keep in its own Postgres? | The queue, tickets, approvals, audit log, notes, documents and tools. None of it moves to GBrain |
| If GBrain is down, does work stop? | **No.** Only a lookup of GBrain context fails, and only that call |
| Does GBrain decide anything? | **No.** Risk levels, approvals and merges come from fixed rules and people, never from what a GBrain page says |
| Can a person read GBrain through tasklane? | **Yes, if you set it up**: with `TASKLANE_MCP_KNOWLEDGE_URL` set, a person's AI tool gets `knowledge_search`, `knowledge_recall` and `knowledge_page`. Unset, those tools do not exist |
| Can a person write to GBrain through tasklane? | **Only one short, censored, unverified note, and only if you set it up**: with `TASKLANE_MCP_NOTES_URL` and `TASKLANE_MCP_NOTES_KEY_FILE` set there is one more tool, `knowledge_note` |
| Can an agent write to GBrain? | **Only a short note, and only if you switch it on** through the gateway's key file |

## Four optional uses

1. **Context for agents.** Knowledge that does not belong in a repository (a decision and its reason, vocabulary, the habits of one team) that the agents of one repository can look up while they work.
2. **Reading for people.** A developer's AI tool, connected to tasklane's MCP endpoint, reads GBrain through a gateway of its own.
3. **Notes from people.** The same tool can leave one short note for the next one.
4. **Notes from agents.** An agent that learned something durable can leave one claim.

tasklane never stores its state, audit or approvals in GBrain.

## How it is wired

The agents run in a Docker sandbox that can reach only the model API. They get no token and no route to GBrain, and should not: GBrain usually holds more than one project. tasklane calls GBrain on their behalf through the **tools** of the Knowledge page (a read-only `GET`; see [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools)). GBrain speaks OAuth and MCP, so a small **gateway** sits between them and holds one GBrain client's credentials:

```text
agent (sandbox) -> tool broker (on the host) -> gateway 127.0.0.1:18095 -> GBrain (OAuth, MCP)
a person's AI tool -> POST /mcp (token) -> tasklane -> gateway 127.0.0.1:18097 -> GBrain (read only)
a person's AI tool -> POST /mcp (token) -> tasklane -> POST /note on 127.0.0.1:18098 -> GBrain (one fact, untrusted)
```

The gateway is one Python file using only the standard library (`contrib/gbrain-context-gateway/`). **The gateway and tasklane must be on the same machine**: it listens on `127.0.0.1` only, and tasklane sends a credential header over plain HTTP only to a loopback address. If tasklane runs in Docker, the gateway has to be reachable at `127.0.0.1` from inside it; that route has not been tried.

| Request | Returns |
|---|---|
| `GET /search?q=<text>&limit=<1..10>` | Pages that match, best first |
| `GET /page?slug=<slug>` | One page |
| `GET /recall?q=<question>` | Saved facts ranked for the question |
| `GET /note?text=<one claim>&ref=<id>` | Saves one short note as an unverified fact (off unless the key file exists) |
| `POST /note` | The same for a person's AI tool, sent by tasklane with who the person is |
| `GET /healthz` | `ok` when the gateway is up (not when GBrain is) |

Answers are cut at 20 KB and a query at 200 characters (a question or slug at 300).

## Let agents read GBrain

1. **Give the project its own GBrain source** (an isolated slice of the brain): `gbrain sources add myproject --path ~/knowledge-sources/myproject --no-federated`.
2. **Create a read-only client for that source only**: `gbrain mcp grant tasklane-myproject --harness claude-code --profile memory-reader --source myproject --federated-read myproject --url https://<gbrain host>/mcp --credentials-out ~/.config/gbrain-context-gateway/credentials.json`, and keep the file at mode 600.
3. **Run the gateway**: copy `gbrain-context-gateway.py` to `~/.local/bin`, the unit `gbrain-context-gateway.service` to `~/.config/systemd/user/`, then `systemctl --user daemon-reload && systemctl --user enable --now gbrain-context-gateway`. Set `GBRAIN_LOCAL_URL` to a GBrain address the host can reach. The journal says `gbrain context gateway on 127.0.0.1:18095 -> ... (reads on, notes off)`.
4. **Register the tool** on the Knowledge page: a name such as `myproject_context`, the address `http://127.0.0.1:18095`, no header, the repository, the roles that may use it and a call limit. Press **Try** with `/search?q=something`. Say in the description which paths exist (`/recall?q=`, `/search?q=`, `/page?slug=`), because the agent reads it.
5. **Write the context** to that source only. Put in decisions and their reasons, terms, habits and past mistakes. Leave out what the repository already says, real data and credentials.

**Check that it is isolated**: ask the gateway something that belongs to another project (`curl -s "http://127.0.0.1:18095/recall?q=<a question about another project>"`). It must return nothing. A scoped client that returns pages of other projects is wrongly scoped; fix the grant before an agent uses it, and run the check again after a GBrain upgrade.

### Let agents leave a note (optional)

An agent can leave one claim of at most 280 characters. Add the `write` scope and the `remember` operation (nothing destructive) to the client, make a key (a random string in `~/.config/gbrain-context-gateway/notes-key`, mode 600, or the file named by `GATEWAY_NOTES_KEY`), restart the gateway, and register a **second** tool for it: a name such as `myproject_notes`, the header `X-Notes-Key` with the key, the roles that may write (not **ask**), a call limit of 3 and the allowed path `/note`. Without the key file `/note` answers 404 and nothing can write. The gateway keeps one line only, replaces passwords, keys and tokens with `[redacted]`, stores a new fact starting `[agent note, unverified]` with `content_origin: tool_output` (GBrain keeps it as untrusted), saves the same text twice in a day once, and allows 10 an hour and 30 a day. Nothing is overwritten or deleted. Treat every note as a lead to check, not a fact.

## Let people read GBrain over MCP

The three tools exist **only when `TASKLANE_MCP_KNOWLEDGE_URL` is set**; without it the endpoint has six tools and nothing about GBrain. The person never holds a GBrain credential; the gateway does, and every call is in tasklane's audit log under the person's name (the tool and whether it worked, never what was asked). You choose what the person may read by choosing the gateway:

- **The same source as the agents**: point the setting at the agents' gateway (`http://127.0.0.1:18095`).
- **More than the agents**: run a second instance (`gbrain-context-gateway-people.service`, port 18097) with a read-only client of its own that may read more, and point the setting at it. **Give that instance to no agent**: an agent reads ticket text that may be hostile and must not be steered into the rest of the brain. The people's instance must have the notes switched **off**. Everyone with a token then reads everything that client reads, so give a token only to a person who may.

```text
TASKLANE_MCP_KNOWLEDGE_URL=http://127.0.0.1:18097
```

The address must be `http://` and on this machine (`127.0.0.1`, `localhost` or `[::1]`); any other address stops the daemon from starting. The journal then says `MCP knowledge tools: on, reading through http://127.0.0.1:18097 (...)`. Unset the setting and restart to switch it off.

## Let people leave a note over MCP

`knowledge_note` exists **only when `TASKLANE_MCP_NOTES_URL` and `TASKLANE_MCP_NOTES_KEY_FILE` are both set**; one without the other stops the start. It goes through a third gateway instance (`gbrain-context-gateway-notes.service`, port 18098) whose GBrain client may only `remember` (the reading client and the writing client are two clients on purpose: a leaked read credential cannot write and a leaked write credential cannot read).

```text
TASKLANE_MCP_NOTES_URL=http://127.0.0.1:18098
TASKLANE_MCP_NOTES_KEY_FILE=/home/you/.config/gbrain-context-gateway/people-notes-key
```

tasklane checks the text (one line, 1 to 600 characters, a subject of letters, digits and `. _ / # : -` up to 60), refuses before any request if the key file is missing or blank, stops a loop (30 an hour and 150 a day for one person, counted from the audit log), sends `{text, about, by}` to `POST /note` with the key in `X-Notes-Key`, and records the call, never the text. The gateway censors passwords, keys, tokens **and personal numbers and addresses**, labels the fact `[tool note, unverified]`, stores it as one new fact on the entity `team-notes` (GBrain keeps it as `external_untrusted`), and allows 100 notes an hour and 500 a day for everybody. tasklane reads the key file on each note, so a new key needs no restart. No pattern catches a person's name or a salary written in words: read the notes now and then and correct a wrong one in GBrain.

## Gateway settings

| Variable | Default | Meaning |
|---|---|---|
| `GATEWAY_CREDENTIALS` | `~/.config/gbrain-context-gateway/credentials.json` | The client's credentials file (mode 600, never printed) |
| `GBRAIN_LOCAL_URL` | `http://127.0.0.1:3131` | A GBrain address the host can reach |
| `GATEWAY_PORT` | `18095` | The loopback port to listen on |
| `GATEWAY_NOTES_KEY` | `~/.config/gbrain-context-gateway/notes-key` | The note route's key file; no file, no route |
| `GATEWAY_NOTES_STATE` | `~/.local/state/gbrain-context-gateway/notes.json` | Counters and a day's repeats for the note route |
| `GATEWAY_NOTES_ENTITY` | `agent-notes` | The entity a note is stored on |
| `GATEWAY_NOTES_PER_HOUR`, `GATEWAY_NOTES_PER_DAY` | `10`, `30` | Note limits, kept across restarts |
| `GATEWAY_NOTE_MAX` | `280` | The longest note (the people's notes unit: 600) |
| `GATEWAY_NOTE_LABEL` | `[agent note, unverified]` | What every note begins with |
| `GATEWAY_NOTE_WHO` | `A tasklane agent through the context gateway` | The start of the note's provenance |
| `GATEWAY_READS` | `on` | `off`: `/search`, `/page` and `/recall` answer 404 |
| `GATEWAY_CENSOR_PERSONAL` | `off` | `on`: personal numbers and addresses are replaced as well as passwords and keys; add your country's number formats to the `PERSONAL` list in the script |

## When GBrain or the gateway is down

| What is down | What the tool returns | What else happens |
|---|---|---|
| The gateway | "the address could not be reached" | Nothing else; the daemon stays ready |
| GBrain (gateway up) | "the address answered 502" | Nothing else |
| Both back | The normal answer, with no restart | |

An error comes back as the result of that one call. It does not fail the run, the ticket or the queue; the agent works with the ticket, the repository and the notes it has. Each call, failed or not, counts toward the call limit of the run. If context is part of correctness, put the rule in the repository or in a note, which travel with every run. To check the gateway: `GET http://127.0.0.1:18095/healthz`, and run **Try** on the tool. Client tokens expire; the gateway asks for a new one when it needs one.

## What to keep out of GBrain pages that agents read

- Anything you would not paste into a ticket: real customer or finance data, credentials, personal data.
- Instructions. What a page says is passed on as untrusted text, like a ticket body. It can inform an agent; it cannot give it permission, raise a level or approve anything.

## See also

- [MCP for Developers](MCP-for-Developers) for the endpoint these tools sit on
- [Knowledge, Notes, Documents and Tools](Knowledge-Notes-Documents-Tools) for how tools work
- [Roadmap and Status](Roadmap-and-Status) for what has not run for real

Source of truth in the repository: [docs/gbrain.md](https://github.com/kunci115/tasklane/blob/main/docs/gbrain.md), [contrib/gbrain-context-gateway/README.md](https://github.com/kunci115/tasklane/blob/main/contrib/gbrain-context-gateway/README.md), [docs/design/15-mcp-for-developers.md](https://github.com/kunci115/tasklane/blob/main/docs/design/15-mcp-for-developers.md).
