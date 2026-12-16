# Design

## Context

### System impact

The change adds the NoteX adapter, a resource adapter, to the server of `telegram-bot-server`, on the contract that `inline-rich-md` settles for every resource adapter. The message feature reads a link through the first enabled adapter that claims it; today no adapter claims the address of a NoteX note, so the mention yields no result. After the change a mention with the address of a public note yields one result, and the chat receives the note as a rich Markdown message sent by the user who picks it. The server core, the update reception, the extension host and the message feature stay as they are.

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

Every obligation that depends on NoteX rests on these facts, verified on 2026-12-16 without a login. The NoteX service has no public documentation of its interface; the facts come from unauthenticated requests and from the client code of the web app, which the app delivers to every visitor as a public script.

| Fact | Source |
| --- | --- |
| A note is read with `GET https://api.notex.so/note/<id>`. The app calls the same address for a visitor without a session. | Client code of the app: `getNoteById(id)` is `transport.get("/note/" + id)`; an anonymous session sends no authorization header. Script `https://notex.so/assets/index-853b94f3.js` |
| An unknown identifier answers 404 with `{"message":"Note not found"}`. An identifier of fewer or more than ten characters answers 400 with `params/notePublicId must NOT have fewer than 10 characters` or `... more than 10 characters`. Ten characters of any kind answer 404: the service checks the length only. | Unauthenticated requests |
| The answer carries `note`, whose `content.blocks` is the list of blocks, and next to it `accessRights.canEdit`, `tools`, `parentNote` and `parents`. Not verified on a real public note: none was available. | Client code of the app: the note page reads `note`, `accessRights.canEdit`, `tools`, `parentNote` and `parents` from the answer |
| A new note starts with a header of level 1 and a paragraph, both empty; the content of a note is saved as `{ blocks: [{ type, data }] }`. | Client code of the app |
| The app names a note in its list by the text of the first block: `&nbsp;` replaced by a space, cut to 50 characters, "Untitled" when empty. | Client code of the app |
| The app accepts an identifier of `^[a-zA-Z0-9-_]{10}$` on the path `/note/:id`, which needs no login. `/note/:id/settings` and `/join/:hash` need one. A note becomes public through the setting "Note is published". | Client code of the app |
| `http://notex.so/note/<id>` answers 301 to the `https` address; `www.notex.so` serves nothing. A note may also be reachable under a custom host name of its author. | Unauthenticated requests; client code of the app |
| The catalogue of tools is public: `GET https://api.notex.so/editor-tools/all`. The default tools, enabled for every account, are `header`, `paragraph` and `list`. The catalogue holds `Simple image`, `image`, `embed`, `link`, `attaches`, `table`, `quote`, `warning`, `delimiter`, `nestedList`, `checklist`, `code`, `raw`, `marker`, `inlineCode`, `underline`, `textVariantTune`, `simple-image`, `mermaid` and three entries without a name. An account may add a tool from any address. | Unauthenticated request; client code of the app (`getToolsAvailable`, `addTool`) |
| Data shapes of the tools, read from the `save` of the package each catalogue entry names: `header` 2.8.1 `{ text, level }` with levels 1 to 6; `paragraph` 2.11.3 `{ text }`; `list` 2.0.2 `{ style: ordered, unordered or checklist, meta: { start, counterType }, items: [{ content, meta: { checked }, items }] }`; `nestedList` 1.4.3 `{ style, items: [{ content, items }] }`; `checklist` 1.6.0 `{ items: [{ text, checked }] }`; `code` 2.9.4 `{ code }` without a language; `quote` 2.7.6 `{ text, caption, alignment }`; `table` 2.4.6 `{ withHeadings, content: string[][] }`; `warning` 1.4.1 `{ title, message }`; `delimiter` 1.4.2 `{}`; `image` 2.10.3 `{ file: { url }, caption }`; `simple-image` 1.6.0 `{ url, caption }`; `attaches` 1.3.2 `{ file: { url }, title }`; `link` 2.6.2 `{ link, meta: { title } }`; `embed` 2.8.0 `{ service, source, embed, caption }`; `raw` 2.5.1 `{ html }`. | Sources of the packages on `https://cdn.jsdelivr.net/npm/@editorjs/<name>@<version>` |
| The text of a block is inline HTML: `<b>`, `<i>` and `<a href target rel>` from the core of the editor 2.31.7; `<code class="inline-code">`, `<mark class="cdx-marker">` and `<u class="cdx-underline">` from the inline tools of the catalogue. | Sources of the packages |
| A route that needs a login answers 401 with "You must be authenticated to access this resource". | Unauthenticated request to `/user/editor-tools` |

