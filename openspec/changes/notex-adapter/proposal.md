# Proposal

## Why

The message feature of `inline-rich-md` reads a link through resource adapters, and none reads NoteX: a Telegram user who mentions the bot with the address of a public NoteX note gets no result. A note is a list of blocks stored as JSON, not a Markdown file, so it needs an adapter of its own that turns every block into Markdown.

## What Changes

- A resource adapter as an extension: a Telegram user mentions the bot with the address of a public NoteX note and the chat receives the note as a rich Markdown message sent by that user. Headings, paragraphs, lists, code, quotations, tables, warnings and rules become Markdown; images, attached files, link blocks and embedded content become links; the inline formatting of the note stays.
- A block the adapter cannot turn into Markdown becomes one short line that names the block and links to the note; the rest of the note is shown.
- The note is read without an account in NoteX. The operator enables the adapter by name and provides no setting.
- A note that is not found, not public, empty or unreadable, or a NoteX that cannot be reached, yields one result that names the problem, and the output of the server names the cause for the operator.
- Not in this change: invitation links, which need a login and add the reader to the note; notes under a custom host name; child notes; media upload; and any change to the resource adapter contract or to the message feature.

## Capabilities

### New Capabilities

- `notex-notes`: what a Telegram user gets when the mention carries the address of a public NoteX note: the note as a rich message, its blocks as Markdown, a block it cannot show named, and the problem named when the note cannot be read; what the operator gets when a read fails.

### Modified Capabilities

None. The change implements `resource-adapters` as `inline-rich-md` plans it and changes none of its requirements.

## Impact

- New extension in the codebase of the base, under the name `notex`, registered in the list of known extensions and enabled by the operator by name. It offers the resource adapter service and calls no Bot API method.
- Tests: a fake of the NoteX service behind an HTTP server stands in for the real one; the fake Telegram of the base carries the mention to the adapter.
- Operator: the README names the extension among those to enable. No setting.
- No new dependency: the adapter uses the fetch, JSON and HTML rewriting of the runtime (choice recorded in design.md).
- Builds on `telegram-bot-server` for the extension host and on `inline-rich-md` for the resource adapter contract and the message feature.
