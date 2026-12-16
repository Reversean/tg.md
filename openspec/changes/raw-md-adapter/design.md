# Design

## Context

### System impact

The change adds the first resource adapter to the server of `telegram-bot-server`, as an extension next to the message feature of `inline-rich-md`. The adapter reads a link that names a Markdown file, on any public host, and hands the document to the message feature, which offers it as a rich message. It decides by the address what it claims and by the answer of the host what it reads, and it keeps every request to public addresses. The server core, the update reception, the extension host, the message feature and the resource adapter contract stay as they are planned.

```mermaid
C4Context
    title Telegram Rich MD server with the raw Markdown adapter
    Person(user, "Telegram user", "Mentions the bot with a link to a Markdown document in any chat and picks a result.")
    Person(operator, "Operator", "Runs a personal copy, enables the message feature and the adapter.")
    Person(developer, "Developer", "Adds resource adapters.")
    System_Ext(telegram, "Telegram", "Bot API and BotFather. Delivers the queries and sends the message the user picks.")
    System_Ext(host, "Document host", "Any public host. Serves a Markdown document as it is stored, a web page, or an error.")
    System(server, "Telegram Rich MD server", "Runs as a bot, receives its updates, hosts the message feature and the resource adapters.")
    Rel(user, telegram, "Mentions the bot, picks a result")
    Rel(telegram, server, "Delivers the inline queries of the bot", "Bot API, long polling")
    Rel(server, telegram, "Answers with rich message results", "HTTPS")
    Rel(server, host, "Reads a claimed document from a public address", "HTTP and HTTPS")
    Rel(operator, server, "Provides settings, starts and stops")
    Rel(developer, server, "Adds resource adapters as source modules")
```

Before this change a mention with a link yields no result in every case. After it, a link that names a Markdown file yields the document as a rich message from every public host that serves it as text, a reason when the answer is something else or cannot be reached, and no result for any other link.

### Platform facts

Every obligation that depends on the hosts of the documents or on Telegram rests on these facts, verified on 2026-12-17. The Context of `inline-rich-md` records the facts of the message feature: the five seconds it waits, the cut at 32 000 characters and the forms of a result.