Every obligation that depends on Telegram rests on these facts of the official Telegram Bot API documentation, "Rich Message Formatting Options", verified on 2026-12-16. The Context of `inline-rich-md` records the facts of the message feature.

| Fact | Source |
| --- | --- |
| Rich Markdown "is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML. Supported rich message HTML tags are parsed as described in Rich HTML style." "In inline tags, nested **markdown** is parsed." | https://core.telegram.org/bots/api#rich-message-formatting-options |
| Rich HTML style supports, among others, `b`, `strong`, `i`, `em`, `u`, `ins`, `code`, `mark`, `a` with `href` to a web address, `mailto:`, `tel:` or an anchor, `h1` to `h6`, `p`, `pre`, `blockquote`, `cite`, `ul`, `ol` with `start`, `li` with a check box, `hr`, `img`, `video`, `audio`, `tg-document`. | Same page |
| Rich Markdown syntax covers headings of six levels, `**bold**`, `*italic*`, `` `code` ``, `==marked==`, links in brackets, paragraphs, fenced code blocks with a language, `---`, unordered and ordered list items, task list items `- [ ]` and `- [x]`, block quotations with `>`, media with `![](url "caption")`, tables and formulas. | Same page |
| Limits: 32768 UTF-8 characters, 500 blocks, 16 levels of nesting, 50 media attachments, 20 table columns. "Table cells can contain only inline formatting." "Media blocks support only HTTP and HTTPS URLs." "Media can be specified only as a separate block." | Same page |
| A rich message in an inline query result may use "only previously uploaded files"; the result takes no upload. | https://core.telegram.org/bots/api/types/inputrichmessagecontent |

### Existing use case followed

No code exists yet: the base and the message feature are planned, not implemented. The use case the adapter plugs into was followed in the design and the specs of `inline-rich-md`, from the mention to the result; the integration test of this change runs it again against the implemented feature.

- Extension host: `services("resource-adapter")` returns the adapters of the enabled extensions, collected before the first `start`, in the order of the list of known extensions. The adapter offers its service under this name and needs neither `start` nor `stop`.
- Link resolver of the message feature: it asks `claims(url)` of every enabled adapter in list order, takes the first that claims the link and asks no other; it calls `read(url, signal)` with a signal that aborts after 5 seconds and stops waiting at the abort even when the adapter ignores it; a rejection of any kind becomes the reason of the result, or "Reading the link took too long" at the abort.
- Rich message builder of the message feature: `toRichMessage(markdown, source)` turns the Markdown image syntax and the HTML media tags into links, cuts the text at 32 000 characters or an estimate of 480 blocks after the last paragraph that fits and appends the note that names the source. The adapter returns the whole document and relies on the builder for both steps.
- Mention handler: the result is titled with `document.title` and described with the link; the answer goes to Telegram with `cache_time` 0, so a document is read afresh for every query that carries the complete link.

## Goals / Non-Goals

**Goals:**

- A mention with the address of a public note yields one result, and the chat receives the note with every block of a known kind as Markdown or as a link, with every scenario of `notex-notes` verified by an automated test against a fake NoteX service.
- The adapter satisfies the resource adapter contract as planned: it claims synchronously and cheaply, settles with a document or a reason, honors the abort signal and returns absolute links.
- No new dependency and no setting.

