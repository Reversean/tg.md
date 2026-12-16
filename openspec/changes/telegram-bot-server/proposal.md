# Proposal

## Why

Telegram Rich MD has no runnable base yet: an operator has nothing to run as a personal copy, and a developer who adds an extension has no contract to build on. The message feature and the resource adapters (`inline-rich-md`, `raw-md-adapter`, `notex-adapter`) all extend a server that does not exist.

## What Changes

- A runnable server: an operator starts a personal copy with own settings, the server connects to Telegram as the operator's bot, receives the updates of that bot and keeps running until the operator stops it.
- Settings of a personal copy: the bot token and the enabled extensions. The token never appears in the output of the server.
- Run instructions and a license that allows anyone to run, change and share the server.
- An extension point: a developer adds an extension as a self-contained unit with a unique name, an operator enables it by name. The server guarantees to every enabled extension: every update as Telegram sent it, calls to the Bot API as the bot without the token, notification when it starts and when the server stops, isolation from failures of other extensions, and the services offered by other enabled extensions.
- Not in this change: any behaviour for messages or inline queries of Telegram users, and any resource adapter. `inline-rich-md` builds the message feature as an extension on this base and settles what every resource adapter must provide; `raw-md-adapter` and `notex-adapter` add the first resource adapters.

## Capabilities

### New Capabilities

- `personal-server`: what an operator gets: a personal copy of the server that runs as their own bot with own settings, keeps running, reports what it does, and may be changed and shared.
- `extension-hosting`: what the server guarantees to an extension: enabling by the operator, every update, calls to the Bot API as the bot without the token, lifecycle notifications, isolation from other extensions, and services offered by other enabled extensions.

### Modified Capabilities

None. No capability exists before this change.

## Impact

- New codebase: the server with its settings, output, update reception and extension host, tests against a fake Telegram, run instructions and license.
- New external dependency: a Telegram Bot API library (choice recorded in design.md).
- `inline-rich-md`, `raw-md-adapter` and `notex-adapter` build on `extension-hosting`: the message feature is an extension, and a resource adapter is an extension that offers a service to it.