| Fact | Source |
| --- | --- |
| A `.md` file answers as `text/plain; charset=utf-8` on the raw file hosts `raw.githubusercontent.com`, `gitlab.com/<group>/<project>/-/raw/<rev>/<path>` and `codeberg.org/<owner>/<repo>/raw/branch/<rev>/<path>`, and as `text/markdown; charset=utf-8` on the package CDNs `cdn.jsdelivr.net` and `unpkg.com`. `text/markdown` is registered by IANA in RFC 7763. | https://raw.githubusercontent.com/grammyjs/grammY/main/README.md, https://gitlab.com/gitlab-org/gitlab/-/raw/master/README.md, https://codeberg.org/forgejo/forgejo/raw/branch/forgejo/README.md, https://cdn.jsdelivr.net/gh/grammyjs/grammY@main/README.md, https://unpkg.com/grammy@1.48.0/README.md, https://www.iana.org/assignments/media-types/text.csv |
| The web page that shows the same file answers `text/html`: `github.com/<owner>/<repo>/blob/<rev>/<path>`, `gitlab.com/<group>/<project>/-/blob/<rev>/<path>` and `codeberg.org/<owner>/<repo>/src/branch/<rev>/<path>`. `https://www.gnu.org/README.md` answers 403 with `text/html`. | direct requests |
| The default table of nginx holds no entry for Markdown and its default type is `application/octet-stream`; the Markdown entry of the table of Apache is commented out; Python and Bun type `.md` as `text/markdown`. | https://github.com/nginx/nginx/blob/master/conf/mime.types, https://github.com/nginx/nginx/blob/master/conf/nginx.conf, https://github.com/apache/httpd/blob/trunk/docs/conf/mime.types |
| On `raw.githubusercontent.com` a missing file or revision answers 404, `text/plain`, with the body "404: Not Found"; a private repository answers 404 to a request without credentials, as developers report; `HEAD` works as a revision; the query string and the fragment change nothing; `http://` redirects once to `https://` on the same host; an empty path segment redirects to the canonical path. | direct requests; https://stackoverflow.com/questions/61142919 |
| The raw file host of GitHub answers 429 to unauthenticated requests in bulk; no limit is published. "GitHub blocks files larger than 100 MiB." | https://github.com/orgs/community/discussions/157887, https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github |
| The file name extensions that mark Markdown for GitHub: `.md`, `.livemd`, `.markdown`, `.mdown`, `.mdwn`, `.mkd`, `.mkdn`, `.mkdown`, `.ronn`, `.scd`, `.workbook`. | https://github.com/github/linguist/blob/master/lib/linguist/languages.yml |
| Rich Markdown takes `[inline URL](https://t.me/)`; rich HTML takes `<a href="https://t.me/">inline URL</a>`, and "Supported rich message HTML tags are parsed as described in Rich HTML style" inside rich Markdown. | https://core.telegram.org/bots/api#rich-messages |
| `<a href="#chapter-1">in-document link</a>` and an empty `<a name="chapter-1"></a>`: a destination that starts with `#` leads inside the message. "Links mailto:..., tel:..., and tg://user?id=... are rendered as e-mail links, phone links, and inline mentions respectively. Other supported links are rendered as regular inline links." The page states no outcome for a destination without a scheme. | https://core.telegram.org/bots/api#rich-messages |
| "Telegram clients will display an alert to the user before opening an inline link ('Open this link?' together with the full URL)." | https://core.telegram.org/bots/api#rich-messages |
| "Media can be specified only as a separate block." "Media blocks support only HTTP and HTTPS URLs." "Media type is determined by the MIME type and the URL of the media." | https://core.telegram.org/bots/api#rich-messages |
| "Rich Markdown is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML." "Markdown isn't parsed inside block HTML tags other than <details>, <tg-collage> and <tg-slideshow>". | https://core.telegram.org/bots/api#rich-messages |
| Bun 1.4.5: `fetch` follows redirects by default; `redirect: "manual"` answers the 3xx itself with its `Location`; a body arrives in chunks that may exceed any bound by themselves; the body read of an aborted request throws `AbortError`; an unreachable host rejects with `TypeError`. | experiment, 2026-12-17 |
| Bun, "Connecting to a specific address": an address in the URL with the origin in the `Host` header and in `tls.serverName` makes Bun dial that address, send `Host`, use `serverName` for SNI and verify the certificate against it; `proxy: false` keeps the proxy of the environment out; redirects are followed by hand; "A name with several addresses has no fallback here. Try each address yourself."; `Host` is sent as given and needs the port when it is not the default. `lookup(host, { all: true })` and `BlockList` of `node:net` work, the latter also for a version 4 address mapped into version 6. | https://bun.com/docs/runtime/networking/fetch, experiment, 2026-12-17 |
| `mdast-util-from-markdown` 2.1.0 on Bun 1.4.5 reports `link`, `image`, `definition` and `html` nodes with their offsets in the source and the decoded destination; a code block and a code span yield no link node. | experiment, 2026-12-17; https://github.com/syntax-tree/mdast-util-from-markdown |

### Existing use case followed

The adapter builds on two components of the planned changes and on the hosts; each was followed from caller to result.

- Extension host: a definition offers a service under a name; `services(name)` returns the offered objects of the enabled extensions, collected before the first `start`, in the order of the list of known extensions. The adapter definition offers its object under `resource-adapter`.
- Link resolver of the message feature: the text of a mention is one link when it parses as an `http` or `https` address without whitespace inside, so a link of another scheme never reaches an adapter. The feature asks `claims(url)` of every enabled adapter in list order, takes the first that claims, and calls its `read(url, signal)` with a signal that aborts after 5 seconds. The message of a rejection becomes the reason of the result, unless the abort fired first, in which case the feature names the time. The feature answers with `cache_time` 0, so a complete link is read once per query. The description of a result is the link, and the link is the source in the cut note.
- The hosts: from a link to the bytes, on raw file hosts, on CDNs and on the web pages that show a file, through the types and the redirects recorded in the facts above.
- The runtime: the request to a resolved and checked address of the Bun documentation, followed from the name to the answer in the experiment.
- The parser: through the experiment recorded in the facts above.