**Non-Goals:**

- Invitation links, notes under a custom host name, child notes, the history of a note, media upload, caching of notes, a NoteX account.
- Any change to the message feature, to the resource adapter contract or to the extension host.
- A rendering for block kinds outside the catalogue of NoteX, and for raw HTML.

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
    Adapter->>Adapter: blocks to Markdown, title from the first block
    Adapter-->>Feature: title and markdown
    Feature->>Feature: rich message from the markdown, media to links, cut at a limit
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

`origin` is the address of the NoteX service. The definition in the list of known extensions uses the official address; the tests build an adapter around a fake service, as the base overrides the Bot API address for tests only. The reader reads the body whole.

For every failed read the adapter writes one line to stderr with the UTC time prefix: the identifier of the note, and the status with the message of the service, or that the answer is not a note. The line carries no content of the note. A successful read writes nothing; the message feature reports the answer.

Check: unit tests run the reader against the fake service with a scripted note, a 404, a 403, a 500, a non-JSON body, a body without blocks and a hanging answer that is aborted; they assert the outcome of each and that the fake received no authorization header; one test asserts the output line of a refusal and of an unusable answer.

### Document

`toDocument` returns `{ title, markdown }`.

The title is the plain text of the first block, as the requirement "Titles the result with the title of the note" states: the inline markup without any tag, `&nbsp;` as a space, whitespace collapsed to one line, cut to 50 characters, and "Untitled" when the first block carries no text or is not a text block.

The Markdown is the blocks of the note in their order, each turned by the table below and separated by one blank line. A block whose content is empty after the inline step is left out. When no block is left, the read fails with "The note is empty" instead of returning a document. The document ends with the last block: the adapter adds no footer and no link to the note, because the result already carries the link as its description and the builder adds the source to the cut note.

| Block kind | Markdown |
| --- | --- |
| `header` | a heading of the level of the block, 1 to 6 |
| `paragraph` | a paragraph |
| `list` | items of the style of the block: ordered with the first number of `meta.start` and the following numbers counted upwards, unordered with `-`, checklist with `- [ ]` or `- [x]` by `meta.checked`; the `items` of an item are a nested list, indented under the item; an item nested deeper than 16 levels is shown at the 16th level |
| `nestedList`, `checklist` | the same list, with `content` and `items`, or `text` and `checked`, as the fields of the item |
| `code` | a fenced code block with the code as written; the fence is longer than the longest run of backticks inside the code |
| `quote` | a block quotation of the text, one `> ` before each line, followed by the caption in italics when the block carries one |
| `table` | a table: the first row is the header when `withHeadings` is set, else the header is an empty row; every cell is inline, a pipe inside a cell is escaped and a line break becomes a space; a table with more than 20 columns becomes the placeholder |
| `warning` | a block quotation with the title in bold and the message |
| `delimiter` | `---` |
| `image`, `Simple image`, `simple-image` | the Markdown image syntax with the caption as the alternative text and the address of the image; a relative address is resolved against the service address; no address becomes the placeholder |
| `attaches` | a link with the title of the file and the address of the file, a relative one resolved against the service address |
| `link` | a link with `meta.title` and the address, or the bare address without a title |
| `embed` | a link to `source`, with the caption as the link text when the block carries one, else with the address |
| anything else, including `raw` | the placeholder |

The placeholder is one line in italics: that a block is not shown here, the kind of the block, and a link to the note with its address. A block without a kind is named as a block without a kind. The kinds are matched by the `type` of the block, whatever tool of the catalogue produced it: the catalogue carries three tools named `code` and three image tools under different names.

The media references are returned as the Markdown image syntax with an absolute address, and the builder of the message feature turns them into links, as decision-13 of `inline-rich-md` foresees for every resource adapter. The adapter needs no handling of its own for media.

