# Design

## Context

### System impact

The change introduces the server of Telegram Rich MD as a new codebase. Nothing of the product exists before it: no source, no package, no tests. The server is one process that an operator runs as a personal copy. It connects to Telegram as the bot of the operator's token, receives the updates of that bot by long polling, and hosts the extensions that a developer adds. No extension is delivered in this change; the three following changes add the first ones.

```mermaid
C4Context
    title Telegram Rich MD server in its context
    Person(user, "Telegram user", "Chats in Telegram and produces the updates the server receives.")
    Person(operator, "Operator", "Runs a personal copy of the server with own settings.")
    Person(developer, "Developer", "Adds an extension to the server.")
    System_Ext(telegram, "Telegram", "Bot API and BotFather.")
    System(server, "Telegram Rich MD server", "Runs as a bot, receives its updates and hosts extensions.")
    Rel(user, telegram, "Sends messages and mentions the bot")
    Rel(telegram, server, "Delivers the updates of the bot", "Bot API, long polling")
    Rel(server, telegram, "Calls Bot API methods as the bot", "HTTPS")
    Rel(operator, server, "Provides settings, starts and stops")
    Rel(developer, server, "Adds extensions as source modules")
```

The Telegram user receives no message feature in this change. The updates the user causes reach the server and are delivered to the enabled extensions; with no extension enabled, the server reports the kind of each update and does nothing else with it.

### Platform facts

Every obligation that depends on Telegram rests on these facts of the official Telegram Bot API documentation, verified on 2026-12-16.

| Fact | Source |
| --- | --- |
| A bot is identified by a token that BotFather issues with `/newbot`; `/token` issues a new one. "Keep your token secure, it can be used by anyone to control your bot." | https://core.telegram.org/bots/features#botfather |
| `getMe` tests the token and returns `BotFullInfo`: `id`, `first_name`, optional `username`, `supports_inline_queries`. | https://core.telegram.org/bots/api/methods/getme, https://core.telegram.org/bots/api/types/botfullinfo |
| Updates arrive in one of two mutually exclusive ways: `getUpdates` long polling or an outgoing webhook. `getUpdates` does not work while a webhook is set; `deleteWebhook` removes it. | https://core.telegram.org/bots/api#getting-updates, https://core.telegram.org/bots/api/methods/getupdates, https://core.telegram.org/bots/api/methods/deletewebhook |
| An update is confirmed once `getUpdates` is called with an `offset` above its `update_id`; the earliest 100 unconfirmed updates are returned; updates are kept 24 hours at most. | https://core.telegram.org/bots/api/methods/getupdates, https://core.telegram.org/bots/faq#getting-updates |
| Long polling `timeout` is positive in seconds; `limit` is 1-100. `allowed_updates` empty means every type except `chat_member`, `message_reaction` and `message_reaction_count`. | https://core.telegram.org/bots/api/methods/getupdates |
| `Update` carries at most one payload field, among them `message` and `inline_query`. | https://core.telegram.org/bots/api/types/update |
| A failed call answers `ok: false` with `description`, `error_code` and optional `parameters.retry_after` (flood control). | https://core.telegram.org/bots/api#making-requests, https://core.telegram.org/bots/api/types/responseparameters |
| Rich messages exist since Bot API 10.1 (2026-06-11); `InputRichMessageContent` is allowed as the content of an inline query result. The current version is 10.5 (2026-11-22). | https://core.telegram.org/bots/api-changelog, https://core.telegram.org/bots/api/types/inputrichmessagecontent |
| An inline query carries `query` of up to 256 characters; `answerInlineQuery` allows at most 50 results. Inline mode is switched on per bot with `/setinline`. | https://core.telegram.org/bots/api/types/inlinequery, https://core.telegram.org/bots/api/methods/answerinlinequery, https://core.telegram.org/bots/inline |

The last two rows serve the following changes and are recorded here so that they are verified once.

### Existing use case followed