## Goals / Non-Goals

**Goals:**

- Every scenario of `raw-markdown-links` is verified by an automated test against a fake document host, and the ordinary run against the fake Telegram of the base.
- A document from every public host that serves it as text reaches the chat with every link destination absolute and every byte outside a destination as stored.
- No request leaves the server for an address that is not public, whatever link a user types or whatever a host answers.
- The message feature, the contract and the base are not changed.

**Non-Goals:**

- Markdown documents under an address without a Markdown file name, documents on the network of the operator, and files that are not Markdown.
- A list or a setting of hosts, a proxy of the environment, rate limiting and caching of documents.
- HTML headings for the title, encodings other than UTF-8, and media upload.

## Ordinary run

The ordinary run follows the requirement "Reads a link to a Markdown document" from the mention to the rich message.

```mermaid
sequenceDiagram
    autonumber
    actor User as Telegram user
    participant Telegram
    participant Feature as Message feature
    participant Adapter as Raw Markdown adapter
    participant Host as Document host
    participant Facade as Bot API facade
    User->>Telegram: types @bot and one link to a Markdown file
    Telegram-->>Feature: inline query q carrying the link, through reception and host
    Feature->>Feature: classify the text: one link
    Feature->>Adapter: claims(url)
    Adapter-->>Feature: true, the path names a Markdown file
    Feature->>Adapter: read(url, signal)
    Adapter->>Adapter: resolve the host, every address public
    Adapter->>Host: request to the address, origin in Host and serverName
    Host-->>Adapter: 200, Markdown or plain text, the document
    Adapter->>Adapter: read up to the bound, decode as UTF-8
    Adapter->>Adapter: locate link destinations, resolve the relative ones
    Adapter->>Adapter: title: first heading, else the file name
    Adapter-->>Feature: title and markdown
    Feature->>Facade: answerInlineQuery(q.id, one result)
    Facade->>Telegram: method call as the bot
    Telegram-->>Facade: True
    Facade-->>Feature: True
    User->>Telegram: picks the result
    Telegram-->>User: the chat receives the document as a rich message sent by the user
```

### Lifecycle of a read

The lifecycle adds the address check, the redirects and the outcomes of a read to the ordinary run: the five reasons of a failure and the abort of the feature.

```mermaid
stateDiagram-v2
    state "Claimed" as Claimed
    state "Resolving the host" as Resolving
    state "Requesting an address" as Requesting
    state "Reading the body" as Reading
    state "Checking the text" as Checking
    state "Building the document" as Building
    state "Returned" as Returned
    state "Failed with a reason" as Failed
    state "Abandoned at the abort" as Abandoned
    [*] --> Claimed
    Claimed --> Resolving : read(url, signal)
    Resolving --> Failed : name does not resolve, an address is not public, or another scheme, reason not reached
    Resolving --> Requesting : every address public, dial the first
    Requesting --> Requesting : connection failed, dial the next address
    Requesting --> Failed : no address answered, reason not reached
    Requesting --> Failed : more than ten redirects, reason not reached
    Requesting --> Resolving : 3xx with a location, resolved and checked the same way
    Requesting --> Failed : 404, reason not found
    Requesting --> Failed : other status outside 2xx, reason unavailable
    Requesting --> Failed : 2xx with a type that is neither Markdown nor plain text, reason not Markdown
    Requesting --> Reading : 2xx with Markdown, plain text, no type or a binary stream
    Reading --> Reading : chunk kept while under the bound
    Reading --> Checking : body complete, or bound reached and the rest cancelled
    Checking --> Failed : NUL byte under no type or a binary stream, reason not Markdown
    Checking --> Failed : no text, reason empty
    Checking --> Building : text
    Building --> Returned : title and markdown
    Resolving --> Abandoned : signal aborts
    Requesting --> Abandoned : signal aborts
    Reading --> Abandoned : signal aborts
    Returned --> [*]
    Failed --> [*]
    Abandoned --> [*]
    note right of Resolving
        Every address is checked before a request.
        The address of the last request is the base for relative links.
    end note
    note right of Reading
        At most a fixed amount of the document is read.
    end note
```

