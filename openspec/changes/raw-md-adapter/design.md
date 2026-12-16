# Design

## Context

### System impact

The change adds the first resource adapter to the server of `telegram-bot-server`, as an extension next to the message feature of `inline-rich-md`. The adapter reads a raw link to a Markdown file of a GitHub repository and hands the file to the message feature, which offers it as a rich message. The server core, the update reception, the extension host, the message feature and the resource adapter contract stay as they are planned.

```mermaid
C4Context
    title Telegram Rich MD server with the raw Markdown adapter
    Person(user, "Telegram user", "Mentions the bot with a raw link to a Markdown file in any chat and picks a result.")
    Person(operator, "Operator", "Runs a personal copy, enables the message feature and the adapter.")
    Person(developer, "Developer", "Adds resource adapters.")
    System_Ext(telegram, "Telegram", "Bot API and BotFather. Delivers the queries and sends the message the user picks.")
    System_Ext(host, "Raw file host", "GitHub raw. Serves a file of a repository as it is stored.")
    System(server, "Telegram Rich MD server", "Runs as a bot, receives its updates, hosts the message feature and the resource adapters.")
    Rel(user, telegram, "Mentions the bot, picks a result")
    Rel(telegram, server, "Delivers the inline queries of the bot", "Bot API, long polling")
    Rel(server, telegram, "Answers with rich message results", "HTTPS")
    Rel(server, host, "Reads a claimed file", "HTTPS")
    Rel(operator, server, "Provides settings, starts and stops")
    Rel(developer, server, "Adds resource adapters as source modules")
```

Before this change a mention with a link yields no result in every case. After it, a raw link to a Markdown file yields the file as a rich message; any other link still yields no result.

### Platform facts

Every obligation that depends on the host of the file or on Telegram rests on these facts, verified on 2026-12-17. The Context of `inline-rich-md` records the facts of the message feature: the five seconds it waits, the cut at 32 000 characters and the forms of a result.

| Fact | Source |
| --- | --- |
| The raw file host of GitHub, `raw.githubusercontent.com`, answers a `.md` file with 200 and `text/plain; charset=utf-8`, with `content-length` and `accept-ranges: bytes`; it caches for 300 seconds. | https://raw.githubusercontent.com/grammyjs/grammY/main/README.md |
| A missing file or revision answers 404, `text/plain`, with the body "404: Not Found". A private repository answers 404 to a request without credentials, as developers report. | direct requests; https://stackoverflow.com/questions/61142919 |
| `HEAD` works as a revision; the query string and the fragment of a raw link change nothing. | direct requests |
| `http://` redirects once to `https://` on the same host; an empty path segment redirects to the canonical path. `github.com/<owner>/<repo>/raw/<ref>/<path>` redirects once to the raw host, `blob/<ref>/<path>?raw=true` twice; the blob page without it is `text/html`. | direct requests |
| A file without an extension answers `text/plain`; an image answers `image/png`. "GitHub blocks files larger than 100 MiB." | direct requests; https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github |
| The host answers 429 to unauthenticated requests in bulk; no limit is published. | https://github.com/orgs/community/discussions/157887 |
| The file name extensions that mark Markdown for GitHub: `.md`, `.livemd`, `.markdown`, `.mdown`, `.mdwn`, `.mkd`, `.mkdn`, `.mkdown`, `.ronn`, `.scd`, `.workbook`. | https://github.com/github/linguist/blob/master/lib/linguist/languages.yml |
| Rich Markdown takes `[inline URL](https://t.me/)`; rich HTML takes `<a href="https://t.me/">inline URL</a>`, and "Supported rich message HTML tags are parsed as described in Rich HTML style" inside rich Markdown. | https://core.telegram.org/bots/api#rich-messages |
| `<a href="#chapter-1">in-document link</a>` and an empty `<a name="chapter-1"></a>`: a destination that starts with `#` leads inside the message. "Links mailto:..., tel:..., and tg://user?id=... are rendered as e-mail links, phone links, and inline mentions respectively. Other supported links are rendered as regular inline links." The page states no outcome for a destination without a scheme. | https://core.telegram.org/bots/api#rich-messages |
| "Telegram clients will display an alert to the user before opening an inline link ('Open this link?' together with the full URL)." | https://core.telegram.org/bots/api#rich-messages |
| "Media can be specified only as a separate block." "Media blocks support only HTTP and HTTPS URLs." "Media type is determined by the MIME type and the URL of the media." | https://core.telegram.org/bots/api#rich-messages |
| "Rich Markdown is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML." "Markdown isn't parsed inside block HTML tags other than <details>, <tg-collage> and <tg-slideshow>". | https://core.telegram.org/bots/api#rich-messages |
| Bun 1.4.5: `fetch` follows redirects by default and reports the final address in `response.url`; `redirect: "manual"` answers the 3xx itself; a body arrives in chunks that may exceed any bound by themselves; the body read of an aborted request throws `AbortError`; an unreachable host rejects with `TypeError`. | experiment, 2026-12-17 |
| `mdast-util-from-markdown` 2.1.0 on Bun 1.4.5 reports `link`, `image`, `definition` and `html` nodes with their offsets in the source and the decoded destination; a code block and a code span yield no link node. | experiment, 2026-12-17; https://github.com/syntax-tree/mdast-util-from-markdown |

