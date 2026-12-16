# Design

## Context

### System impact

The change adds the first extension to the server of `telegram-bot-server`: the message feature. It answers the inline queries of Telegram users with rich message results and reads links through resource adapters, which are extensions too. No adapter is delivered in this change; `raw-md-adapter` and `notex-adapter` add the first ones. The server core, the update reception and the extension host of the base stay as they are.

```mermaid
C4Context
    title Telegram Rich MD server with the message feature
    Person(user, "Telegram user", "Mentions the bot with Markdown text or a link in any chat and picks a result.")
    Person(operator, "Operator", "Runs a personal copy, enables the extensions and switches inline mode on.")
    Person(developer, "Developer", "Adds resource adapters.")
    System_Ext(telegram, "Telegram", "Bot API and BotFather. Delivers the queries and sends the message the user picks.")
    System_Ext(resource, "Linked resource", "The document behind a link, on the web.")
    System(server, "Telegram Rich MD server", "Runs as a bot, receives its updates, hosts the message feature and the resource adapters.")
    Rel(user, telegram, "Mentions the bot, picks a result")
    Rel(telegram, server, "Delivers the inline queries of the bot", "Bot API, long polling")
    Rel(server, telegram, "Answers with rich message results", "HTTPS")
    Rel(server, resource, "Reads a link through a resource adapter", "HTTPS")
    Rel(operator, server, "Provides settings, starts and stops")
    Rel(developer, server, "Adds resource adapters as source modules")
```

Before this change the server reports the kind of every update and does nothing with it. After it, a mention of the bot yields results in every chat, and the chat receives a rich Markdown message sent by the user who picks one. The bot sends no message itself.

### Platform facts

Every obligation that depends on Telegram rests on these facts of the official Telegram Bot API documentation, verified on 2026-12-17. The Context of `telegram-bot-server` records the facts of the base; the rows here are the ones the message feature adds.

| Fact | Source |
| --- | --- |
| A user calls a bot by typing its `@username` in the message field of any chat; the query reaches the bot as an update of the kind `inline_query`; "as soon as the user selects one [result], it is sent to the relevant chat". Inline mode is switched on with `/setinline` in BotFather, or with `setMySettings` since 10.5; without it the bot receives no inline update. | https://core.telegram.org/bots/features#inline-requests, https://core.telegram.org/bots/inline, https://core.telegram.org/bots/api/methods/setmysettings |
| `InlineQuery` carries `id`, `from`, `query` of up to 256 characters, `offset` and an optional `chat_type`. "When the user sends an empty query, your bot could return some default or trending results." | https://core.telegram.org/bots/api/types/inlinequery |
| `answerInlineQuery` takes at most 50 results, `cache_time` (default 300 seconds), `is_personal`, `next_offset` of at most 64 bytes and an optional `button`; it returns `True` on success. | https://core.telegram.org/bots/api/methods/answerinlinequery |
| `InlineQueryResultsButton` must carry exactly one of `web_app` and `start_parameter`: a button cannot only show a text. | https://core.telegram.org/bots/api/types/inlinequeryresultsbutton |
| `InlineQueryResultArticle` takes `id` of 1-64 bytes, a required `title`, a required `input_message_content` and an optional `description`. "All URLs passed in inline query results will be available to end users and therefore must be assumed to be public." | https://core.telegram.org/bots/api/types/inlinequeryresultarticle, https://core.telegram.org/bots/api/types/inlinequeryresult |
| `InputMessageContent` admits `InputRichMessageContent` since Bot API 10.1 (2026-06-11), in results of inline, guest and Web App queries. Its `rich_message` is an `InputRichMessage`: "Only previously uploaded files may be used in the message." | https://core.telegram.org/bots/api-changelog, https://core.telegram.org/bots/api/types/inputmessagecontent, https://core.telegram.org/bots/api/types/inputrichmessagecontent |
| `InputRichMessage` takes exactly one of `html`, `markdown` and `blocks`, plus `media` for files referenced by `tg://photo?id=` and the like, `is_rtl` and `skip_entity_detection`. | https://core.telegram.org/bots/api/types/inputrichmessage |
| Limits of a rich message: 32768 UTF-8 characters including custom emoji alternative text and formula source; 500 blocks including nested blocks, list items, ordered list items, table rows, quotation blocks and details blocks; 16 levels of nesting; 50 media attachments; 20 table columns. | https://core.telegram.org/bots/api/rich-messages |
| Rich Markdown "is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML"; supported HTML tags are parsed inside it. Media can be a separate block only and supports only HTTP and HTTPS URLs. Plain URLs, e-mail addresses, username mentions, hashtags, cashtags, bot commands, phone numbers and bank card numbers are detected automatically. "Telegram clients will display an alert to the user before opening an inline link." | https://core.telegram.org/bots/api/rich-messages |
| Messages sent with the help of a bot show its username next to the sender's name; `Message.via_bot` is the bot through which the message was sent. `ChosenInlineResult` updates arrive only with inline feedback switched on. | https://core.telegram.org/bots/inline#spreading-virally, https://core.telegram.org/bots/api/types/message, https://core.telegram.org/bots/api/types/choseninlineresult |
| A bot with privacy mode receives in a group only commands meant for it, general commands when it was the last bot to write, messages sent via it and replies to its messages: a message that merely mentions the bot is not delivered. `getMe` returns `BotFullInfo` with `supports_inline_queries` and `inline_query_placeholder`. | https://core.telegram.org/bots/faq#what-messages-will-my-bot-get, https://core.telegram.org/bots/api/types/botfullinfo |
| grammY 1.48.0 exposes the filter query `inline_query`, `ctx.inlineQuery` and `ctx.answerInlineQuery(results, other, signal)`, which calls `api.answerInlineQuery(ctx.inlineQuery.id, results, other, signal)`. `@grammyjs/types` 5.2.0 carries `InlineQueryResultArticle` and `InputRichMessageContent` with `rich_message: InputRichMessage<never>`. | https://github.com/grammyjs/grammY/blob/main/src/context.ts, https://github.com/grammyjs/types/blob/main/inline.ts |