No project component exists to follow. The library use case that the server builds on was followed from caller to result in the source of grammY (`src/bot.ts`, https://github.com/grammyjs/grammY/blob/main/src/bot.ts): `bot.start()` calls `getMe` and `deleteWebhook`, each retried on network errors, 5xx and 429 and rethrown on 401 and 409; it then loops over `getUpdates` with a timeout of 30 seconds, handles every update of a batch sequentially, passes an error of the middleware to the error handler installed with `bot.catch`, retries `getUpdates` after a failure and rethrows 401 and 409; `bot.stop()` aborts the loop and confirms the last update. `Bot.token` is a public property and `sensitiveLogs` is false by default.

## Goals / Non-Goals

**Goals:**

- A personal copy runs with two environment variables and stops cleanly, with the behaviour of the `personal-server` specs.
- Every guarantee of the `extension-hosting` specs holds for an extension that a developer adds with one module and one line in a list.
- Every scenario of both specs is verified by an automated test against a fake Telegram, except the run instructions and the license, which have a documented check.

**Non-Goals:**

- Any handling of a message or an inline query, and any resource adapter. `inline-rich-md` adds them as extensions.
- Receiving updates by webhook, and extension-specific settings.
- Sandboxing of extensions: they run in the process of the server.
- Automatic retries of Bot API calls on flood control: an extension receives the error of Telegram and decides itself.
- A container image and a CI pipeline.

## Ordinary run

The ordinary run follows the requirement "Runs as the operator's bot" through the first update to the requirement "Operator stops the server".

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant Core as Server core
    participant Host as Extension host
    participant Ext as Enabled extension
    participant Telegram
    Operator->>Core: start with settings in the environment
    Core->>Core: validate settings, no contact with Telegram
    Core->>Telegram: getMe
    Telegram-->>Core: BotFullInfo with username
    Core->>Operator: report bot and enabled extensions
    Core->>Host: start the enabled extensions
    Host->>Host: collect the services of the enabled extensions
    Host->>Ext: start(host)
    Ext-->>Host: done
    loop until stopped
        Core->>Telegram: getUpdates, long poll
        Telegram-->>Core: update u
        Core->>Operator: report the kind of u
        Core->>Host: deliver u
        Host->>Ext: onUpdate(u)
        Ext->>Telegram: Bot API method through the facade
        Telegram-->>Ext: answer
        Ext-->>Host: done
    end
    Operator->>Core: stop signal
    Core->>Telegram: stop polling, confirm the last update
    Core->>Host: stop the enabled extensions
    Host->>Ext: stop()
    Ext-->>Host: done
    Core->>Operator: report stopped, exit status success
```

The facade that the extension calls is handed over with `start`; it is described under [Extension host](#extension-host).

### Lifecycle

The lifecycle adds the failures to the ordinary run. Settings are validated before Telegram is contacted; the token is confirmed before any extension starts; an extension that was started is told to stop before the server exits, whatever ends the run.

```mermaid
stateDiagram-v2
    state "Starting" as Starting
    state "Running" as Running
    state "Stopping on request" as Stopping
    state "Stopping after a failure" as Failing
    state "Exited with success status" as Exited
    state "Exited with failure status" as Failed
    [*] --> Starting
    Starting --> Starting : Telegram unreachable, retry
    Starting --> Failed : settings invalid
    Starting --> Failing : token rejected, or an enabled extension fails to start
    Starting --> Running : token confirmed and enabled extensions started
    Running --> Running : Telegram unreachable, retry
    Running --> Stopping : operator stops
    Running --> Failing : token rejected, or another program receives the updates of the bot
    Stopping --> Exited : started extensions told to stop
    Failing --> Failed : started extensions told to stop
    Exited --> [*]
    Failed --> [*]
    note right of Starting
        Settings are validated before Telegram is contacted.
        The token is confirmed before any extension starts.
    end note
```

grammY delivers the retries of the two self-transitions and detects the two failures of the `Failing` transition as the answer codes 401 and 409.

### Delivery of an update

The extension host delivers every update to every enabled extension in the order of the list, and one extension after the other. The failure of one extension does not reach the others.

```mermaid
sequenceDiagram
    autonumber
    participant Telegram
    participant Reception as Update reception
    participant Host as Extension host
    participant A as Extension A
    participant B as Extension B
    participant Facade as Bot API facade
    Reception->>Telegram: getUpdates, long poll
    Telegram-->>Reception: update u
    Reception->>Host: deliver u
    Host->>A: onUpdate(u)
    alt A handles u
        A-->>Host: done
    else A fails on u
        A-->>Host: error
        Host->>Host: report failure naming A
    end
    Host->>B: onUpdate(u)
    B->>Facade: Bot API method
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: answer
    Facade-->>B: answer
    B-->>Host: done
    Host-->>Reception: u delivered
    Reception->>Telegram: getUpdates, offset after u
```

The offset of the last `getUpdates` confirms `u`; an update that the server receives before it stops is confirmed in the same way by `bot.stop()`.

## Components

```mermaid
C4Component
    title Components of the server process
    Person(operator, "Operator", "Provides the settings and the stop signal.")
    System_Ext(telegram, "Telegram Bot API", "Confirms the token, delivers updates and takes method calls.")
    Container_Boundary(process, "Telegram Rich MD server process") {
        Component(core, "Server core", "Entry module", "Validates the settings, starts and stops the reception and the extensions, sets the exit status.")
        Component(output, "Output", "stdout and stderr", "Reports start, updates, failures and stop. Redacts the token from every line.")
        Component(reception, "Update reception", "grammY long polling", "Asks Telegram for updates, confirms them and passes each one to the extension host.")
        Component(facade, "Bot API facade", "Raw Bot API methods", "Calls Bot API methods as the bot. Carries neither the bot object nor the token.")
        Component(host, "Extension host", "Registry and dispatcher", "Starts the enabled extensions, delivers every update to each and hands out their services.")
        Component(extensions, "Extensions", "TypeScript modules", "Added by developers. None is delivered in this change.")
    }
    Rel(operator, core, "Settings in the environment, stop signal")
    Rel(core, telegram, "Confirms the token")
    Rel(core, host, "Start and stop the enabled extensions")
    Rel(core, reception, "Start and stop polling")
    Rel(reception, telegram, "Long polling and offset confirmation")
    Rel(reception, host, "Delivers every update")
    Rel(host, extensions, "start, onUpdate, stop")
    Rel(extensions, facade, "Calls a Bot API method")
    Rel(facade, telegram, "HTTPS")
    Rel(core, output, "Reports")
    Rel(reception, output, "Update kinds and failures")
    Rel(host, output, "Failures of extensions")
```

### Server core

The entry module is the composition root. It takes the settings from the environment, validates them, builds the bot with the token, the extension host with the list of known extensions and the facade, runs the ordinary run above, and sets the exit status: `0` after a stop on request, `1` after every other exit. It stops on `SIGINT` and `SIGTERM`: polling stops first, an update being delivered is finished, then the started extensions are told to stop in reverse order. When a start fails after some extensions were started, those extensions are told to stop before the exit.

Check: integration tests run the entry module against a fake Telegram and assert the exit status and the output for every scenario of the lifecycle.

### Settings

Settings are environment variables, loaded by Bun from a `.env` file of the working directory when it exists. The server accepts an override of the Bot API address for tests only; the default is the official address.

| Variable | Required | Meaning | Default |
| --- | --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | yes | The token of the bot, from BotFather. | none |
| `TELEGRAM_RICH_MD_EXTENSIONS` | no | Names of the enabled extensions, separated by commas. | no extension |

Validation stops at the first fault and names it: a missing or empty token; a name that is blank, that the list of known extensions does not carry, or that two known extensions carry. Validation runs before the server contacts Telegram.

Check: unit tests cover every fault and assert the reported name; an integration test asserts that the fake Telegram receives no call when the settings are invalid.

### Output

One line per event, prefixed with the UTC time, on stdout for reports and on stderr for failures. Every line passes a redaction step that replaces the token with a placeholder. The server does not log what an extension logs.

Check: a unit test writes lines that contain a fake token and asserts the placeholder in each; the integration tests assert that the token appears in no line of the output.

### Update reception

Update reception is grammY's long polling, started with `bot.start()` and its default options: a timeout of 30 seconds, up to 100 updates per call, every update type that Telegram delivers by default, pending updates kept. The bot is created with a client that has an overridable Bot API address and leaves `sensitiveLogs` off. The server installs `bot.catch` with a handler that reports the failure and keeps the server running; the handler of grammY would stop the server instead. Every update that reception receives is reported by kind and passed to the extension host.

Check: integration tests drive a fake Telegram that answers `getMe`, `deleteWebhook` and `getUpdates`, and assert the sequence of calls and the reports.

### Extension host

The extension host owns the list of known extensions, starts the enabled ones and delivers every update to them. The services of the enabled extensions are collected before the first `start`, so that an extension finds the services of the others when it starts.

```ts
import type { RawApi, Update } from "grammy/types";

/** What the server hands to an extension. Carries neither the bot object nor the token. */
interface Host {
  /** Raw Bot API methods, called as the bot. */
  api: RawApi;
  /** Services offered under `name` by the enabled extensions; empty when none. */
  services<T = unknown>(name: string): T[];
}

/** A self-contained unit of behaviour. One module exports one definition. */
interface Extension {
  /** Unique name; the operator enables the extension by it. */
  name: string;
  /** Services offered to the other enabled extensions, by name. */
  offers?: Readonly<Record<string, unknown>>;
  /** Called once after the services of all enabled extensions are available and before the first update. */
  start?(host: Host): Promise<void> | void;
  /** Called for every update, in arrival order, one extension after the other. */
  onUpdate?(update: Update): Promise<void> | void;
  /** Called before the server exits; only after a `start` succeeded. */
  stop?(): Promise<void> | void;
}
```

The list of known extensions is one module with a static array of definitions. The host keeps the invariants: a definition is started exactly when its name is enabled; `onUpdate` is called only between `start` and `stop`; a failure of `onUpdate` is reported and the update still reaches the other extensions; a failure of `stop` is reported and the stop continues.

The facade is a plain object with the raw methods of the grammY client. The raw methods are functions bound to the client; the object carries no property that holds the token. The error of a failed call reaches the extension as grammY shapes it: with the description of Telegram and without the token.

Check: unit tests run fixture extensions through the host and assert the order of the calls, the isolation, the services and the lifecycle; one test searches everything handed to a fixture extension for the token and finds nothing.

### Project scaffold

The codebase is a Bun package: `package.json` with the scripts `start`, `test`, `lint`, `format` and `typecheck`; `tsconfig.json` in strict mode; `biome.json`; `.env.example`; `.gitignore` entries for `.env` and `node_modules`; `LICENSE`; and a `README.md` with the run instructions and a section for developers that shows the extension contract above. The tests use `bun test` and a small in-process fake of the Bot API behind an HTTP server.

Check: every script runs as documented in a fresh clone; the README is followed once from a fresh clone to a running and a stopped copy.

## Decisions

- [decision-1](<../../../backlog/decisions/decision-1 - Split-the-bot-into-four-changes-planned-in-order.md>) Split the bot into four changes planned in order
- [decision-2](<../../../backlog/decisions/decision-2 - Inputs-of-this-round-are-typed-Markdown-text-and-links.md>) Inputs of this round are typed Markdown text and links
- [decision-3](<../../../backlog/decisions/decision-3 - A-resource-adapter-is-an-extension.md>) A resource adapter is an extension
- [decision-4](<../../../backlog/decisions/decision-4 - Specification-conventions-for-every-change.md>) Specification conventions for every change
- [decision-5](<../../../backlog/decisions/decision-5 - Implement-the-server-in-TypeScript-on-Bun.md>) Implement the server in TypeScript on Bun
- [decision-6](<../../../backlog/decisions/decision-6 - Access-the-Bot-API-through-grammY.md>) Access the Bot API through grammY
- [decision-7](<../../../backlog/decisions/decision-7 - Receive-updates-by-long-polling.md>) Receive updates by long polling
- [decision-8](<../../../backlog/decisions/decision-8 - Register-extensions-in-a-static-list-and-enable-them-by-name.md>) Register extensions in a static list and enable them by name
- [decision-9](<../../../backlog/decisions/decision-9 - Take-settings-from-environment-variables.md>) Take settings from environment variables
- [decision-10](<../../../backlog/decisions/decision-10 - License-the-server-under-the-MIT-License.md>) License the server under the MIT License

## Risks / Trade-offs

- [`bot.start()` removes a webhook that another program set for the same bot] -> The run instructions state that the bot belongs to this personal copy alone and that a webhook set for it is removed at start.
- [Two copies run with the same token] -> Telegram answers the second copy with a conflict; the server reports it and exits with a failure status. The run instructions name the cause.
- [A slow extension delays the other extensions and the updates behind it, because delivery is sequential and simple long polling handles about 5 000 updates per hour] -> Acceptable for a personal copy. grammY's runner plugin offers concurrent polling later, behind the same middleware.
- [Extensions run in the process and are not sandboxed: an extension can read the environment and log whatever it likes] -> The server hands no token to an extension and redacts its own output. An operator enables only extensions whose source they trust; the developer section of the README says so.
- [`bun run` may not load `.env` for a package script (open Bun issue #23962)] -> The run instructions are verified in a fresh clone; they also show how to export the variables in a service unit, which does not depend on `.env`.
- [New Bot API methods reach the server only after grammY releases them] -> The dependency is pinned and updated with every Bot API release; a method missing from the library can still be called through the raw client with a type assertion.
- [Running as a service] -> The server exits with a failure status on permanent failures and with a success status on a stop. A service unit restarts it on failure: `Restart=on-failure`; it sets the two variables in `Environment=`; it sends `SIGTERM` to stop it.
- [C4 diagrams have a fixed light style] -> They are hard to read under a dark theme in the merge request. Accepted.