### Existing use case followed

The adapter builds on two components of the planned changes and on the host; each was followed from caller to result.

- Extension host: a definition offers a service under a name; `services(name)` returns the offered objects of the enabled extensions, collected before the first `start`, in the order of the list of known extensions. The adapter definition offers its object under `resource-adapter`.
- Link resolver of the message feature: the text of a mention is one link when it parses as an `http` or `https` address without whitespace inside. The feature asks `claims(url)` of every enabled adapter in list order, takes the first that claims, and calls its `read(url, signal)` with a signal that aborts after 5 seconds. The message of a rejection becomes the reason of the result, unless the abort fired first, in which case the feature names the time. The feature answers with `cache_time` 0, so a complete link is read once per query. The description of a result is the link, and the link is the source in the cut note.
- Raw file host: from a raw link to the bytes, through the redirects and the status answers recorded in the facts above.
- The parser and the runtime `fetch`: through the two experiments recorded in the facts above.

## Goals / Non-Goals

**Goals:**

- Every scenario of `raw-markdown-links` is verified by an automated test against a fake file host, and the ordinary run against the fake Telegram of the base.
- A file from a raw link reaches the chat with every link destination absolute and every byte outside a destination as stored.
- The message feature, the contract and the base are not changed.

**Non-Goals:**

- Any other raw file host, links to web pages of files, and files that are not Markdown.
- Settings of the adapter, credentials for private repositories, and caching of files.
- HTML headings for the title, encodings other than UTF-8, and media upload.

## Ordinary run

The ordinary run follows the requirement "Reads a raw link to a Markdown file" from the mention to the rich message.

```mermaid
sequenceDiagram
    autonumber
    actor User as Telegram user
    participant Telegram
    participant Feature as Message feature
    participant Adapter as Raw Markdown adapter
    participant Host as Raw file host
    participant Facade as Bot API facade
    User->>Telegram: types @bot and one raw link to a Markdown file
    Telegram-->>Feature: inline query q carrying the link, through reception and host
    Feature->>Feature: classify the text: one link
    Feature->>Adapter: claims(url)
    Adapter-->>Feature: true
    Feature->>Adapter: read(url, signal)
    Adapter->>Host: request the file, redirects followed
    Host-->>Adapter: 200, text type, the file
    Adapter->>Adapter: read up to the bound, decode as UTF-8
    Adapter->>Adapter: locate link destinations, resolve the relative ones
    Adapter->>Adapter: title: first heading, else the file name
    Adapter-->>Feature: title and markdown
    Feature->>Facade: answerInlineQuery(q.id, one result)
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: True
    Facade-->>Feature: True
    User->>Telegram: picks the result
    Telegram-->>User: the chat receives the file as a rich message sent by the user
```

### Lifecycle of a read

The lifecycle adds the outcomes of a read to the ordinary run: the five reasons of a failure and the abort of the feature.

