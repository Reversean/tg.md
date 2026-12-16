# Design

## Context

### System impact

The change adds the NoteX adapter, a resource adapter, to the server of `telegram-bot-server`, on the contract that `inline-rich-md` settles for every resource adapter. The message feature reads a link through the first enabled adapter that claims it; today no adapter claims the address of a NoteX note, so the mention yields no result. After the change a mention with the address of a public note yields one result, and the chat receives the paragraphs, headings and lists of the note as a rich Markdown message sent by the user who picks it, with one line where every other block is. The server core, the update reception, the extension host and the message feature stay as they are.

```mermaid
C4Context
    title Telegram Rich MD server with the NoteX adapter
    Person(user, "Telegram user", "Mentions the bot with the address of a public NoteX note in any chat and picks the result.")
    Person(operator, "Operator", "Runs a personal copy and enables the extensions.")
    Person(developer, "Developer", "Adds extensions.")
    System_Ext(telegram, "Telegram", "Delivers the mention and sends the message the user picks.")
    System_Ext(notex, "NoteX service", "Answers the address of a public note with the note as JSON, without a login.")
    System_Ext(resource, "Linked resource", "The document behind any other link, on the web.")
    System(server, "Telegram Rich MD server", "Runs as a bot, receives its updates, hosts the message feature and the resource adapters.")
    Rel(user, telegram, "Mentions the bot with a note address, picks a result")
    Rel(telegram, server, "Delivers the inline query of the bot", "Bot API, long polling")
    Rel(server, telegram, "Answers with one rich message result", "HTTPS")
    Rel(server, notex, "Reads a public note", "HTTPS, anonymous")
    Rel(server, resource, "Reads other links through other adapters", "HTTPS")
    Rel(operator, server, "Provides settings, starts and stops")
    Rel(developer, server, "Adds extensions as source modules")
```

### Platform facts

Every obligation that depends on NoteX rests on these facts, verified on 2026-12-16 without a login. The NoteX service has no public documentation of its interface; the facts rest on the answer of the public test note of the owner, `https://notex.so/note/pa70FsVja-`, and, where a row names it, on the client code of the web app or on the packages the catalogue names. Where the client code and the answer of the test note differ, the answer counts.

| Fact | Source |
| --- | --- |
| A note is read with `GET https://api.notex.so/note/<id>`, which answers 200 with a JSON object of four members: `note` with `id`, `createdAt`, `updatedAt`, `creatorId` and `content.blocks`; `accessRights` with `canEdit`; `tools`, the tools of the note; and `parents`, an array. Each block is `{ type, data, id }` with an identifier of ten characters. | The answer of the test note |
| The test note holds eleven blocks of the three default kinds: `header` `{ level, text }` with levels 1 to 4, `paragraph` `{ text }`, and `list` `{ style, items }` with the style `unordered` or `ordered`, the items as plain strings and no `meta` member. Its `tools` are `header`, `paragraph` and `list`, each with the package address it names. | The answer of the test note |
| The inline markup on the test note is `<b>`, `<i>`, `<code>`, `<mark>` and `<a href>`, without attributes; an ampersand is written as `&amp;` in the text and in the address of a link, and the text holds characters outside ASCII. The packages add a `class` to `code`, `mark` and `u` and `target` and `rel` to `a`; underline `<u>` comes from a tool of the catalogue and is not on the test note. | The answer of the test note; the packages `@editorjs/editorjs` 2.31.7, `inline-code` 1.5.2, `marker` 1.4.0 and `underline` 1.2.1 on `https://cdn.jsdelivr.net/npm/@editorjs/` |
| The list of a note differs from its package: `@editorjs/list` 2.0.2, the package the catalogue names and serves, saves a `meta` member and the items as objects with `content`, `meta` and `items`, and its style may be `checklist`. That shape was not seen on a real note. | The `save` of the package on `https://cdn.jsdelivr.net/npm/@editorjs/list@2.0.2`; the catalogue |
| A heading takes the levels 1 to 6 in the package; the test note shows the levels 1 to 4. | The `save` of `@editorjs/header` 2.8.1; the answer of the test note |
| An unknown identifier answers 404 with `{"message":"Note not found"}`. An identifier of fewer or more than ten characters answers 400 with `params/notePublicId must NOT have fewer than 10 characters` or `... more than 10 characters`. Ten characters of any kind answer 404: the service checks the length only. | Unauthenticated requests |
| The app names a note in its list by the text of the first block: `&nbsp;` replaced by a space, cut to 50 characters, "Untitled" when empty. | Client code of the app, script `https://notex.so/assets/index-853b94f3.js` |
| The app accepts an identifier of `^[a-zA-Z0-9-_]{10}$` on the path `/note/:id`, which needs no login. `/note/:id/settings` and `/join/:hash` need one. A note becomes public through the setting "Note is published". | Client code of the app |
| `http://notex.so/note/<id>` answers 301 to the `https` address; `www.notex.so` serves nothing. A note may also be reachable under a custom host name of its author. | Unauthenticated requests; client code of the app |
| The catalogue of tools is public: `GET https://api.notex.so/editor-tools/all`. The default tools, enabled for every account, are `header`, `paragraph` and `list`. The catalogue holds `Simple image`, `image`, `embed`, `link`, `attaches`, `table`, `quote`, `warning`, `delimiter`, `nestedList`, `checklist`, `code`, `raw`, `marker`, `inlineCode`, `underline`, `textVariantTune`, `simple-image`, `mermaid` and three entries without a name. An account may add a tool from any address. The adapter turns only the default kinds. | Unauthenticated request; client code of the app (`getToolsAvailable`, `addTool`) |
| A route that needs a login answers 401 with "You must be authenticated to access this resource". | Unauthenticated request to `/user/editor-tools` |