## Components

```mermaid
C4Component
    title Components of the raw Markdown adapter in the server process
    Person(user, "Telegram user", "Mentions the bot with a link to a Markdown file and picks a result.")
    System_Ext(telegram, "Telegram Bot API", "Delivers inline queries, takes the answers and sends the message the user picks.")
    System_Ext(host, "Document host", "Any public host. Serves a Markdown document, a web page or an error, and may redirect.")
    Container_Boundary(process, "Telegram Rich MD server process") {
        Component(hosting, "Extension host", "Registry and dispatcher", "Hands out the services of the enabled extensions.")
        Component(feature, "Message feature", "Extension rich-md", "Takes the first adapter that claims the link and hands it the abort signal.")
        Component(matcher, "Link matcher", "Part of raw-md", "Tells whether a link names a Markdown file. No network.")
        Component(requester, "Requester", "Part of raw-md", "Resolves and checks addresses, follows redirects, checks the answer, reads up to a bound, stops at the abort.")
        Component(builder, "Document builder", "Part of raw-md", "Decodes the text, resolves relative link destinations, finds the title.")
    }
    Rel(hosting, feature, "start(host), onUpdate(update)")
    Rel(feature, hosting, "services(resource-adapter)")
    Rel(feature, matcher, "claims(url)")
    Rel(feature, requester, "read(url, signal)")
    Rel(requester, host, "HTTP and HTTPS to a checked address")
    Rel(requester, builder, "the bytes read and the address of the last request")
    Rel(user, telegram, "Mentions the bot, picks a result")
```

### Extension definition

The adapter is one extension of the base under the name `raw-md`. It offers the service of the resource adapter contract under `resource-adapter` and defines no hook: it uses no update, needs nothing at start and stops with the server. It writes one line of its own, to stderr, when it refuses an address; the message feature reports the unsupported link and the failed read.

The adapter is built with one function: its public-address check. The definition passes the check of this design; a test passes a check that accepts the address of its fake host, so that every test runs the real `claims`, the real resolution and the real `fetch`.

```ts
/** File name extensions that mark a Markdown file, as GitHub lists them. */
const MARKDOWN_EXTENSIONS: readonly string[] = [".md", ".livemd", ".markdown", ".mdown", ".mdwn", ".mkd", ".mkdn", ".mkdown", ".ronn", ".scd", ".workbook"];

/** The most the adapter reads of one document, in bytes. */
const READ_BOUND = 256 * 1024;

/** The most redirects the adapter follows. */
const MAX_REDIRECTS = 10;

/** The reasons of a failed read, as the user reads them. */
const REASONS = {
  notFound: "Document not found",
  notMarkdown: "Document is not Markdown",
  empty: "Document is empty",
  unavailable: "Document unavailable, try later",
  notReached: "Document could not be reached",
} as const;

/** Whether an IP address is public: false for every range that is not routable on the public internet. */
function isPublicAddress(address: string): boolean;

/** Builds the adapter with the given public-address check. */
function createRawMarkdownAdapter(isPublic: (address: string) => boolean = isPublicAddress): ResourceAdapter;
```

`ResourceAdapter` and `MarkdownDocument` come from the contract module of the message feature, which `inline-rich-md` documents in the developer section of the README of the base.

Check: a unit test asserts the name and the offered service of the definition; the host test of the base hands the service to a fixture extension.

### Link matcher

`claims(url)` makes no request and knows no host. It answers true when `url.protocol` is `http:` or `https:` and the last segment of `url.pathname`, percent-decoded, ends with one of the Markdown extensions in any letter case. The query and the fragment are not looked at.

