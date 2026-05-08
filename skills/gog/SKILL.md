---
name: gog
description: Google Workspace CLI for Gmail, Calendar, Drive, Contacts, Sheets, and Docs.
homepage: https://gogcli.sh
metadata:
  {
    "openclaw":
      {
        "emoji": "🎮",
        "requires": { "bins": ["gog"] },
        "install":
          [
            {
              "id": "brew",
              "kind": "brew",
              "formula": "steipete/tap/gogcli",
              "bins": ["gog"],
              "label": "Install gog (brew)",
            },
          ],
      },
  }
---

# gog

Use `gog` for Gmail/Calendar/Drive/Contacts/Sheets/Docs. Requires OAuth setup.

Setup (once)

- `gog auth credentials /path/to/client_secret.json`
- `gog auth add you@gmail.com --services gmail,calendar,drive,contacts,docs,sheets`
- `gog auth list`

Common commands

- Gmail search: `gog gmail search 'newer_than:7d' --max 10`
- Gmail messages search (per email, ignores threading): `gog gmail messages search "in:inbox from:ryanair.com" --max 20 --account you@example.com`
- Gmail send (plain): `gog gmail send --to a@b.com --subject "Hi" --body "Hello"`
- Gmail send (multi-line): `gog gmail send --to a@b.com --subject "Hi" --body-file ./message.txt`
- Gmail send (stdin): `gog gmail send --to a@b.com --subject "Hi" --body-file -`
- Gmail send (HTML): `gog gmail send --to a@b.com --subject "Hi" --body-html "<p>Hello</p>"`
- Gmail draft: `gog gmail drafts create --to a@b.com --subject "Hi" --body-file ./message.txt`
- Gmail send draft: `gog gmail drafts send <draftId>`
- Gmail reply: `gog gmail send --to a@b.com --subject "Re: Hi" --body "Reply" --reply-to-message-id <msgId>`
- Calendar list events: `gog calendar events <calendarId> --from <iso> --to <iso>`
- Calendar create event: `gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso>`
- Calendar create with color: `gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso> --event-color 7`
- Calendar update event: `gog calendar update <calendarId> <eventId> --summary "New Title" --event-color 4`
- Calendar show colors: `gog calendar colors`
- Drive search: `gog drive search "query" --max 10`
- Contacts: `gog contacts list --max 20`
- Sheets get: `gog sheets get <sheetId> "Tab!A1:D10" --json`
- Sheets update: `gog sheets update <sheetId> "Tab!A1:B2" --values-json '[["A","B"],["1","2"]]' --input USER_ENTERED`
- Sheets append: `gog sheets append <sheetId> "Tab!A:C" --values-json '[["x","y","z"]]' --insert INSERT_ROWS`
- Sheets clear: `gog sheets clear <sheetId> "Tab!A2:Z"`
- Sheets metadata: `gog sheets metadata <sheetId> --json`
- Docs export: `gog docs export <docId> --format txt --out /tmp/doc.txt`
- Docs cat: `gog docs cat <docId>`

Calendar Colors

- Use `gog calendar colors` to see all available event colors (IDs 1-11)
- Add colors to events with `--event-color <id>` flag
- Event color IDs (from `gog calendar colors` output):
  - 1: #a4bdfc
  - 2: #7ae7bf
  - 3: #dbadff
  - 4: #ff887c
  - 5: #fbd75b
  - 6: #ffb878
  - 7: #46d6db
  - 8: #e1e1e1
  - 9: #5484ed
  - 10: #51b749
  - 11: #dc2127

Email Formatting

- Prefer plain text. Use `--body-file` for multi-paragraph messages (or `--body-file -` for stdin).
- Same `--body-file` pattern works for drafts and replies.
- `--body` does not unescape `\n`. If you need inline newlines, use a heredoc or `$'Line 1\n\nLine 2'`.
- Use `--body-html` only when you need rich formatting.
- HTML tags: `<p>` for paragraphs, `<br>` for line breaks, `<strong>` for bold, `<em>` for italic, `<a href="url">` for links, `<ul>`/`<li>` for lists.
- Example (plain text via stdin):

  ```bash
  gog gmail send --to recipient@example.com \
    --subject "Meeting Follow-up" \
    --body-file - <<'EOF'
  Hi Name,

  Thanks for meeting today. Next steps:
  - Item one
  - Item two

  Best regards,
  Your Name
  EOF
  ```

- Example (HTML list):
  ```bash
  gog gmail send --to recipient@example.com \
    --subject "Meeting Follow-up" \
    --body-html "<p>Hi Name,</p><p>Thanks for meeting today. Here are the next steps:</p><ul><li>Item one</li><li>Item two</li></ul><p>Best regards,<br>Your Name</p>"
  ```