```mermaid
stateDiagram-v2
    state "Claimed" as Claimed
    state "Fetching" as Fetching
    state "Reading the body" as Reading
    state "Checking the text" as Checking
    state "Building the document" as Building
    state "Returned" as Returned
    state "Failed with a reason" as Failed
    state "Abandoned at the abort" as Abandoned
    [*] --> Claimed
    Claimed --> Fetching : read(url, signal)
    Fetching --> Fetching : redirect, followed, final host checked
    Fetching --> Failed : 404, reason not found
    Fetching --> Failed : other status, or final host not in the list, reason unavailable
    Fetching --> Failed : network error, reason not reached
    Fetching --> Failed : 200 with a type other than text, reason not text
    Fetching --> Reading : 200 with a text type
    Reading --> Reading : chunk kept while under the bound
    Reading --> Checking : body complete, or bound reached and the rest cancelled
    Checking --> Failed : NUL byte, reason not text
    Checking --> Failed : no text, reason empty
    Checking --> Building : text
    Building --> Returned : title and markdown
    Fetching --> Abandoned : signal aborts
    Reading --> Abandoned : signal aborts
    Returned --> [*]
    Failed --> [*]
    Abandoned --> [*]
    note right of Reading
        At most a fixed amount of the file is read.
        The final address is the base for relative links.
    end note
```

## Components

```mermaid
C4Component
    title Components of the raw Markdown adapter in the server process
    Person(user, "Telegram user", "Mentions the bot with a raw link and picks a result.")
    System_Ext(telegram, "Telegram Bot API", "Delivers inline queries, takes the answers and sends the message the user picks.")
    System_Ext(host, "Raw file host", "GitHub raw. Serves a file as it is stored and redirects to the canonical address.")
    Container_Boundary(process, "Telegram Rich MD server process") {
        Component(hosting, "Extension host", "Registry and dispatcher", "Hands out the services of the enabled extensions.")
        Component(feature, "Message feature", "Extension rich-md", "Takes the first adapter that claims the link and hands it the abort signal.")
        Component(matcher, "Link matcher", "Part of raw-md", "Tells whether a link is a raw link to a Markdown file. No network.")
        Component(fetcher, "Fetcher", "Part of raw-md", "Requests the file, checks the answer, reads up to a bound, stops at the abort.")
        Component(builder, "Document builder", "Part of raw-md", "Decodes the text, resolves relative link destinations, finds the title.")
    }
    Rel(hosting, feature, "start(host), onUpdate(update)")
    Rel(feature, hosting, "services(resource-adapter)")
    Rel(feature, matcher, "claims(url)")
    Rel(feature, fetcher, "read(url, signal)")
    Rel(fetcher, host, "HTTPS, redirects followed")
    Rel(fetcher, builder, "the bytes read and the final address")
    Rel(user, telegram, "Mentions the bot, picks a result")
```

### Extension definition

The adapter is one extension of the base under the name `raw-md`. It offers the service of the resource adapter contract under `resource-adapter` and defines no hook: it uses no update, needs nothing at start and stops with the server. It writes no output line; the message feature reports the unsupported link and the failed read.

The adapter is built for a list of raw file hosts. The definition passes the one host of this change; a test passes the name of its fake host, so that every test runs the real `claims` and the real `fetch`.

```ts
/** The raw file hosts the adapter reads. */
const HOSTS: readonly string[] = ["raw.githubusercontent.com"];

/** File name extensions that mark a Markdown file, as GitHub lists them. */
const MARKDOWN_EXTENSIONS: readonly string[] = [".md", ".livemd", ".markdown", ".mdown", ".mdwn", ".mkd", ".mkdn", ".mkdown", ".ronn", ".scd", ".workbook"];

/** The most the adapter reads of one file, in bytes. */
const READ_BOUND = 256 * 1024;

/** The reasons of a failed read, as the user reads them. */
const REASONS = {
  notFound: "Document not found",
  notText: "Document is not text",
  empty: "Document is empty",
  unavailable: "Document unavailable, try later",
  notReached: "Document could not be reached",
} as const;

/** Builds the adapter for the given raw file hosts. */
function createRawMarkdownAdapter(hosts: readonly string[] = HOSTS): ResourceAdapter;
```

`ResourceAdapter` and `MarkdownDocument` come from the contract module of the message feature, which `inline-rich-md` documents in the developer section of the README of the base.

Check: a unit test asserts the name and the offered service of the definition; the host test of the base hands the service to a fixture extension.

### Link matcher

`claims(url)` makes no request. It answers true when `url.protocol` is `http:` or `https:`, `url.hostname` is in the host list, and the last segment of `url.pathname`, percent-decoded, ends with one of the Markdown extensions in any letter case. The query and the fragment are not looked at.

Invariants: the predicate is a string comparison, so the feature may ask it for every query; it claims exactly the links of the invariant in the spec.

Check: unit tests cover every scenario of the requirement "Claims only a complete link to a raw Markdown file".

### Fetcher

