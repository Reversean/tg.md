# Proposal

## Why

The base server receives updates and hosts extensions, but no extension answers a Telegram user: a mention of the bot produces nothing, and no chat receives a rich Markdown message. `telegram-bot-server` delivers the base; this change delivers the message feature the product exists for, and settles what every resource adapter must provide before the first adapters are planned.

## What Changes

- A message feature as an extension: a Telegram user mentions the bot in the input field of any chat, with Markdown text or with one link; the bot offers results; the user picks one; the chat receives a rich Markdown message sent by that user, with the bot credited. The bot sends nothing itself.
- Typed Markdown: the text becomes a rich message with real headings, lists, tables, formulas and code, as Telegram renders its rich Markdown. Media references become links; text longer than a rich message is cut with a note.
- Links: when an enabled resource adapter reads the kind of link, the chat receives the document as a rich message. A link that no enabled resource adapter reads yields no result. A link that an adapter cannot read yields one result that names the problem.
- The resource adapter contract: what a developer provides (claims a link; reads it into a titled Markdown document within a bounded time; fails with a reason the user understands) and what the message feature guarantees (exactly one adapter reads a link; a failing adapter stops nothing else). `raw-md-adapter` and `notex-adapter` implement it.
- The operator is told at start when inline mode is off for the bot, and the run instructions cover switching it on.
- Not in this change: any concrete resource adapter, rich messages the bot sends itself (commands, private chats), media upload, feedback on chosen results, and any input other than typed Markdown and links.

## Capabilities

### New Capabilities

- `inline-mentions`: what a Telegram user gets when they mention the bot in the input field of a chat: results to pick, the rich message the chat receives sent by them, the text a mention takes, and what the operator is told when the bot cannot be mentioned.
- `markdown-to-rich-message`: what the Telegram user gets from Markdown text: a rich message rendered by Telegram, links kept, media turned into links, long text cut with a note.
- `rich-md-from-links`: what the Telegram user gets when the mention carries a link: the document as a rich message, no result for an unsupported link, a result naming the problem for an unreadable one.
- `resource-adapters`: what a developer provides as a resource adapter and what the message feature does with it.

### Modified Capabilities

None. No main spec exists before `telegram-bot-server` is archived. The run instructions of this change extend the README the base delivers; no requirement of `personal-server` changes.

## Impact

- New extension in the codebase of the base: the message feature, registered in the list of known extensions and enabled by the operator by name. It consumes the service that resource adapters offer and offers none.
- New public contract for developers: the resource adapter contract, as TypeScript types that an adapter imports.
- Tests: the fake Telegram of the base learns to answer the inline query method; fixture adapters stand in for the real ones.
- Operator: the bot needs inline mode, switched on with BotFather; the README gains the step and the name of the extension.
- `raw-md-adapter` and `notex-adapter` implement `resource-adapters`.
- No new dependency: the message feature uses the Bot API library the base already depends on.
