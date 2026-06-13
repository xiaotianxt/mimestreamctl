# mimestreamctl

Local command-line automation for [Mimestream](https://mimestream.com/) on macOS.

`mimestreamctl` lets scripts and AI agents work with the Mimestream app you already use: read the selected message, inspect links, list visible mailbox rows, draft replies, move mail, and run bulk cleanup workflows from Mimestream's local mail cache.

It is not a mail service, proxy, or hosted API. It runs on your Mac, talks to your local Mimestream app, and requires explicit confirmation for destructive or sending actions.

## Who It Is For

Use `mimestreamctl` if you want to:

- let an AI coding agent read the email currently open in Mimestream and draft a reply
- script common mailbox actions without clicking around the UI
- extract stable Mimestream or Gmail links for the selected message
- audit newsletters or marketing mail before unsubscribing or moving them to Trash
- build local automations that preserve Mimestream as the source of truth for mail state

It is especially useful when a task needs the context of your local desktop mail client, but you still want shell-friendly, inspectable commands.

## How It Works

`mimestreamctl` has two operating modes.

The foreground-window commands operate on the visible Mimestream app:

- `read`, `links`, and `selection` inspect the selected message
- `list` reads rows from the current message table
- `reply`, `reply-all`, `compose`, `move`, `archive`, `trash`, `send`, and related commands drive Mimestream menus or compose windows

The `mail ...` commands read Mimestream's local SQLite cache:

- `mail search` finds messages without depending on the current window
- `mail get` reads one cached message and extracts body links
- `mail unsubscribe` plans and executes unsubscribe requests
- `mail trash` moves matching Gmail messages to Trash using Gmail's API

This split is intentional. Use foreground commands for the message you are looking at. Use `mail ...` commands for bulk search, audits, unsubscribe, and cleanup.

## Requirements

- macOS with a logged-in desktop session
- Mimestream installed and configured
- Python 3
- Xcode Command Line Tools or another working `swiftc` for the Accessibility reader helper
- Terminal permissions:
  - Accessibility access
  - Automation access for `System Events`
  - Automation access for `Mimestream`

Bulk Gmail Trash actions also require `gws` Gmail auth with `gmail.modify` scope.

Menu-driven commands assume Mimestream is using English menu names.

## Install

Clone the repository and run the script directly:

```bash
git clone https://github.com/xiaotianxt/mimestreamctl.git
cd mimestreamctl
./mimestreamctl --help
```

There are no third-party Python package dependencies.

The first `read` or `list` command may compile the Swift Accessibility helper into `/tmp/mimestreamctl-ax-text`.

## Quick Start

Read the selected message:

```bash
./mimestreamctl read
./mimestreamctl read --full --json
./mimestreamctl links --resolve-redirects --json
```

List the visible mailbox:

```bash
./mimestreamctl list
./mimestreamctl list 100 --json
./mimestreamctl list all --format plain
```

Search Mimestream's local cache:

```bash
./mimestreamctl mail accounts
./mimestreamctl mail search --account gmail --from openai --since 7d --limit 20
./mimestreamctl mail get --id 19244 --links
```

Draft a reply without sending:

```bash
./mimestreamctl reply --body-file /tmp/reply.txt
```

Send only when you explicitly confirm:

```bash
./mimestreamctl reply --body-file /tmp/reply.txt --send --confirm
```

Move or mark the current selection:

```bash
./mimestreamctl move "Receipts"
./mimestreamctl archive
./mimestreamctl mark-read
```

Create a new draft:

```bash
./mimestreamctl compose \
  --to someone@example.com \
  --from someone@work.com \
  --subject "Quick follow-up" \
  --body-file /tmp/message.txt
```

`--from` accepts the full visible sender label or a unique substring such as an email address.

## Bulk Mail Cleanup

Bulk cleanup should always start with a dry run. The safest pattern is:

1. Use a narrow sender or subject filter.
2. Inspect the aggregate summary.
3. Save the exact message IDs.
4. Reuse those IDs for the destructive follow-up action.

Example: unsubscribe from OpenAI marketing mail and then move the same messages to Trash.

```bash
./mimestreamctl mail unsubscribe \
  --from email.openai.com \
  --unsubscribe-only \
  --limit 500 \
  --dry-run \
  --summary-only \
  --write-ids /tmp/openai-mail.ids
```

If the summary looks correct, execute the unsubscribe plan:

```bash
./mimestreamctl mail unsubscribe \
  --ids-file /tmp/openai-mail.ids \
  --confirm \
  --summary-only
```

Then dry-run Trash for the exact same set:

```bash
./mimestreamctl mail trash \
  --ids-file /tmp/openai-mail.ids \
  --dry-run \
  --summary-only
```

Move those messages to Gmail Trash:

```bash
./mimestreamctl mail trash \
  --ids-file /tmp/openai-mail.ids \
  --confirm \
  --summary-only
```

`mail unsubscribe` prefers `List-Unsubscribe` headers. If a message has no usable header, it can fall back to clear unsubscribe links in the body and follow simple confirmation forms or links. It does not guess through JavaScript-only pages, CAPTCHAs, sign-in flows, or ambiguous confirmation pages.

`mail trash` performs the server-side Gmail Trash action using each message's Gmail server ID from Mimestream's cache. Mimestream may take a short time to sync the result back down.

## Command Reference

Current message and window:

- `selection`
- `read [--full] [--no-body] [--format markdown|plain|json]`
- `links [--resolve-redirects]`
- `list [latest [count]|count|all]`
- `activate`
- `menus`
- `click <menu> <item>`

Cached mail:

- `mail accounts`
- `mail search`
- `mail get --id <id>`
- `mail unsubscribe --dry-run|--confirm`
- `mail trash --dry-run|--confirm`

Drafting and replies:

- `compose`
- `reply [--body|--body-file] [--send --confirm]`
- `reply-all [--body|--body-file] [--send --confirm]`
- `forward`
- `insert-text`
- `send --confirm`
- `send-and-archive --confirm`

Mailbox actions:

- `go <inbox|starred|sent|all-mail|spam|trash>`
- `move <destination>`
- `archive`
- `mark-read`
- `mark-all-read`
- `star`
- `important`
- `move-to-inbox`
- `not-spam`
- `new-message`
- `trash --confirm`
- `spam --confirm`

Run any command with `--help` for exact flags.

## Output

Most read-oriented commands can emit human-readable text or structured JSON:

```bash
./mimestreamctl read --format plain
./mimestreamctl read --json
./mimestreamctl mail search --from example.com --summary-only
```

Useful fields include:

- selected message body and optional row metadata
- `body_links` extracted from the visible message body
- private `links.mimestream.com` URLs
- `mimestream:///open/...` deep links
- Gmail URLs derived from selected messages
- aggregate counts by account, sender, subject, and status for bulk mail commands

Tokenized unsubscribe URLs are redacted by default. Use `--show-urls` only when you intentionally need full URLs in the output.

## Codex Skill

The repository includes a Codex skill at [`skills/mimestreamctl`](./skills/mimestreamctl). Install it by symlinking the bundled skill:

```bash
mkdir -p ~/.codex/skills
ln -s "$(pwd)/skills/mimestreamctl" ~/.codex/skills/mimestreamctl
```

The skill gives Codex task-specific guidance: prefer cache-backed bulk operations, dry-run before destructive actions, avoid fragile row clicks, and use exact saved ID sets for follow-up cleanup.

## Safety Model

- Read-only commands do not modify mail.
- Sending, trash, spam, and other destructive actions require `--confirm`.
- `mail unsubscribe` requires `--confirm` unless `--dry-run` is used.
- `mail trash` dry-runs report how many messages matched, how many are already trashed, and how many will actually be targeted.
- Clipboard-based compose/reply insertion restores the previous clipboard by default.
- The tool does not edit Mimestream's SQLite database directly.

## Limitations

- This is local macOS automation, not an official Mimestream API.
- UI commands can break if Mimestream changes its Accessibility tree or menu labels.
- `mail ...` commands reflect what Mimestream has already synced into its local cache.
- Gmail Trash requires Gmail account metadata from Mimestream plus valid `gws` Gmail auth.
- Automation must run inside the logged-in macOS desktop session.

## Troubleshooting

If Mimestream is not found, make sure the app is installed and running.

If a UI command fails, bring Mimestream to the foreground and retry:

```bash
./mimestreamctl activate
```

If macOS blocks a command, grant Accessibility and Automation permissions to the terminal app you are using.

If `read` or `list` fails on the first run, make sure `swiftc` is available:

```bash
swiftc --version
```

If bulk Trash reports success but messages still appear locally, wait for Mimestream to sync and run the dry-run check again.