Every obligation that depends on Telegram rests on these facts of the official Telegram Bot API documentation, "Rich Message Formatting Options", verified on 2026-12-16. The Context of `inline-rich-md` records the facts of the message feature.

| Fact | Source |
| --- | --- |
| Rich Markdown "is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML. Supported rich message HTML tags are parsed as described in Rich HTML style." "In inline tags, nested **markdown** is parsed." | https://core.telegram.org/bots/api#rich-message-formatting-options |
| Rich HTML style supports, among others, `b`, `strong`, `i`, `em`, `u`, `ins`, `code`, `mark`, `a` with `href` to a web address, `mailto:`, `tel:` or an anchor, `h1` to `h6`, `p`, `ul`, `ol` with `start` and `li` with a check box. | Same page |
| Rich Markdown syntax covers headings of six levels, `**bold**`, `*italic*`, `` `code` ``, `==marked==`, links in brackets, paragraphs, unordered and ordered list items, task list items `- [ ]` and `- [x]`. | Same page |
| Limits: 32768 UTF-8 characters, 500 blocks and 16 levels of nesting. | Same page |

### Existing use case followed

No code exists yet: the base and the message feature are planned, not implemented. The use case the adapter plugs into was followed in the design and the specs of `inline-rich-md`, from the mention to the result; the integration test of this change runs it again against the implemented feature.

- Extension host: `services("resource-adapter")` returns the adapters of the enabled extensions, collected before the first `start`, in the order of the list of known extensions. The adapter offers its service under this name and needs neither `start` nor `stop`.
- Link resolver of the message feature: it asks `claims(url)` of every enabled adapter in list order, takes the first that claims the link and asks no other; it calls `read(url, signal)` with a signal that aborts after 5 seconds and stops waiting at the abort even when the adapter ignores it; a rejection of any kind becomes the reason of the result, or "Reading the link took too long" at the abort.
- Rich message builder of the message feature: `toRichMessage(markdown, source)` cuts the text at 32 000 characters or an estimate of 480 blocks after the last paragraph that fits and appends the note that names the source. The adapter returns the whole document and relies on the builder for the cut.
- Mention handler: the result is titled with `document.title` and described with the link; the answer goes to Telegram with `cache_time` 0, so a document is read afresh for every query that carries the complete link.

## Goals / Non-Goals

**Goals:**