Invariants: the predicate is a string comparison, so the feature may ask it for every query; it claims exactly the links of the invariant in the spec, on any host.

Check: unit tests cover every scenario of the requirement "Claims only a complete link that names a Markdown file".

### Public-address check

`isPublicAddress(address)` answers through a `BlockList` of `node:net` that holds the ranges which are not routable on the public internet. For version 4: the loopback `127.0.0.0/8`, the private `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, the shared `100.64.0.0/10`, the link-local `169.254.0.0/16` with the metadata address of clouds, the unspecified `0.0.0.0/8`, the multicast `224.0.0.0/4`, the reserved `240.0.0.0/4`, `192.0.0.0/24`, `192.0.2.0/24`, `198.18.0.0/15`, `198.51.100.0/24` and `203.0.113.0/24`. For version 6: `::/128`, `::1/128`, `fc00::/7`, `fe80::/10`, `ff00::/8`, `100::/64` and `2001:db8::/32`. A version 4 address mapped into version 6 is checked as version 4.

Check: a unit test passes literals of every range and public addresses of both versions, with a mapped private address among them, and asserts the answers.

### Requester

`read(url, signal)` runs the loop of the lifecycle for the link and, at most ten times, for the location of a redirect:

1. The scheme is `http:` or `https:`, else the read rejects with the reason not reached.
2. `lookup(hostname, { all: true })` resolves the name. A failure, or any address that the public-address check refuses, rejects with not reached, and the adapter writes the refused address to stderr.
3. For each address in turn: `fetch` to `scheme://<address>:<port><path>` with `Host: <hostname>[:<port>]`, `tls.serverName: <hostname>` for `https`, `proxy: false`, `redirect: "manual"` and the signal. A connection failure moves to the next address; when none answers, the read rejects with not reached.
4. A 3xx with a `Location` resolves it against the current link and starts the loop again with it; past ten redirects the read rejects with not reached. The location is followed whatever its path: the address test applied to the link the user gave, and the answer decides for the last.
5. A 404 rejects with not found; any other status outside 2xx rejects with unavailable.
6. A 2xx: the declared type decides. `text/markdown` and `text/plain` are read. No type, or `application/octet-stream`, is read as well, and the NUL check of the text decides. Any other type cancels the body without reading it and rejects with not Markdown.
7. The body is read chunk by chunk; the chunks are kept up to the bound and cut at it, the rest of the body is cancelled. The bytes are decoded as UTF-8: a NUL byte rejects with not Markdown; no text after trimming rejects with empty.

The address of the last request is the final address the builder resolves against. The signal reaches every resolution and every request; its abort rejects with its own error, and the feature has stopped waiting already.

Invariants: no request leaves for an address that did not pass the check, and the address dialed is the one checked; no more than the bound is read; the read ends at the abort; the body of a resource that is not a Markdown document is not read.

Check: unit tests against the fake document host, one per scenario of the requirements "Reads only what is a Markdown document", "Requests no address that is not public" and "Names the kind of problem when a document cannot be read"; a test with the large file asserts that the fake served no more than the bound and one chunk; a test with the never-answering path aborts through the signal and finds the request closed.

### Document builder

The builder takes the text and the address of the last request. It parses the text once with `fromMarkdown`. For every `link`, `image` and `definition` node whose `url` has no scheme and does not start with `#`, the destination text inside the node's source range is replaced by `new URL(url, finalAddress).href`; inside an `html` node, the values of `href` and `src` attributes are resolved the same way. Replacements run from the end of the text backwards, so that earlier offsets stay valid. The title is the text of the first `heading` node, else the last segment of the final address's path, percent-decoded.

Invariants: every byte outside a replaced destination equals the document as served; every destination left has a scheme or starts with `#`.

Check: unit tests with fixture documents cover every scenario of the requirements "Returns links that work in the chat" and "Titles the result with the first heading or the file name" and assert the exact output text.

### Fake document host