`read(url, signal)` requests the file with `fetch(url, { signal })`; redirects are followed. After the answer, in this order: a 404 rejects with the reason not found; any other status outside 2xx, or a final address whose host is not in the list, rejects with unavailable; a declared type outside `text/` rejects with not text. A network error rejects with not reached. The body is then read chunk by chunk; the chunks are kept up to the bound and cut at it, the rest of the body is cancelled. The bytes are decoded as UTF-8: a NUL byte rejects with not text; no text after trimming rejects with empty. The abort of the signal rejects with its own error; the feature has stopped waiting already.

Invariants: no request goes to a host outside the list, whatever the link or the redirects; no more than the bound is read; the read ends at the abort.

Check: unit tests against the fake file host, one per scenario of the requirement "Names the kind of problem when a file cannot be read"; a test with the large file asserts that the fake served no more than the bound and one chunk; a test with the never-answering path aborts through the signal and finds the request closed.

### Document builder

The builder takes the text and the final address of the file. It parses the text once with `fromMarkdown`. For every `link`, `image` and `definition` node whose `url` has no scheme and does not start with `#`, the destination text inside the node's source range is replaced by `new URL(url, finalAddress).href`; inside an `html` node, the values of `href` and `src` attributes are resolved the same way. Replacements run from the end of the text backwards, so that earlier offsets stay valid. The title is the text of the first `heading` node, else the last segment of the final address's path, percent-decoded.

Invariants: every byte outside a replaced destination equals the file; every destination left has a scheme or starts with `#`.

Check: unit tests with fixture files cover every scenario of the requirements "Returns links that work in the chat" and "Titles the result with the first heading or the file name" and assert the exact output text.

### Fake file host

An in-process HTTP server with scripted answers by path: a text file; 404; 500; 429; a text file declared as `image/png`; an empty file; a file with a NUL byte; a file of 1 MiB; a redirect to the same host; a redirect to another host; a path that never answers. It records the requests, the bytes served per request and whether a request was closed before its answer was complete.

### README

The operator section names `raw-md` among the extensions to enable, next to `rich-md`. The developer section is unchanged: the adapter follows the steps it documents for an adapter.

## Decisions

- [decision-17](<../../../backlog/decisions/decision-17 - Claim-raw-links-by-file-host-and-file-name.md>) Claim raw links by file host and file name
- [decision-18](<../../../backlog/decisions/decision-18 - Resolve-relative-links-against-the-address-of-the-document.md>) Resolve relative links against the address of the document
- [decision-19](<../../../backlog/decisions/decision-19 - Locate-link-destinations-with-a-Markdown-parse.md>) Locate link destinations with a Markdown parse
- [decision-20](<../../../backlog/decisions/decision-20 - Title-the-result-with-the-first-heading-else-the-file-name.md>) Title the result with the first heading, else the file name
- [decision-21](<../../../backlog/decisions/decision-21 - Deliver-a-long-file-in-part-and-read-it-no-further-than-a-bound.md>) Deliver a long file in part and read it no further than a bound
- [decision-22](<../../../backlog/decisions/decision-22 - Name-the-kind-of-problem-not-the-detail.md>) Name the kind of problem, not the detail

## Risks / Trade-offs

- [Telegram shows an alert before a link opens] -> Platform behaviour, the same for every bot. It applies to the resolved links to raw files.
- [A resolved link to a Markdown file opens the raw file as plain text in a browser] -> The user can mention the bot with that link and read the file as a rich message. The web page view is out of this change.
- [A file whose headings are HTML tags gets its file name as title] -> The spec names Markdown headings. README files with a centred banner are the case; the file name still tells what the user picks.
- [The feature reads a complete link once per query, and the client sends a query for every change of the text] -> The raw host caches for 300 seconds and answers a small file quickly; a personal copy makes few requests. A 429 from the host becomes the reason to try later.
- [The five seconds of the feature cut a slow transfer] -> The adapter stops at the signal and closes its request; the user gets the result naming the time.
- [A file in an encoding other than UTF-8] -> Decoded as UTF-8 with replacement characters. The raw file host declares UTF-8.
- [Links inside HTML block tags, where Telegram parses no Markdown] -> The adapter resolves `href` and `src` inside every HTML tag it locates, block or inline.
- [Deployment] -> The server needs outbound HTTPS to the raw file host and one more name in the settings: `TELEGRAM_RICH_MD_EXTENSIONS=rich-md,raw-md`. No credential.