- A mention with the address of a public note yields one result, and the chat receives the paragraphs, headings and lists of the note as Markdown and every other block named, with every scenario of `notex-notes` verified by an automated test against a fake NoteX service whose fixtures follow the answer of the public test note.
- The adapter satisfies the resource adapter contract as planned: it claims synchronously and cheaply, settles with a document or a reason, honors the abort signal and returns absolute links.
- No new dependency and no setting.

**Non-Goals:**

- Invitation links, notes under a custom host name, child notes, the history of a note, media upload, caching of notes, a NoteX account.
- Any change to the message feature, to the resource adapter contract or to the extension host.
- A rendering for any other kind of block, such as code, a table, an image or raw HTML.

## Ordinary run

The ordinary run follows the requirement "Reads links to public notes" from the mention to the requirement "Returns the note as a Markdown document" and the result the user picks.

```mermaid
sequenceDiagram
    autonumber
    actor User as Telegram user
    participant Telegram
    participant Reception as Update reception
    participant Host as Extension host
    participant Feature as Message feature
    participant Adapter as NoteX adapter
    participant NoteX as NoteX service
    participant Facade as Bot API facade
    User->>Telegram: types @bot and the address of a public note in a chat
    Telegram-->>Reception: inline query q carrying the link
    Reception->>Host: deliver the update with q
    Host->>Feature: onUpdate(update)
    Feature->>Feature: classify the text: one link
    Feature->>Host: services(resource-adapter)
    Host-->>Feature: the enabled adapters in list order
    Feature->>Adapter: claims(url)
    Adapter-->>Feature: true, the link is a note address
    Feature->>Adapter: read(url, signal)
    Adapter->>Adapter: take the identifier from the link
    Adapter->>NoteX: read the note, no login
    NoteX-->>Adapter: the note as JSON
    Adapter->>Adapter: paragraphs, headings and lists to Markdown, every other block named, title from the first block
    Adapter-->>Feature: title and markdown
    Feature->>Feature: rich message from the markdown, cut at a limit
    Feature->>Facade: answerInlineQuery(q.id, one result)
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: True
    Facade-->>Feature: True
    User->>Telegram: picks the result
    Telegram-->>User: the chat receives the note as a rich message sent by the user
```

The last two steps involve no call of the bot: Telegram sends the message as the user from the content of the result. The other outcomes of a read, a refusal of the service, an unusable answer and a read that takes too long, are the transitions of the lifecycle below.

### Lifecycle of a read

```mermaid
stateDiagram-v2
    state "Link claimed" as Claimed
    state "Reading the note" as Reading
    state "Note received" as GotNote
    state "Document built" as Built
    state "Document returned" as Returned
    state "Not found" as NotFound
    state "Not public" as NotPublic
    state "Service unreachable or failed" as Unreachable
    state "Answer is not a note" as Unusable
    state "Note empty" as EmptyNote
    state "Given up, time over" as Aborted
    state "Read failed" as Failed
    [*] --> Claimed
    Claimed --> Reading : read asked with the abort signal
    Reading --> GotNote : the service answers a note
    Reading --> NotFound : 404
    Reading --> NotPublic : 401 or 403
    Reading --> Unreachable : no answer, network error or 5xx
    Reading --> Unusable : other status, or a body that is not a note
    Reading --> Aborted : signal aborted
    GotNote --> EmptyNote : no block with content
    GotNote --> Built : blocks turned into Markdown
    Built --> Returned : title and markdown handed over
    NotFound --> Failed
    NotPublic --> Failed
    Unreachable --> Failed
    Unusable --> Failed
    EmptyNote --> Failed
    Aborted --> Failed
    Returned --> [*]
    Failed --> [*]
    note right of Reading
        One anonymous request to the service address.
        The signal is the only time bound.
    end note
    note right of Failed
        The adapter rejects with the reason and
        writes the cause for the operator.
        The message feature answers the result naming it.
    end note
```

## Components