### Existing use case followed

The message feature builds on two components of the base and on the inline query path of grammY; each was followed from caller to result.

- Extension host: `services(name)` returns the objects the enabled extensions offer under `name`, collected before the first `start` and ordered as the list of known extensions. An extension that offers nothing under a name is absent from the answer. The feature asks for the name `resource-adapter` and receives the adapters of the enabled extensions, or an empty list when no adapter is enabled.
- Bot API facade: the raw methods of the grammY client, bound functions without the bot object. The feature calls `api.answerInlineQuery(id, results, other)` and `api.getMe()` through it. A failed call reaches the feature with the description of Telegram and without the token.
- grammY inline query path (`src/context.ts`): `bot.inlineQuery` registers the filter query `inline_query`; `ctx.answerInlineQuery` reads `ctx.inlineQuery.id` and calls the raw method. The feature reaches neither `bot` nor `ctx`, because the facade carries no bot object; it reads `update.inline_query` from the update the host delivers and calls the raw method itself. The filter query of grammY is not used.

## Goals / Non-Goals

**Goals:**

- A mention with Markdown text yields one result whose rich message is the Markdown, with every scenario of `inline-mentions` and `markdown-to-rich-message` verified by an automated test against a fake Telegram.
- A mention with a link yields the document of a fixture adapter, no result, or the result naming the problem, with every scenario of `rich-md-from-links` verified the same way.
- A developer adds a fixture adapter through the contract of `resource-adapters`, and its scenarios hold.
- No new dependency: the feature uses the Bot API library of the base and the runtime.

**Non-Goals:**

- Any concrete resource adapter; `raw-md-adapter` and `notex-adapter` deliver the first ones.
- Media in a rich message, a document split into several results, caching of documents, feedback on chosen results.
- Rich messages the bot sends itself, in answer to a command or in a private chat.
- A Markdown parser, localization of titles and notes, a setting of the feature.

## Ordinary run

The ordinary run follows the requirement "Takes Markdown text or one link" of `inline-mentions` from the mention to the requirement "Sent by the user who picks", for typed Markdown.

```mermaid
sequenceDiagram
    autonumber
    actor User as Telegram user
    participant Telegram
    participant Reception as Update reception
    participant Host as Extension host
    participant Feature as Message feature
    participant Facade as Bot API facade
    User->>Telegram: types @bot and Markdown text in a chat
    Telegram-->>Reception: inline query q carrying the text
    Reception->>Host: deliver the update with q
    Host->>Feature: onUpdate(update)
    Feature->>Feature: classify the text: Markdown
    Feature->>Feature: rich message from the Markdown, title
    Feature->>Facade: answerInlineQuery(q.id, one result with rich_message.markdown)
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: True
    Facade-->>Feature: True
    User->>Telegram: picks the result
    Telegram-->>User: the chat receives the rich message sent by the user
```