Two in-process HTTP servers on the loopback: the main one and a second one on another loopback address, which stands for an address that is not public. The main one answers by path: a document as `text/plain`; one as `text/markdown`; one with no type; one as `application/octet-stream`; a web page as `text/html` under a Markdown file name; an image as `image/png` under a Markdown file name; 404; 500; 429; an empty document; one with a NUL byte; one of 1 MiB; a redirect to the same host; a redirect to the second server; a redirect to `ftp://`; a path that redirects to itself; a path that never answers. Both record their requests, the bytes served per request and whether a request was closed before its answer was complete.

The tests build the adapter with a check that accepts the address of the main server and refuses the address of the second one.

### README

The operator section names `raw-md` among the extensions to enable, next to `rich-md`, and states that the server needs direct outbound HTTP and HTTPS: the adapter uses no proxy and requests public addresses only. The developer section is unchanged: the adapter follows the steps it documents for an adapter.

## Decisions

- [decision-18](<../../../backlog/decisions/decision-18 - Resolve-relative-links-against-the-address-of-the-document.md>) Resolve relative links against the address of the document
- [decision-19](<../../../backlog/decisions/decision-19 - Locate-link-destinations-with-a-Markdown-parse.md>) Locate link destinations with a Markdown parse
- [decision-20](<../../../backlog/decisions/decision-20 - Title-the-result-with-the-first-heading-else-the-file-name.md>) Title the result with the first heading, else the file name
- [decision-21](<../../../backlog/decisions/decision-21 - Deliver-a-long-file-in-part-and-read-it-no-further-than-a-bound.md>) Deliver a long file in part and read it no further than a bound
- [decision-29](<../../../backlog/decisions/decision-29 - Decide-by-the-address-and-by-the-answer-whether-a-link-is-read.md>) Decide by the address and by the answer whether a link is read
- [decision-30](<../../../backlog/decisions/decision-30 - Request-public-addresses-only-and-check-every-redirect.md>) Request public addresses only and check every redirect
- [decision-31](<../../../backlog/decisions/decision-31 - Fail-with-one-of-five-reasons-naming-a-document-that-is-not-Markdown.md>) Fail with one of five reasons, naming a document that is not Markdown

## Risks / Trade-offs

- [Telegram shows an alert before a link opens] -> Platform behaviour, the same for every bot. It applies to the resolved links to the files.
- [A resolved link to a Markdown file opens the raw file as plain text in a browser] -> The user can mention the bot with that link and read the file as a rich message. The web page view is out of this change.
- [A link to a web page that shows a Markdown file is requested once before it is refused] -> The page is a public page of the host the user chose; its body is not read and the user gets the reason that the document is not Markdown.
- [A Markdown document served under an address without a Markdown file name yields no result] -> The file name is the only signal that a typed link is complete; claiming without it would request every partial link while the user types (decision-29).
- [A name that resolves to several addresses may answer on none of them] -> The adapter tries each in turn; when none connects, the reason is that the document could not be reached.
- [An operator who reaches the web only through a proxy] -> The adapter uses no proxy, because a proxy would resolve the name instead of the adapter; every link then answers that the document could not be reached. The README states it.
- [A user can make the server request the same public link once per query] -> The adapter sends no credential and reads at most 256 KiB; a rate limit or a cache is out of this change.
- [A file in an encoding other than UTF-8] -> Decoded as UTF-8 with replacement characters. The raw file hosts declare UTF-8.
- [A file whose headings are HTML tags gets its file name as title] -> The spec names Markdown headings. README files with a centred banner are the case; the file name still tells what the user picks.
- [The five seconds of the feature cut a slow resolution or transfer] -> The adapter stops at the signal and closes its request; the user gets the result naming the time.
- [Links inside HTML block tags, where Telegram parses no Markdown] -> The adapter resolves `href` and `src` inside every HTML tag it locates, block or inline.
- [Deployment] -> The server needs direct outbound HTTP, HTTPS and name resolution to public hosts, and one more name in the settings: `TELEGRAM_RICH_MD_EXTENSIONS=rich-md,raw-md`. No credential.