```mermaid
C4Component
    title Components of the NoteX adapter in the server process
    Person(user, "Telegram user", "Mentions the bot with the address of a public note and picks the result.")
    Person(operator, "Operator", "Enables the adapter by its name.")
    System_Ext(telegram, "Telegram Bot API", "Delivers the mention and sends the message the user picks.")
    System_Ext(notex, "NoteX service", "Answers the address of a public note with the note as JSON, without a login.")
    Container_Boundary(process, "Telegram Rich MD server process") {
        Component(host, "Extension host", "Registry and dispatcher", "Hands out the services of the enabled extensions.")
        Component(feature, "Message feature", "Extension rich-md", "Asks the first adapter that claims a link and turns the document into a result.")
        Component(adapter, "NoteX adapter", "Extension notex", "Claims note addresses and reads them into Markdown documents.")
    }
    Rel(user, telegram, "Mentions the bot, picks a result")
    Rel(telegram, feature, "Inline query in an update, through reception and host")
    Rel(feature, adapter, "claims(url), read(url, signal)")
    Rel(adapter, notex, "Reads a public note", "HTTPS, anonymous")
    Rel(host, adapter, "Collects the offered service before the first start")
    Rel(operator, host, "Enables notex by name")
```

The adapter is one module directory with the definition of the extension and four parts. The definition offers the adapter under the name `resource-adapter` and has no hook: the service is complete without `start`, and the adapter holds nothing to stop.

```ts
import type { MarkdownDocument, ResourceAdapter } from "<the contract module of the message feature>";

/** The identifier of a public note when the link is a note address, else null. Synchronous and cheap. */
function noteIdOf(url: URL): string | null;

/** The note behind an identifier. Rejects with the failure of the adapter. */
function fetchNote(id: string, origin: string, signal: AbortSignal): Promise<Note>;

/** The document of a note, or the failure of the adapter when no block carries content. `link` is the address the user mentioned. */
function toDocument(note: Note, link: URL): MarkdownDocument;

/** The inline markup of a block, with the tags Telegram supports and the text escaped; or plain text. */
function inline(html: string, link: URL, plain: boolean): string;

/** The extension: known by name, enabled by the operator, offering the service. */
const notex: Extension & { offers: { "resource-adapter": ResourceAdapter } };
```

### Link matcher

`noteIdOf` answers the identifier when the link has the host `notex.so`, the scheme `http` or `https`, and a path that is `/note/` followed by exactly ten characters of letters, digits, hyphens and underscores, with nothing after them but one slash. A query or a fragment is ignored. Any other link yields `null`, and the adapter claims nothing else.

Check: unit tests assert the identifier for the address with `https`, with `http`, with a trailing slash and with a query, and `null` for an identifier of nine and of eleven characters, for a character outside the alphabet, for the invitation path, for another host and for a subpath such as the settings of a note.

### Reader

`fetchNote` sends one `GET` to `<origin>/note/<id>` with `Accept: application/json`, no authorization header and the signal of the contract, and maps the answer.

| Answer | Outcome |
| --- | --- |
| 2xx with a JSON body that carries `note.content.blocks` as a list, each with a `type` | the note |
| 404 | failure "Note not found" |
| 401, 403 | failure "The note is not public" |
| network error, 5xx | failure "NoteX cannot be reached" |
| any other status, a body that is not JSON, or a body without blocks | failure "The note cannot be read" |
| the signal aborted | failure "Reading the note took too long" |

`origin` is the address of the NoteX service, fixed in the definition: a note can be read in no other way, and the owner accepts the fixed address for now. The definition in the list of known extensions uses the official address; the tests build an adapter around a fake service, as the base overrides the Bot API address for tests only. The reader reads the body whole.

For every failed read the adapter writes one line to stderr with the UTC time prefix: the identifier of the note, and the status with the message of the service, or that the answer is not a note. The line carries no content of the note. A successful read writes nothing; the message feature reports the answer.

Check: unit tests run the reader against the fake service with a scripted note, a 404, a 403, a 500, a non-JSON body, a body without blocks and a hanging answer that is aborted; they assert the outcome of each and that the fake received no authorization header; one test asserts the output line of a refusal and of an unusable answer.

### Document