Check: unit tests render one fixture note per row of the table and assert the Markdown; one fixture mixes the kinds with an unknown kind and a `raw` block between two paragraphs and asserts the two placeholder lines and the paragraphs around them; one fixture holds no block with content and asserts the failure; one asserts the title of a heading, of a bold first block, of an empty first block and of a long first block.

### Inline step

`inline` is the one place where the text of a block becomes Markdown. It runs the text through the HTML rewriter of the runtime with element handlers and a text handler.

- The elements `b`, `i`, `u`, `code` and `mark` stay; every attribute is removed.
- An `a` stays with its `href` alone when the address is a web address, a `mailto:` address or a `tel:` address; a relative address other than a bare fragment is resolved against the NoteX site; any other address, such as a script or a fragment, loses the element and keeps its text.
- A `br` becomes a line break.
- `script`, `style`, `iframe`, `object`, `embed` and the media elements are removed with their content.
- Every other element is unwrapped to its content.
- Each text chunk is decoded and escaped: backslashes are placed before the characters that the rich Markdown of Telegram reads as formatting or as the start of a line, so that the text between the tags stays as written. The characters that begin a line, such as a hash, a greater-than sign, a dash or a digit followed by a dot, are escaped at the start of a block.

With `plain` set, every element is unwrapped and the text is joined; this gives the title.

The set of escaped characters is fixed in one module and verified with a test bot in the integration checks, because the documentation of Telegram shows a backslash escape for one character only.

Check: unit tests assert the Markdown of a paragraph with each of the six tags, with a relative link, a `mailto:` link, a script link, a line break, a `span`, a script element, an entity, and the characters `*`, `_`, two tildes, two equal signs, a pipe, brackets, a dollar sign and a tag-like text; one asserts the plain text of the same paragraph.

### List of known extensions

The definition `notex` is imported in the list of known extensions after the message feature. The host starts nothing for it and hands out its service under `resource-adapter`; the resolver finds it in list order. Two adapters never claim the same link, so the order among the adapters does not matter.

Check: an integration test starts the server core against the fake Telegram and the fake NoteX service with `notex` enabled and with it not enabled, feeds one inline query with a note address per scenario of the requirement "Reads links to public notes", and asserts the recorded answer.

### Fake NoteX service

The fake is an in-process HTTP server, like the fake Telegram of the base. It answers `GET /note/<id>` from the script of the test: a note from a fixture file, a status with a body, a non-JSON body, or no answer until the test ends it. It records the path, the method and the headers of every call, and the tests assert that no call carries an authorization header.

The fixtures are hand-written from the data shapes of the platform facts. The integration checks replace none of them; they verify the shapes against a real public note once and record the result.

### README

The operator section names `notex` among the extensions to enable, with one sentence: the extension reads the address of a public NoteX note and needs no setting. The developer section stays as it is: the resource adapter contract and the steps to add an adapter are documented by `inline-rich-md`, and this adapter follows them.

Check: the integration test of the list enables `notex` by its name from the settings, and each documented command runs as written from the repository root.

## Decisions

### Claim a link only when it carries a complete note identifier

status: proposed

**Context**

The client sends a query for every change of the text after the mention, so a note address arrives incomplete many times before it is complete. An adapter that claims an incomplete address produces the result naming a problem on every keystroke; an adapter that waits for a complete address keeps the result list calm. The address of a note carries an identifier of a fixed length; the address of an invitation carries a hash whose length the app does not fix.

**Decision**

The adapter claims a link exactly when its host is `notex.so`, its scheme is `http` or `https`, and its path is the note path with an identifier of exactly ten letters, digits, hyphens or underscores, followed by nothing but one optional slash. A query or a fragment of the link is ignored. The adapter claims no invitation link and no link under another host, including a custom host name of a note.

**Consequences**

The result appears when the identifier is complete and disappears when the user types past it, because the link has stopped being a note address. An invitation link yields no result, as every link that no enabled adapter reads. A note under a custom host name yields no result.