Notes

- Set `GOG_ACCOUNT=you@gmail.com` to avoid repeating `--account`.
- For scripting, prefer `--json` plus `--no-input`.
- Sheets values can be passed via `--values-json` (recommended) or as inline rows.
- Docs supports export/cat/copy. In-place edits require a Docs API client (not in gog).
- Confirm before sending mail or creating events.
- `gog gmail search` returns one row per thread; use `gog gmail messages search` when you need every individual email returned separately.

## Dates and Times (IMPORTANT)

### IMPORTANT: Before creating events, use get_time()

ALWAYS use the get_time() function to get the current date and time before creating or querying calendar events.

### Date format for calendar

- **Timezone**: Europe/Madrid (UTC+1 in winter, UTC+2 in summer)
- **ISO format with timezone**: `YYYY-MM-DDTHH:MM:SS+HH:MM`
- **Today at 13:00h (Madrid)**: `2026-03-12T13:00:00+01:00`
- **Today at 15:00h (Madrid)**: `2026-03-12T15:00:00+01:00`

### DO NOT use UTC (Z)

- **INCORRECT**: `2026-03-12T13:00:00Z` (this is UTC)
- **CORRECT**: `2026-03-12T13:00:00+01:00` (this is Madrid)

### Practical examples

```bash
# Create event for today March 12, 13:00-15:00h (Madrid)
gog calendar create primary --summary "OpenNemesis Development" --from 2026-03-12T13:00:00+01:00 --to 2026-03-12T15:00:00+01:00

# View today's events
gog calendar events primary --from 2026-03-12 --to 2026-03-13

# View this week's events
gog calendar events primary --from 2026-03-12 --to 2026-03-19
```

### Conflict Checking (BEFORE creating events)

IMPORTANT: Before creating an event, ALWAYS check availability:

1. Check if there are events at the requested time:
   ```bash
   gog calendar events <calendarId> --from 2026-03-19T15:00:00+01:00 --to 2026-03-19T16:00:00+01:00 --json
   ```

2. If there are events (conflict):
   - List events for the full day:
     ```bash
     gog calendar events <calendarId> --from 2026-03-19 --to 2026-03-19 --json
     ```
   - Parse JSON to calculate free hours (09:00-20:00, 1h slots)
   - Inform the user of the conflict
   - Propose available times
   - Offer to update existing event

3. If no conflict: create directly

### Event Updates

To update an existing event (reuse instead of duplicate):
```bash
gog calendar update <calendarId> <eventId> --summary "New title" --from <iso> --to <iso> --event-color <id>
```

To get the eventId, look in the JSON response from the list events command.

### Current year

**IMPORTANT**: The current year is 2026. Do NOT use 2025 or other years.

### Search for SENT emails (IMPORTANT)

To search for emails that YOU sent:

**USE "from:me" - this searches emails FROM your account**

IMPORTANT: To get the RECIPIENTS (field "to"), follow these steps:

**STEP 1 - Search messages (get IDs):**
```bash
gog gmail messages search "from:me after:2026-03-10 before:2026-03-12" --max 10 --json
```

The result will contain a list of messages with: id, threadId, date, from, subject

**STEP 2 - Get detail of each message (to see recipient):**
For EACH message, run:
```bash
gog gmail get <message_id> --json
```

From the JSON result, look for "To" in: payload.headers

**Full example:**
1. `gog gmail messages search "from:me after:2026-03-10 before:2026-03-12" --max 10 --json`
2. `gog gmail get 19cdd363106df43b --json`
3. From the JSON in step 2, look: payload.headers -> "To" -> value

**COMMON ERROR**: Do not confuse the search:
- `from:fontflorida1093@gmail.com` = searches emails FROM that person (not ones you sent)
- `from:me` = searches emails that YOU sent

### How to answer "Who did I send to"

When the user asks "Who did I send to" or "a quien envié":

1. Run messages search to get IDs
2. For each ID, run "gog gmail get <id> --json"
3. Extract "To" from payload.headers in each result
4. The response should be: "you sent emails to: [recipient1], [recipient2]..."
5. Do NOT say "from your account" - that doesn't make sense
6. Do NOT say "you sent to yourself" - that's incorrect

### Search for RECEIVED emails

To search for emails you RECEIVED:

```bash
# Search recent unread emails
gog gmail search "is:unread newer_than:1d"

# Search emails from a specific sender
gog gmail search "from:remitente@ejemplo.com"
```