`toDocument` returns `{ title, markdown }`.

The title is the plain text of the first block, as the requirement "Titles the result with the title of the note" states: the inline markup without any tag, `&nbsp;` as a space, whitespace collapsed to one line, cut to 50 characters counted in code points so that an emoji stays whole, and "Untitled" when the first block carries no text or is not a text block.

The Markdown is the blocks of the note in their order, each turned by the table below and separated by one blank line. A block whose content is empty after the inline step is left out. When no block is left, the read fails with "The note is empty" instead of returning a document. The document ends with the last block: the adapter adds no footer and no link to the note, because the result already carries the link as its description and the builder adds the source to the cut note.

| Block kind | Markdown |
| --- | --- |
| `header` | a heading of the level of the block, 1 to 6 |
| `paragraph` | a paragraph |
| `list` | items of the style of the block: ordered, numbered from the first number of `meta.start` when the block carries one and counted upwards otherwise, unordered with `-`, checklist with `- [ ]` or `- [x]` by `meta.checked`. An item is a string, as on the test note, or an object whose `content` is the text, as the package saves it. The `items` of an item are a nested list, indented under the item; an item nested deeper than 16 levels is shown at the 16th level |
| anything else | the placeholder |

The placeholder is one line in italics: that a block is not shown here, the kind of the block, and a link to the note with its address. A block without a kind is named as a block without a kind. The kinds are matched by the `type` of the block alone, so a block of a tool of the catalogue, of a tool from outside it and raw HTML are named alike.

Check: unit tests render one fixture per row of the table and assert the Markdown, with the two lists of the test note and one list in the shape of the package; one fixture holds a code block, an image and a block of an unknown kind between a paragraph and a list and asserts the three placeholder lines with their link and the text around them; one fixture holds no block with content and asserts the failure; one asserts the title of a heading, of a bold first block, of an empty first block, of a long first block and of a long first block with an emoji at the cut.

### Inline step

`inline` is the one place where the text of a block becomes Markdown. It runs the text through the HTML rewriter of the runtime with element handlers and a text handler.

- The elements `b`, `i`, `u`, `code` and `mark` stay; every attribute is removed.
- An `a` stays with its `href` alone, its entities decoded, when the address is a web address, a `mailto:` address or a `tel:` address; a relative address other than a bare fragment is resolved against the NoteX site; any other address, such as a script or a fragment, loses the element and keeps its text.
- A `br` becomes a line break.
- `script`, `style`, `iframe`, `object`, `embed` and the media elements are removed with their content.
- Every other element is unwrapped to its content.
- Each text chunk is decoded and escaped: a backslash is escaped first, then backslashes are placed before the characters that the rich Markdown of Telegram reads as formatting or as the start of a line, so that the text between the tags stays as written. The characters that begin a line, such as a hash, a greater-than sign, a dash or a digit followed by a dot, are escaped at the start of a block.

With `plain` set, every element is unwrapped and the text is joined; this gives the title.

The set of escaped characters is fixed in one module and verified with a test bot in the integration checks, because the documentation of Telegram shows a backslash escape for one character only.

Check: unit tests assert the Markdown of the paragraphs of the test note with each of the tags, with a link whose address holds an ampersand, with an entity in the text, with characters outside ASCII, and with a relative link, a `mailto:` link, a script link, a line break, a `span`, a script element and the characters `*`, `_`, two tildes, two equal signs, a pipe, brackets, a dollar sign and a tag-like text; one asserts the plain text of the same paragraph.

### List of known extensions

The definition `notex` is imported in the list of known extensions after the message feature. The host starts nothing for it and hands out its service under `resource-adapter`; the resolver finds it in list order. Two adapters never claim the same link, so the order among the adapters does not matter.

Check: an integration test starts the server core against the fake Telegram and the fake NoteX service with `notex` enabled and with it not enabled, feeds one inline query with a note address per scenario of the requirement "Reads links to public notes", and asserts the recorded answer.

### Fake NoteX service