**Research**

The app validates an identifier with `^[a-zA-Z0-9-_]{10}$` and routes `/note/:id` without a login; `/join/:hash` requires one. The service answers 400 to an identifier shorter or longer than ten characters and 404 to ten characters of any kind, so it checks the length only; the adapter follows the stricter rule of the app. `http://notex.so/note/<id>` answers 301 to the `https` address; `www.notex.so` serves nothing. Sources: the client code of the app and unauthenticated requests, recorded under Platform facts.

**Alternatives**

- Claim the note path with an identifier of any length and let the read fail: produces "Note not found" on every keystroke of an incomplete identifier. Rejected.
- Claim invitation links and name the problem, for instance that the link invites to a note and needs a login: helpful to the user, but the hash has no known length, so the result flickers while it is typed. Rejected; a later change may add it with a known length.

### Turn every block of a known kind into Markdown and name every other block

status: proposed

**Context**

A note is a list of blocks whose kinds depend on the tools its author enabled: three default tools, a catalogue of tools, and any tool from any address. The adapter can map the three default kinds, the kinds whose shape the catalogue settles, or guess a rendering for a kind it does not know.

**Decision**

The adapter turns the block kinds of the mapping table under Document into Markdown or into links: heading, paragraph, list with its checklist and nested items, code, quotation, table, warning, delimiter, image, attached file, link block and embedded content. Every other block becomes the placeholder line that names the kind of the block and links to the note. The kinds are the three default tools of NoteX and the tools of its catalogue whose data shape is settled by the package the catalogue names. Raw HTML is not rendered and becomes the placeholder, like a block of an unknown kind.

**Consequences**

A note written with the default tools and with the common tools of the catalogue arrives whole in the chat, including its code, tables and checklists. A note with a tool from outside the catalogue, such as a diagram, arrives with a line where the diagram is, and the reader can open the note for it. The mapping rests on the data shapes of the tool packages and not on a real note; a kind whose shape differs in NoteX becomes a placeholder or a malformed block and is corrected in one row of the table.

**Research**

`GET https://api.notex.so/editor-tools/all` answers without a login and names the default tools `header`, `paragraph` and `list` and the catalogue. The data shapes were read from the `save` of each package the catalogue names. Two facts differ from what the names suggest: `list` is version 2.0.2 of the package, whose items are objects with `content`, `meta` and `items` and whose style is `ordered`, `unordered` or `checklist`, so one tool covers the list, the checklist and the nested list; `code` 2.9.4 stores `{ code }` and no language, so a code block of a note carries no language to highlight. The catalogue carries user-added entries: three tools named `code`, three image tools under different names and three entries without a name. Sources: recorded under Platform facts.

**Alternatives**

- The three default kinds only, and the placeholder for everything else: the least work and fully covered by the known kinds, but a note with a code block or a table, which is what a developer writes in a note, arrives with holes. Rejected.
- A generic rendering of an unknown kind from its text fields, such as a `text` or a `caption` field: more blocks arrive, but a field of the same name can mean something else in another tool, and the output is wrong without anyone noticing. Rejected in favour of the placeholder, which says what is missing.

### Keep the inline formatting of a note as the tags Telegram supports

status: proposed

**Context**

The text of a block is inline HTML: six kinds of tags from the inline tools of the editor, with attributes, entities and line breaks. The document must be rich Markdown of Telegram, which parses Markdown syntax and, inside it, the HTML tags of its rich HTML style. The adapter can keep the tags, convert them to Markdown syntax, or strip them.

**Decision**

The adapter keeps `b`, `i`, `u`, `code`, `mark` and `a` as tags, removes every attribute but the address of a link, resolves a relative link against the NoteX site, drops the address of a link that is neither web, mail nor phone, turns a line break tag into a line break, removes script-like and media elements with their content, unwraps every other element, and escapes the text between the tags so that Telegram parses no Markdown and no tag from it.

**Consequences**

