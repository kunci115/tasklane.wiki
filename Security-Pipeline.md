# Security Pipeline

tasklane is not a SIEM and does not detect or block attacks. It helps with the part after detection: an alert from your SIEM or scanner becomes a ticket, an agent proposes the fix as a pull request, a person approves, and the result is visible in the SIEM. There are two directions, and **both are off until you set a secret**: signed alerts come in at `POST /api/v1/alerts`, and a collector reads the hash-chained audit log at `GET /api/v1/audit` as JSON lines, CEF or syslog.

```text
SIEM / scanner --(signed alert)--> tasklane ticket --> triage --> person approves --> fix PR --> review --> merge
SIEM / collector <--(poll)-- tasklane audit log (hash-chained, secrets removed)
```

## Alerts in

Set `TASKLANE_ALERT_SECRET` (16 characters or more; a shorter value is ignored). Without it the endpoint does not exist (it answers `404`). Sign the exact request body with HMAC-SHA256 and send the hex digest as `X-Tasklane-Signature: sha256=<digest>`:

```bash
BODY='{"source":"scanner","fingerprint":"rule-5710:192.0.2.10","severity":"high",
 "title":"Brute force on /login","description":"900 failed logins from 192.0.2.10 in 5 minutes",
 "repo":"acme/storefront","details":{"count":900}}'
SIG=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$TASKLANE_ALERT_SECRET" -hex | sed 's/^.* //')
curl -X POST https://tasklane.example.com/api/v1/alerts -H "X-Tasklane-Signature: sha256=$SIG" \
     -H 'Content-Type: application/json' --data "$BODY"
```

| Field | Meaning and limits |
|---|---|
| `source` | Who sent it: letters, digits, `_ . -`, up to 40. Becomes the reporter `alert:<source>` |
| `fingerprint` | Identifies the alert, up to 200 characters. The same `source` and `fingerprint` while its ticket is open only adds to a counter (`200`, `"status":"duplicate"`); after the ticket is finished a new ticket is made and says the alert came back |
| `severity` | `info`, `low`, `medium`, `high`, `critical` |
| `title`, `description`, `details` | Text for the issue: 150, 8000 and 4000 characters. A title may not hold control characters |
| `repo` | `owner/name` of a repository tasklane works on. It must not be in `watch` mode |

The whole request is at most 64 KiB. Answers: `201` `{"status":"created","ticket":"<issue number>"}`, `200` `{"status":"duplicate","ticket":...}`, `401` (wrong signature), `404` (endpoint off, or unknown repository), `409` (the repository is only watched), `422` (a field is not acceptable) and `502` (the ticket could not be created). The issue is titled `[security alert] <title> (<8 characters of a hash of the fingerprint>)`.

What the alert can and cannot do:

- Its severity is a **floor** on the risk level: `info` and `low` level 1, `medium` level 2, `high` and `critical` level 3. Triage can raise it, never lower it.
- A ticket made from an alert **always waits for a person** to approve the plan, whatever its level or the repository's mode, and gets +30 priority.
- The alert's text goes into the issue inside a fenced block marked as data from the alert source. Anything that looks like an instruction in it is not one.
- It can open tickets (up to the repository's capacity to triage them), never approve them. A leaked secret lets a sender open tickets, not approve them. There is no timestamp in the signature, so a captured request can be replayed, which the duplicate rule turns into a counter while the ticket is open.
- Whether the diff is asked about again after the plan depends on the repository's mode (see [Autonomy and Approvals](Autonomy-and-Approvals)); nothing merges without the reviewer's approval of the exact commit and a passing CI.

Every alert is in the audit log (`alert.received`).

## Audit log out

Set `TASKLANE_SIEM_TOKEN` (16 characters or more); a collector sends it as `Authorization: Bearer <token>`. Without the setting the endpoint answers `404`; a wrong token answers `401`.

```bash
curl -s -H "Authorization: Bearer $TASKLANE_SIEM_TOKEN" \
  "https://tasklane.example.com/api/v1/audit?after=0&limit=1000&format=jsonl"
```

`?after=<id>&limit=<n>&format=jsonl|cef|syslog` returns events newer than `after`, oldest first. `limit` is 1 to 5000 (default 1000). The response header `X-Tasklane-Next` is the id to ask for next time. Polling every minute with the last id is enough for Splunk, Elastic, Wazuh or Sentinel; `cef` and `syslog` lines can go straight to a syslog input.

The three formats, one event per line:

- `jsonl` (content type `application/x-ndjson`): a JSON object with `id`, `at`, `actor`, `action`, `ticket_id`, `detail`, `prev` and `hash`.
- `cef`: a CEF line with the tasklane version, the action as name and signature, a severity, and the extension fields `externalId`, `rt`, `suser`, `cs1` (the ticket), `cs2` (the chain hash) and `msg` (the detail).
- `syslog`: an RFC 5424 style line with a structured-data part carrying the id, actor, ticket, `prev` and `hash`, facility local5.

```text
CEF:0|tasklane|tasklane|<version>|<action>|<action>|<severity>|externalId=<id> rt=<time> suser=<actor> cs1Label=ticket cs1=<ticket> cs2Label=chain cs2=<hash> msg=<detail>
```

The CEF severity is 7 when the action contains `refused`, `denied`, `failed`, `blocked`, `rejected` or `alert`, otherwise 3 (syslog: warning or info).

**The hash chain.** Every event carries `prev` and `hash`: the hash of the event before it. A collector that keeps what it read can tell that a row was removed or moved afterwards (a break in `prev`). The hash covers the **stored** event; it proves **continuity, not authorship**, and a person with write access to the database could rebuild the chain, so keep the collector's copy. Events are chained when they are first exported, in order.

**What is removed.** Values under names that look secret (`token`, `secret`, `password`, `passwd`, `authorization`, `credential`, `key`) are replaced with `[redacted]`; long text is cut at 500 characters and long lists at 50 items. Personal data inside an event's detail is not recognised by name.

**What is logged.** Approvals and rejections, merges and refused merges, retries, stops, messages to agents, sign-ins of people, alerts and reports received, people and settings changes, model account changes, console merges and promote presses, MCP token events and every MCP call (the tool and whether it worked, never what was asked), and disk cleaner passes. The **Activity** page shows the same rows, newest 200 first. Audit rows older than `TASKLANE_RETENTION_DAYS` (default 365, minimum 7) are deleted by the hourly housekeeping.

## Not covered

- tasklane does not read your logs or watch traffic; the SIEM, the WAF and bot or DDoS protection do that.
- Real-time response: the path from alert to merged fix takes minutes to hours.
- Closing the alert in the SIEM after the merge (a status call back) and per-vendor connectors are planned, not built.
- The SIEM endpoints have been tested against a stand-in, not against a real SIEM; the README lists them among the features not yet run for real.

## Threats this addresses

| Threat | Control |
|---|---|
| **A hostile or forged alert** opens tickets, floods the team, or hides instructions in its text | Off unless a secret is set; HMAC-SHA256 over the body with a constant-time check; the repository must be one tasklane works on and not in `watch`; the same alert only counts up; the text is fenced as data; severity can only raise the level; the ticket always waits for a person |
| **The audit feed leaks secrets or personal data, or rows are removed to hide an action** | Off unless a token is set (constant-time bearer check); values under secret-looking names are replaced and long text cut; each event carries the hash of the one before it |

## See also

- [Operations](Operations) for `/metrics`, the watchdog and retention
- [Reports from Your Apps](Reports-from-Your-Apps) and [MCP for Developers](MCP-for-Developers) for the other two ways a ticket arrives that always waits for a person

Source of truth in the repository: [docs/security-pipeline.md](https://github.com/kunci115/tasklane/blob/main/docs/security-pipeline.md), [crates/tasklane-server/src/siem.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/siem.rs), [docs/design/04-threat-model.md](https://github.com/kunci115/tasklane/blob/main/docs/design/04-threat-model.md) (T16 and T17).