The last two steps involve no call of the bot: Telegram sends the message as the user from the content of the result, and credits the bot next to the sender.

The same run for a link goes through the resource adapter that claims the link.

```mermaid
sequenceDiagram
    autonumber
    actor User as Telegram user
    participant Telegram
    participant Feature as Message feature
    participant Host as Extension host
    participant Adapter as Enabled resource adapter
    participant Resource as Linked resource
    participant Facade as Bot API facade
    User->>Telegram: types @bot and one link
    Telegram-->>Feature: inline query q carrying the link, through reception and host
    Feature->>Feature: classify the text: one link
    Feature->>Host: services(resource-adapter)
    Host-->>Feature: the enabled adapters in list order
    Feature->>Feature: the first adapter that claims the link
    Feature->>Adapter: read(link, signal)
    Adapter->>Resource: reads the document
    Resource-->>Adapter: the document
    Adapter-->>Feature: title and markdown
    Feature->>Feature: rich message from the markdown, cut at a limit, title
    Feature->>Facade: answerInlineQuery(q.id, one result)
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: True
    Facade-->>Feature: True
    User->>Telegram: picks the result
    Telegram-->>User: the chat receives the document sent by the user
```

The other outcomes of a link, no adapter claims it, the read fails, or the read takes too long, are the transitions of the lifecycle below.

### Lifecycle of a mention

Every mention is answered. The failures add the branches: an empty text and an unsupported link answer no result; a read that fails or takes too long answers the result naming the problem; a refusal by Telegram is answered once more with the result naming the refusal.

```mermaid
stateDiagram-v2
    state "Received" as Received
    state "Markdown" as Markdown
    state "Link" as Link
    state "Resolving" as Resolving
    state "Answering" as Answering
    state "Answered" as Answered
    state "Refused by Telegram" as Refused
    [*] --> Received
    Received --> Markdown : text is not a lone link
    Received --> Link : text is one link
    Received --> Answering : text is empty, no result
    Markdown --> Answering : rich message built
    Link --> Answering : no adapter claims the link, no result
    Link --> Resolving : an adapter claims the link
    Resolving --> Answering : document received, rich message built
    Resolving --> Answering : failure or time over, result naming the problem
    Answering --> Answered : Telegram accepts
    Answering --> Refused : Telegram rejects the results
    Refused --> Answered : result naming the refusal accepted
    Answered --> [*]
    note right of Resolving
        One adapter reads the link: the first enabled that claims it.
        The read is given up after a fixed time.
    end note
```

## Components

```mermaid
C4Component
    title Components of the message feature in the server process
    Person(user, "Telegram user", "Mentions the bot with Markdown text or a link and picks a result.")
    Person(developer, "Developer", "Adds a resource adapter.")
    System_Ext(telegram, "Telegram Bot API", "Delivers inline queries, takes the answers and sends the message the user picks.")
    System_Ext(resource, "Linked resource", "The document behind a link, on the web.")
    Container_Boundary(process, "Telegram Rich MD server process") {
        Component(reception, "Update reception", "grammY long polling", "Delivers every update to the extension host.")
        Component(host, "Extension host", "Registry and dispatcher", "Hands out the services of the enabled extensions.")
        Component(feature, "Message feature", "Extension rich-md", "Answers inline queries with rich message results.")
        Component(adapter, "Resource adapter", "Extension", "Claims links and reads them into Markdown documents. None is delivered in this change.")
    }
    Rel(reception, host, "Delivers every update")
    Rel(host, feature, "start(host), onUpdate(update)")
    Rel(feature, telegram, "getMe, answerInlineQuery")
    Rel(feature, host, "services(resource-adapter)")
    Rel(host, adapter, "offers the reading service")
    Rel(feature, adapter, "claims(url), read(url, signal)")
    Rel(adapter, resource, "Reads the document")
    Rel(user, telegram, "Mentions the bot, picks a result")
    Rel(developer, adapter, "Adds as a source module")
```

### Message feature