Every inline format a note can carry renders in Telegram, because the six tags are part of what Telegram supports. A reader of the Markdown source sees HTML in a paragraph rather than Markdown syntax; the source is what Telegram receives, not what a person edits. Text with Markdown characters stays as written as far as Telegram honours backslash escapes, which the integration checks verify with a test bot.

**Research**

The inline tools produce exactly these tags: `<b>`, `<i>` and `<a href target rel>` in the core of the editor 2.31.7; `<code class="inline-code">`, `<mark class="cdx-marker">` and `<u class="cdx-underline">` in the packages of the catalogue. Telegram: "Rich Markdown is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML. Supported rich message HTML tags are parsed as described in Rich HTML style", and the rich HTML style lists `b`, `i`, `u`, `code`, `mark` and `a` with an address among its tags. Sources: recorded under Platform facts.

**Alternatives**

- Convert the tags to Markdown syntax, such as `**` for bold and `==` for marked text: adjacent and nested markers are ambiguous, underline has no Markdown syntax and stays a tag anyway, and the text still needs escaping. Rejected.
- Strip every tag and deliver plain text: the simplest path, at the price of losing bold, links and inline code in every note. Rejected.

### Fail with one of five short reasons and write the detail for the operator

status: proposed

**Context**

A read fails because the note does not exist, is not published, is empty, or because the service is unreachable, refuses, or answers something unexpected. The contract asks for a short reason without internal detail, which is all the user sees; the operator needs the detail to tell a wrong identifier from a change of the service.

**Decision**

The adapter fails with one of five reasons: "Note not found" for a 404 answer, "The note is not public" for a 401 or a 403, "NoteX cannot be reached" when the service cannot be reached or answers with a failure of its own, "The note cannot be read" for any other answer, including one that is not a note, and "The note is empty" when no block carries content. A read aborted by the signal fails with "Reading the note took too long". For every failed read the adapter writes one line to stderr with the UTC time prefix, naming the note and the status or the fault, and no content of the note.

**Consequences**

The user can tell a wrong identifier from an outage of NoteX and from a note its author has yet to publish. The operator sees the status behind a short reason; a failed read writes two lines, the one of the adapter with the detail and the one of the message feature with the reason. What the service answers for a note that is not published is not verified; the mapping covers both a 404 and a 401 or 403, and each is honest.

**Research**

404 answers `{"message":"Note not found"}`; 400 answers `params/notePublicId must NOT have fewer than 10 characters`; a route that needs a login answers 401 "You must be authenticated to access this resource", and the client of the app maps 403 to "Access Denied". The message of a 400 names a parameter and a code of the service, which the contract forbids as internal detail. Sources: unauthenticated requests, recorded under Platform facts.

**Alternatives**

- Pass the message of the service through as the reason: right for "Note not found", wrong for a validation error, which names a parameter and a code. Rejected.
- One reason for every failure, such as "The note cannot be read": the simplest set, but the user cannot tell a typo from an outage or from a note that is not public. Rejected.

### Read a note with the means of the runtime and no new dependency

status: proposed

**Context**

The adapter fetches JSON, checks one answer shape and cleans inline HTML. Each step can be done with a library: a schema validator for the shape, and an HTML parser with a sanitizer for the markup, which must not be done with regular expressions; or with what the runtime provides.

**Decision**

The adapter uses `fetch` of the runtime with the signal of the contract, `JSON.parse` with hand-written checks of the answer shape, and the HTML rewriter of Bun for the inline markup: element handlers keep the six tags, strip attributes and unwrap or remove the other elements, and a text handler escapes the text. No dependency is added.

**Consequences**

One set of packages to install, as the base. The markup passes through a real HTML parser, so attributes with quotes, entities and malformed nesting from the contenteditable editor are handled. The adapter runs on Bun only, as the base does. The shape checks are three: the answer carries a note, the note carries blocks, and every block carries a kind.

**Research**