The fake is an in-process HTTP server, like the fake Telegram of the base. It answers `GET /note/<id>` from the script of the test: a note from a fixture file, a status with a body, a non-JSON body, or no answer until the test ends it. It records the path, the method and the headers of every call, and the tests assert that no call carries an authorization header.

The fixtures are written from the answer of the public test note and vary its blocks for the cases of the specs; one fixture carries a list in the shape the package saves. The integration checks verify what no fixture can show: a note written in the editor of NoteX, and a note that is not published.

### README

The operator section names `notex` among the extensions to enable, with one sentence: the extension reads the address of a public NoteX note and needs no setting. The developer section stays as it is: the resource adapter contract and the steps to add an adapter are documented by `inline-rich-md`, and this adapter follows them.

Check: the integration test of the list enables `notex` by its name from the settings, and each documented command runs as written from the repository root.

## Decisions

- [decision-23](<../../../backlog/decisions/decision-23 - Claim-a-link-only-when-it-carries-a-complete-note-identifier.md>) Claim a link only when it carries a complete note identifier
- [decision-32](<../../../backlog/decisions/decision-32 - Turn-the-three-default-kinds-of-blocks-into-Markdown-and-name-every-other-block.md>) Turn the three default kinds of blocks into Markdown and name every other block
- [decision-25](<../../../backlog/decisions/decision-25 - Keep-the-inline-formatting-of-a-note-as-the-tags-Telegram-supports.md>) Keep the inline formatting of a note as the tags Telegram supports
- [decision-26](<../../../backlog/decisions/decision-26 - Fail-with-one-of-five-short-reasons-and-write-the-detail-for-the-operator.md>) Fail with one of five short reasons and write the detail for the operator
- [decision-27](<../../../backlog/decisions/decision-27 - Read-a-note-with-the-means-of-the-runtime-and-no-new-dependency.md>) Read a note with the means of the runtime and no new dependency
- [decision-28](<../../../backlog/decisions/decision-28 - Title-the-result-with-the-text-of-the-first-block-as-NoteX-does.md>) Title the result with the text of the first block as NoteX does

## Risks / Trade-offs

- [A note with a code block, a table, an image or a file arrives with a line where the block is, and a developer note loses its code in the chat] -> Accepted by the owner for now: the line names the block and links to the note, and a later change adds a kind once its shape is verified on a real note.
- [The shape of a list written in the editor of NoteX is not verified: the test note holds the items as strings and the package saves objects] -> The renderer reads both shapes; the integration check reads a note written in the editor and settles the difference.
- [An account may add a tool from any address, so the kinds of blocks are open-ended] -> A block of any other kind is named, and the adapter needs no update for a new kind.
- [The escaping of Markdown characters inside the text rests on Telegram honoring backslash escapes, which its documentation shows for one character] -> The set of escaped characters lives in one module and is verified with a test bot in the integration checks; a character that Telegram renders with its backslash is removed from the set there.
- [A list numbered with letters or roman numerals loses its numbering style, and a list nested deeper than 16 levels is shown at the 16th level] -> Rendered with digits and cut at the level Telegram carries; rare in a note.
- [The note service has no published interface documentation, no terms for automated reads were found, and the service address is fixed in the adapter] -> The owner accepts the fixed address for now, because a note can be read in no other way. The adapter sends one anonymous request per mention with a complete address, as the app does for a visitor, and a refusal is reported with its status to the operator.
- [What the service answers for a note that is not published is not verified] -> A 404 shows "Note not found" and a 401 or 403 shows "The note is not public"; both are honest, and the output line of the adapter carries the status.
- [A failed read writes two lines: the detail of the adapter and the reason of the message feature] -> Accepted by the owner: the output of the server is the only channel for the errors of the bot.
- [The output of the adapter names the identifier of a note it could not read] -> The identifier is what the user typed into a Telegram chat; no content of a note is written.
- [A note is read afresh for every query that carries its complete address] -> A complete address is queried once or twice per mention, because the identifier has a fixed length and the result disappears when the user types past it; the message feature asks Telegram not to cache the answer.
- [Deployment] -> One name, `notex`, among the enabled extensions; no setting. The README states it.