The feature is one extension of the base under the name `rich-md`, enabled by the operator like every extension. It offers no service. It lives in one module directory with the definition and three parts: the mention handler, the rich message builder and the link resolver. The contract of the adapter is a fourth module of the same directory, exported for the adapters.

At `start` the feature asks Telegram for the bot through the facade and writes one line: that the bot can be mentioned, or that inline mode is off with the BotFather command that switches it on. A failed call is reported and leaves the feature started; the server core has confirmed the token before. The feature stays enabled after the report, so it works as soon as the operator switches inline mode on, without a restart.

At `onUpdate` the feature ignores every update that carries no inline query. For an inline query it runs the lifecycle above and answers exactly once, twice after a refusal. It never throws to the host: a failure inside the feature is reported and turned into the best answer it can give.

The feature writes its own lines with the UTC time prefix, reports on stdout and failures on stderr, as the output of the server does. It holds no token, so there is nothing to redact.

```ts
import type { InlineQuery, RawApi } from "grammy/types";

/** The name under which a resource adapter offers its service. */
const RESOURCE_ADAPTER = "resource-adapter";

/** Answers one inline query exactly once. */
function answer(api: RawApi, host: Host, query: InlineQuery): Promise<void>;

/** The rich message of a Markdown text: media as links, cut at a limit. `source` is the link of a document. */
function toRichMessage(markdown: string, source?: URL): string;

/** The title of a result: the first heading, else the first line, cut to one line of the list. */
function titleOf(markdown: string): string;

/** The adapter that reads the link, by the name of its extension, with its document; or null when no adapter claims the link. Rejects when the read fails or takes too long. */
function resolve(url: URL, host: Host, signal: AbortSignal): Promise<{ adapter: string; document: MarkdownDocument } | null>;
```

#### Mention handler

The handler takes the query text without surrounding whitespace. Empty text answers no result. Text that parses as one `http` or `https` address, with no whitespace inside, takes the link path; every other text takes the Markdown path.

A result is an article result: an `id` of the kind and a hash of the text, at most 64 bytes; the title of the text; the link as description for a document; and the rich message as its content. The Markdown path builds the rich message with the builder. On the link path the resolver is asked: when no adapter claims the link, no result is answered and the host of the link is reported; when a document arrives, the rich message is built with the link as source; when the read fails, the result naming the problem is built, titled with the reason, with a short rich message that names the reason and the link as its content.

The answer goes to Telegram with `cache_time` 0, so that Telegram asks the feature again for every query and a document is read afresh. A refusal by Telegram is answered with one result naming the description of Telegram.

Check: unit tests drive the handler with a recording facade and assert the results of every scenario of `inline-mentions` and `rich-md-from-links`, including the empty list, the refusal and the second answer.

#### Rich message builder

The builder makes the two text changes of decision-13 and decision-14 on the Markdown and nothing else.

Media references become links: the Markdown image syntax with its alternative text, its caption or its address as the link text, and the HTML tags `img`, `video`, `audio` and `tg-document` with their `alt` or `src` as the link text. Code spans and fenced code blocks are left as they are.

The cut applies when the text exceeds 32 000 characters or an estimate of 480 blocks; both leave room for the note. Blocks are estimated by a scan of the lines: a paragraph start after a blank line, a list item, a table row. The cut lands after the last paragraph that fits, never inside a fenced code block, and the note follows: that the text was cut, and the source link when there is one.

Check: unit tests cover every form of media reference, a document of 40 000 characters, a document of 600 short paragraphs, a limit inside a code block, a text within the limits, and the title of a heading, of a plain line and of an empty text.

#### Link resolver

The resolver asks the host for the services under `resource-adapter` and takes the first adapter that claims the link, in the order of the list; no other adapter is asked. It calls `read` with an `AbortSignal` that aborts after 5 seconds and stops waiting at the abort even when an adapter ignores the signal. A rejection of any kind becomes the reason of the adapter's message, or that reading the link took too long.

Check: unit tests with two fixture adapters that claim the same link assert that the first is asked and the second is not; a fixture that never settles is given up after the bound; a fixture that rejects with a reason is passed through; no adapter claiming the link yields no result.

### Resource adapter contract

