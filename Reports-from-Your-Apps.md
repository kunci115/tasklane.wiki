# Reports from Your Apps

A person who uses one of your apps finds a bug and wants it fixed. They have no GitHub account and should not need one. The **report button** in your own app sends the report to tasklane, which turns it into a ticket on the app's repository, where the usual flow takes over: triage, a person approves the plan, the agent works, CI, review, merge. The app's **server** signs a short token and makes one API call; there is no SDK, the whole client is an HMAC and a POST, and the browser never sees the secret. What the user wrote is treated as data, and the ticket **always waits for a person**.

## How it works

```text
user clicks "report a problem" in your app
  -> your app's server signs a token (app name, person, repository, 15 minutes) and calls POST /api/v1/report
  -> tasklane checks the signature, the token's life, the person's id, the repository against the app's list,
     the limits (per person, per app) and the duplicate rule
  -> the issue is made on GitHub by the App: the text fenced as data, label from-app; the ticket waits for a person
  -> triage (read only): a plan and a level; a person approves (team approver up to level 2, owner at level 3)
  -> develop in the sandbox -> pull request -> CI -> AI review -> merge -> a person releases
  -> your app asks GET /api/v1/report and shows its user where the report stands
```

Plain HTTP is accepted on a trusted network, but the text of a report crosses the network as it is: on plain HTTP it is not hidden. Tell people not to write personal data in it.

## Set it up

Give each app a secret and the repositories its reports may go to. **An app with a secret and no repository entry may report nowhere**, so a secret that leaks cannot be aimed at another repository.

```text
TASKLANE_JWT_SECRETS=webapp:<a random secret of 16 or more characters>
TASKLANE_JWT_REPOS=webapp=acme/webapp
```

| Setting | Format and default |
|---|---|
| `TASKLANE_JWT_SECRETS` | `name:secret,name:secret`. A name is 1 to 32 letters, digits, `-` or `_`; a secret is at least 16 characters. Without it the report endpoint refuses everyone |
| `TASKLANE_JWT_REPOS` | `name=owner/repo+owner/repo,name=owner/repo`: the repositories each app's reports may go to. A name here needs a secret above. Example: `webapp=acme/webapp,shop=acme/shop+acme/shop-api` |
| `TASKLANE_PLATFORM_DAILY_LIMIT` | Reports one app may make in a day, whoever the reporters are. Default 200 |
| `TASKLANE_USER_DAILY_LIMIT` | Reports per reporter per day. Default 10 |

At start the daemon prints a line for each app: "report API: platform webapp may report to acme/webapp (at most 200 reports a day)", or that an app has a secret and no repositories and its reports are refused, or "report API: off (no platform in TASKLANE_JWT_SECRETS)".

## The call

**Token.** An HS256 JWT sent as `Authorization: Bearer <token>`, signed with the app's secret. Claims:

| Claim | Meaning |
|---|---|
| `iss` | The app's name, as in `TASKLANE_JWT_SECRETS` |
| `sub` | The reporter: an opaque id of 1 to 64 letters, digits, `.`, `-`, `_`. **No `@`, no space**, so it can name nobody in an issue. Limits are per reporter |
| `svc` | The repository the report is for (`owner/name`). Your server sets it, and it must be one the app was given in `TASKLANE_JWT_REPOS` (case does not matter) |
| `exp` | At most 15 minutes ahead. The app signs a new token for each request |

```python
import hmac, hashlib, base64, json, time, urllib.request

def b64(b): return base64.urlsafe_b64encode(b).rstrip(b"=").decode()
def sign(claims, secret):
    h = b64(b'{"alg":"HS256","typ":"JWT"}'); p = b64(json.dumps(claims).encode())
    s = b64(hmac.new(secret.encode(), f"{h}.{p}".encode(), hashlib.sha256).digest())
    return f"{h}.{p}.{s}"

token = sign({"iss": "webapp", "sub": "user-1007", "svc": "acme/webapp", "exp": int(time.time()) + 300},
             "the-shared-secret-for-webapp")
req = urllib.request.Request("https://tasklane.example.com/api/v1/report",
    data=json.dumps({"title": "Payslip does not open", "body": "Steps to reproduce...",
                     "context": {"page": "/payroll/slip", "version": "2026.11.3"}}).encode(),
    headers={"Authorization": f"Bearer {token}", "Content-Type": "application/json"})
print(urllib.request.urlopen(req).read())
```