Bun 1.4.5 documents `HTMLRewriter`, built on the HTML rewriter of Cloudflare: `on(selector, { element, text })` with `removeAttribute`, `remove`, `removeAndKeepContent` and `setInnerContent`; `transform` of a string is synchronous, and `replace` on a text chunk escapes the text it writes. Tried on 1.4.5 with the markup of a paragraph: attributes were stripped, a `span` was unwrapped, a `script` element was removed with its content, and a line break tag needs a handler of its own to become a line break. Source: https://bun.com/docs/runtime/html-rewriter

**Alternatives**

- A schema library for the answer and a parser library with a sanitizer for the markup: two dependencies and their configuration for one answer shape and six tags. Rejected.
- Regular expressions over the markup: no dependency, but HTML is not a regular language, and the editor produces attributes with quotes and entities. Rejected.

### Title the result with the text of the first block as NoteX does

status: proposed

**Context**

A note has no title field: its first block is the title, whatever its kind, and it may be empty. The list of notes of NoteX names a note by a rule the app applies to the same data.

**Decision**

The adapter titles the document with the plain text of the first block on one line, cut to 50 characters, and with "Untitled" when the first block carries no text. The first block stays in the document as every other block.

**Consequences**

The result is titled as the note is titled in NoteX, so a reader finds it again. A note whose first block is a long paragraph is titled with its beginning.

**Research**

The app names a note in its list by the text of its first block, with `&nbsp;` replaced by a space, cut to 50 characters, and "Untitled" when empty. Source: the client code of the app, recorded under Platform facts.

**Alternatives**

- The first heading of any level, else the first line, which is the rule of the message feature for typed Markdown. Consequence: a note whose first block is a paragraph is titled by another rule than NoteX uses. Rejected in favour of the rule of the app.

## Risks / Trade-offs

- [The shape of a real public note rests on the client code of the app, not on a note] -> The implementation verifies it first, against a public note of the owner, before the renderer is built. A differing field path changes the reader and the fixtures; a block that differs from the shape of its tool changes one row of the mapping table.
- [The address of an attachment of a note is not known: it may be relative to the service address] -> A relative address is resolved against the service address, where the app loads attachments from. A wrong base produces a broken link for that one attachment and nothing else; the integration check with a real note settles it.
- [An account may add a tool from any address, so the kinds of blocks are open-ended] -> A block of an unknown kind becomes the placeholder, and the note is shown around it; the adapter needs no update for a new kind.
- [The escaping of Markdown characters inside the text rests on Telegram honoring backslash escapes, which its documentation shows for one character] -> The set of escaped characters lives in one module and is verified with a test bot in the integration checks; a character that Telegram renders with its backslash is removed from the set there.
- [A list numbered with letters or roman numerals, or a quotation aligned to a side, loses that detail] -> Rendered with digits and without alignment.
- [A table with more than 20 columns becomes a placeholder, and a list nested deeper than 16 levels is shown at the 16th level] -> Rare in a note; the limits of Telegram leave no better rendering.
- [The note service has no published interface documentation, and no terms for automated reads were found] -> The adapter sends one anonymous request per mention with a complete address, as the app does for a visitor, and a refusal is reported with its status to the operator.
- [What the service answers for a note that is not published is not verified] -> A 404 shows "Note not found" and a 401 or 403 shows "The note is not public"; both are honest, and the output line of the adapter carries the status.
- [A failed read writes two lines: the detail of the adapter and the reason of the message feature] -> Accepted; the operator needs the detail and the user the reason.
- [The output of the adapter names the identifier of a note it could not read] -> The identifier is what the user typed into a Telegram chat; no content of a note is written.
- [A note is read afresh for every query that carries its complete address] -> A complete address is queried once or twice per mention, because the identifier has a fixed length and the result disappears when the user types past it; the message feature asks Telegram not to cache the answer.
- [Deployment] -> One name, `notex`, among the enabled extensions; no setting. The README states it.