```ts
/** A Markdown document a resource adapter returns for a link. */
interface MarkdownDocument {
  /** Title of the document; names the result the user picks. */
  title: string;
  /** Markdown in the rich Markdown dialect of Telegram, with absolute links. */
  markdown: string;
}

/** The service a resource adapter offers under the name "resource-adapter". */
interface ResourceAdapter {
  /** Whether the adapter reads this link. Synchronous and cheap: asked for every mention with a link. */
  claims(url: URL): boolean;
  /** Reads the link. Rejects with an error whose message is a short reason for the user. */
  read(url: URL, signal: AbortSignal): Promise<MarkdownDocument>;
}
```

A resource adapter is an extension of the base whose definition offers `{ "resource-adapter": adapter }`. The resolver keeps the invariants of the contract: at most one adapter is asked per link and it is the first that claims the link; no read is waited for longer than the bound; no rejection reaches the host; no link of a document is rewritten. An adapter that returns a relative link produces a broken link in the chat; the contract states the obligation and the feature does not check it.

Check: a fixture adapter in the tests offers the service under the name and the host hands it to the feature; the scenarios of `resource-adapters` run against it.

### Fake Telegram

The fake of the base answers `getMe`, `deleteWebhook` and `getUpdates`. It learns three answers: `getMe` carries `supports_inline_queries` as the test sets it; `getUpdates` returns `inline_query` updates from the script of the test; `answerInlineQuery` records the identifier, the results and `cache_time`, and answers an error when the test asks for a refusal.

Check: an integration test starts the server core against the fake with the feature enabled, feeds one inline query per scenario, and asserts the recorded answer and the lines of the output.

### README

The operator section gains the BotFather step that switches inline mode on, with the placeholder the user sees, and the name `rich-md` among the extensions to enable. The developer section gains the resource adapter contract and the steps to add an adapter: a module that exports a definition offering the service, and one line in the list.

Check: the documented steps add a fixture adapter that passes the test of the contract; the BotFather step is followed once with a test bot.

## Decisions

- [decision-11](<../../../backlog/decisions/decision-11 - Answer-a-mention-as-an-inline-query-result.md>) Answer a mention as an inline query result
- [decision-12](<../../../backlog/decisions/decision-12 - Give-Markdown-to-Telegram-as-rich-Markdown-without-a-parser.md>) Give Markdown to Telegram as rich Markdown without a parser
- [decision-13](<../../../backlog/decisions/decision-13 - Turn-media-references-into-links.md>) Turn media references into links
- [decision-14](<../../../backlog/decisions/decision-14 - Cut-a-document-at-the-rich-message-limit-and-say-so.md>) Cut a document at the rich message limit and say so
- [decision-15](<../../../backlog/decisions/decision-15 - Shape-the-resource-adapter-contract-as-claims-and-read.md>) Shape the resource adapter contract as claims and read
- [decision-16](<../../../backlog/decisions/decision-16 - Offer-no-result-for-an-unsupported-link-and-one-naming-the-problem-for-an-unreadable-link.md>) Offer no result for an unsupported link and one naming the problem for an unreadable link

## Risks / Trade-offs

- [The client sends a query for every change of the text after the mention, and the feature asks Telegram not to cache its answers] -> Every query reaches the feature. A typed Markdown answer costs nothing; a link is read only once an adapter claims it, so an adapter claims a link only when the link is complete.
- [The text after a mention is at most 256 characters] -> Typed Markdown suits short texts. A longer document comes through a link to a Markdown file, which `raw-md-adapter` delivers.
- [Telegram may reject a result at pick time, where the feature cannot see it, for a media address or a miscounted block] -> Media references are turned into links and the block estimate errs towards cutting earlier, so the documented limits are met with room; a rejection at answer time gets the result naming the refusal.
- [A resource adapter runs in the process and reads the web from the machine of the operator] -> As every extension of the base: an operator enables only adapters whose source they trust.
- [A read that hangs] -> The resolver gives up after 5 seconds and aborts; the promise of the adapter may still run to its end, without an effect on the answer.
- [Inline mode is off for the bot] -> Reported at start with the BotFather command. The feature stays enabled and answers from the first mention after the operator switches it on.
- [The feature and the adapters write their own output lines, outside the redaction of the server] -> Neither holds the token; the feature writes only what it computed from a query, and an adapter is responsible for its own lines.
- [Telegram shows a confirmation before a link of a rich message opens] -> Platform behaviour, the same for every bot; it applies to the links that replace media too.
- [Deployment] -> One BotFather step beyond the instructions of the base: `/setinline`, with the placeholder. The README states it next to the settings.