**`POST /api/v1/report`** takes `{"title", "body", "context"}`:

| Field | Limit |
|---|---|
| `title` | 1 to 200 characters, one line (control characters become spaces) |
| `body` | Up to 8000 characters |
| `context` | Optional, short text about the situation (page, version, role, request id), never personal data: at most 20 entries, keys of 1 to 40 letters, digits, `.`, `-`, `_`, values cut at 300 characters, one line |
| Whole request | At most 64 KiB |

| Status | Meaning |
|---|---|
| `201` | `{"ref": "123", "duplicate": false, "status": "received"}`: the ticket was made |
| `200` | `{"ref", "duplicate": true}`: the same title from the same reporter within a day |
| `401` | Token problem: unknown app, bad signature, expired, lives too long, `sub` not plain |
| `403` | The app may not report to that repository |
| `404` | Unknown repository |
| `409` | The repository is only watched |
| `422` | Title, body or context not acceptable |
| `429` | The reporter's or the app's daily limit |
| `502` | The ticket source could not make the issue |

## Reading where a report stands

The app reads where its user's reports stand with the same kind of token: `GET /api/v1/report` (`?limit=` 1 to 50, default 20) answers `{"reports": [{"ref", "repo", "title", "status", "updated_at"}]}`: the newest reports of the person in the token, on the repositories of the app. Nobody else's reports are in it, and nothing of the plan, the code or an error.

| `status` | Where the report stands |
|---|---|
| `received` | Seen; being read, or waiting its turn |
| `needs_info` | The team has a question (answered on GitHub for now) |
| `waiting_approval` | The plan waits for a person to approve it |
| `in_progress` | Being worked on: written, checked, reviewed |
| `fixed` | Merged (or marked done); no release holds the change yet |
| `released` | A release holds the change |
| `duplicate` | The same as another report |
| `declined` | The team decided not to do it |
| `expired` | Closed because nobody answered |
| `with_team` | Stopped; a person is looking |

The words come from a `match` over every ticket state, so a state added later cannot go out without a decision about what the reporter is told.

## How the text is treated

- **Fenced as data.** The issue holds a sentence saying the text was written by a person using the app, not by the team, then the body inside a fenced block (`~~~` is broken up and control characters are dropped, so it cannot close the fence or hide) and the context in a second block. The title is one line. The issue gets the label `from-app`.
- **No mentions.** `sub` cannot hold `@`, and GitHub makes no mentions inside a fenced block.
- **Always waits.** The ticket **always waits for a person to approve the plan**, whatever the repository's mode or the level: a team approver up to level 2, an owner at level 3. The ticket page says "a report from an app's user: a person decides". Whether a diff is asked about again depends on the repository (see [Autonomy and Approvals](Autonomy-and-Approvals)).
- **Written to the audit log** as `report.received` with the repository, the reference and the reporter, without the text.
- The risk rules read the words of a report in other languages as well as English; the diff is scored by path as before.

## Risks, plainly

| Risk | Control | Residual |
|---|---|---|
| An app's secret leaks | It reaches only the repositories that app was given; a token lives 15 minutes; the app has a daily limit; every ticket waits for a person | Anyone holding the secret can write tickets to those repositories, up to the limits, until it is changed |
| A user writes instructions for the agent | Fenced as data; the ticket waits; the agent has no secret; the diff is scored again | A person who approves a plan without reading it |
| A flood of reports | Per person (10 a day), per app (200 a day), and a person must approve before the agent works | The triage of each report costs tokens; the app limit bounds it |
| The report holds personal data | The form should say not to; `context` takes short text only | A user who writes it anyway: keep the repository private |

## Not built yet

`docs/design/14-app-reports.md` lists the next steps as not built: a form page and a "my reports" page that tasklane serves itself (an app would only make a link that holds a token), screenshots kept on the host behind that link, a `dry_run` that checks a token and a repository without making a ticket, and the app side (a menu entry that makes the link). Today the app calls the API itself, as above.

## See also

- [MCP for Developers](MCP-for-Developers) for a person's own AI tool
- [Security Pipeline](Security-Pipeline) for signed alerts
- [Configuration Reference](Configuration-Reference) for the settings

Source of truth in the repository: [docs/design/14-app-reports.md](https://github.com/kunci115/tasklane/blob/main/docs/design/14-app-reports.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [crates/tasklane-server/src/reports.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/reports.rs).
