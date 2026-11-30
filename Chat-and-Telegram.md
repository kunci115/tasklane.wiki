# Chat and Telegram

The Telegram bot lets people ask questions about a repository, open tickets, and approve or reject plans with buttons on a card laid out for a phone. It is optional: a chat channel is a plug-in, and Telegram is the one that ships. This page covers creating the bot, registering groups, the commands, how approvals by button work (in a group and in a person's own chat), the quiet-notification policy that keeps messages few, and the weekly report an owner gets. Telegram has been tested against a **fake API only**, never the real one.

## Set up the bot

1. In Telegram, talk to `@BotFather`, send `/newbot`, pick a name and a username, and copy the token.
2. Send `/setprivacy`, choose the bot, then **Disable**. With privacy mode on, a bot in a group sees only commands and replies; disabling lets it see all messages. You can keep it on if you only need `/ask` and `/task` (commands, including `/ask@botname`, are still delivered). Remove and re-add the bot to groups after changing it. To receive member changes of other users the bot must be an admin.
3. Give the daemon the plug-in and the token in its environment, then restart it:

   ```text
   TASKLANE_CHAT_CMD=python3 -I /opt/tasklane/plugins/chat-telegram/chat_telegram.py
   TASKLANE_CHAT_ENV=TELEGRAM_BOT_TOKEN
   TELEGRAM_BOT_TOKEN=<the bot token>
   ```

   With Docker Compose these can go in a `.env` file next to the compose file, which is passed to the container. The bot token is a secret: it is never printed or put in errors. Other plug-in settings: `TELEGRAM_API_URL` (default `https://api.telegram.org`, overridden in tests) and `TELEGRAM_SKIP_BACKLOG` (`1` drops messages older than the process start; default off).

The chat bridge runs in one process only (the leader) and polls Telegram with a long poll, so a reply to a button does not wait for the poll to end.

## Register a group

1. Add the bot to a group. It replies once with the group id ("This group is not registered with tasklane. Group id: ...") and **leaves**. It says this at most once an hour per group.
2. In the console, **Chat groups**, **Register a group**: paste the **Group id**, pick the **Repository** and set **Questions per day** (default 50). The form offers only repositories the rest of the console shows (not archived, not hidden); a request made by hand for another is refused.
3. Add the bot to the group again.

Anyone in a registered group can read what `/ask` can read from that repository. Keep groups private and watch who joins.

## Commands

| Where | Command | What it does |
|---|---|---|
| Registered group | `/ask <question>` | Anyone can use it. A read-only agent answers from the repository's code. Capped per group per day (**Questions per day**); the answer is cut at 3500 characters and has known token shapes removed. Tools are **never** given to a question from a group |
| Registered group | `/task <title>` | Opens a normal ticket (title up to 200 characters, details on the following lines). It still goes through triage and approval. The reply says "Created ticket #N in *repo*. It will be triaged now." The same title from the same person within a day returns the first ticket; a person is limited by `TASKLANE_USER_DAILY_LIMIT` (default 10 a day) |
| Registered group | `/help`, `/start` | One line: which repository the group works on |
| Private chat with the bot | `/start`, `/id`, or any other message | A registered owner or team approver is told where they stand and how many requests wait, and the newest five are sent again with their buttons. A person who is not on the People page is told their Telegram id (once an hour) |
| Private chat, owners | `/report` | The results of the last four weeks (see below) |

Other words that start with a slash, and commands addressed to another bot (`/ask@other_bot`), are plain messages. A group that is not registered gets only the hint with its id.

## Approvals by button

When a ticket needs approval, the bot posts a card with **Approve** and **Reject** buttons to the registered group(s) of that repository and to the private chat of every owner and team approver on the **People** page who has started the bot (an owner receives all of them; a team approver those up to level 2, which is what they may approve). The card says:

- `🔔 Needs your approval`, then the repository and issue (`acme/storefront #3`) and the title;
- three facts, one line each: the level and who may decide it (`Level 2 · team approver or owner`, `Level 3 · owner only`), why a person is needed (the risk, or "this repository asks before it changes anything"), and where the ticket came from (an AI tool and whose, a security alert, an app's report, the console, a chat, or nothing for a GitHub issue);
- the plan laid out as a lead of up to two sentences and labelled lists (Scope, Steps, Assumption, and so on), with the detail folded up until it is tapped; a very long plan is cut at a sentence and the card says how many items are left on the ticket;
- when `TASKLANE_PUBLIC_URL` is set, a link to the ticket ("Open the ticket").

It is sent as Telegram's rich text (bold labels, file names in monospace); when Telegram refuses that, the plug-in sends the same words as plain text and says so in the journal. A card never shows a hash or the internal ticket id.

**Who counts.** A press counts only if the person is in the **People** table with channel `telegram`, `ref` equal to their numeric Telegram user id, and a role high enough for the level. The id is a **number** (a person finds theirs by writing `/start` to the bot in a private chat), never a `@username`: the People page refuses anything else and marks an older row that is not a number. A person who is not registered cannot approve, whatever buttons they see in a group. **Typed replies never approve.**

**What a press does.** The button carries the ticket and the first 16 characters of the plan hash. A press edits that message ("✅ Approved by *name*", the buttons gone) instead of sending a new one; a request that can no longer be answered (answered already, or the plan changed) loses its buttons the same way, with "Already answered". A press that is simply not allowed (the person is not registered, or their role is too low for the level) leaves the card and its buttons alone, for whoever may press them, and gets a short reply starting "Not done:" with the reason. A stale button is refused. The approval is the same one as in the console: bound to the hash of the exact plan or diff.

**Delivery.** A request that cannot be delivered (the person never started the bot) is tried again at most every five minutes, not at every round. Writing `/start` to the bot shows the newest five requests again. In a group, plain chatter is ignored.

## Quiet notifications

The principle, from the design note on quiet notifications: **tell a person only when a person is needed, or when the work ends. Everything else is a line in one message that is edited in place**, because an edit notifies nobody.

| Where | A new message | An edit (no notification) |
|---|---|---|
| The issue on the source | The first words on the ticket; a person is needed (approval, a duplicate, a question, a reviewer who wants a person, a stop); the work ends (merged, closed) | Every step: planned, approved, developer started, pull request opened, CI passed or failed, review, merge retried |
| An owner's own Telegram chat, for a ticket made in the console | The agent's questions, once for each round, with the link (a ticket made in the console has no group and no GitHub author to tell) | |
| An approver's own Telegram chat | The request with its buttons; how it ended, once (merged, or stopped and needing a person) | The request itself when it is answered |
| The group a ticket was opened from with `/task` | How it ended, once: more information needed, a possible duplicate, merged into the development branch, stopped and needs a person ("the reason is in the console"), closed as a duplicate, rejected, or closed because nobody answered | |

So a person who approves from their own chat gets two messages per request, however long the work takes. Tickets made some other way are not announced in a group. The reason a ticket stopped is not written in chat or on the public issue, because it can carry model or workflow text; the console has it.

## The weekly numbers

On Monday at 01:00 UTC every **owner** with a numeric Telegram id is sent the week that has ended and the one before it, once. A week with nothing in it is not sent, and a send that reached nobody is tried again after ten minutes. Writing `/report` to the bot in a private chat gives an owner the last four weeks at any time. The numbers are the same as the **Results** table on the Health page: merged, merged on the first try, median time to merge, median tokens a merged ticket cost, tickets that needed a person, red CI, approved and rejected. Team approvers do not get it. See [Operations](Operations).

## If something is silent

- **No card arrives:** the person must be on **People** with an owner or team approver role and a **numeric** Telegram id, and must have written to the bot once (a bot cannot start a conversation). A `@username` row never receives anything.
- **The bot ignores commands in a group:** privacy mode, or the group is not registered, or the bot was not added again after registering.
- **The bot says the group is not registered and leaves:** register the id shown in **Chat groups** and add the bot again.
- More in [Troubleshooting](Troubleshooting).

## See also

- [Autonomy and Approvals](Autonomy-and-Approvals) for who may approve what
- [Operations](Operations) for the watchdog, which also writes to Telegram
- [Writing a Plugin](Writing-a-Plugin) for how a chat plug-in speaks the protocol

Source of truth in the repository: [plugins/chat-telegram/README.md](https://github.com/kunci115/tasklane/blob/main/plugins/chat-telegram/README.md), [docs/operations.md](https://github.com/kunci115/tasklane/blob/main/docs/operations.md), [docs/design/10-quiet-notifications.md](https://github.com/kunci115/tasklane/blob/main/docs/design/10-quiet-notifications.md), [docs/design/11-weekly-outcomes.md](https://github.com/kunci115/tasklane/blob/main/docs/design/11-weekly-outcomes.md), [crates/tasklane-server/src/chat.rs](https://github.com/kunci115/tasklane/blob/main/crates/tasklane-server/src/chat.rs).
