# Proposal

## Why

`inline-rich-md` delivers the message feature and settles what every resource adapter provides, but no adapter exists: a mention with a link yields no result. The first adapter turns the most common source of Markdown on the web into rich messages: a Markdown document behind a link, such as a README or a page of documentation of a repository, that a Telegram user links in any chat.

## What Changes

- The first resource adapter, as an extension: a Telegram user mentions the bot with a link to a Markdown document on any public host, such as the raw link of a file in a repository, and the chat receives the document as a rich message sent by that user.
- Which links it reads, decided by the address and by the answer: the adapter claims a link once its path ends with a Markdown file name, on any host, so no result naming a problem appears while the user types. It then requests the document and reads it only when the answer is Markdown, plain text, or text under no particular type. A link to a file of another kind yields no result. A link to a web page that shows a file, such as the page of a repository that renders it, is requested once and refused with a reason.
- The safety of a personal copy, since any Telegram user can make the server request a link: the adapter requests public addresses only, resolves every name itself and checks every redirect, and tells the user the same as for a host that cannot be reached.
- What it returns: the document as it is stored, with every link and image reference that is relative to the document turned into an absolute link to the file it names, so that the links work in the chat; in-document links and links with a scheme of their own stay as written. The result is titled with the first heading of the document, or with its file name when there is none. A document longer than one rich message carries reaches the chat in part, with the note of the message feature.
- How it fails: a reason that names the kind of problem and nothing internal. The document is not found (also when it is private), is not Markdown, is empty, is unavailable and to be tried later, or could not be reached.
- The operator enables it by name together with the message feature; the run instructions name it.
- Not in this change: Markdown documents served under an address without a Markdown file name, documents on the network of the operator, files that are not Markdown, upload of media, any change to the message feature or to the resource adapter contract, and `notex-adapter`.

## Capabilities

### New Capabilities

- `raw-markdown-links`: what a Telegram user gets when the mention carries a link that names a Markdown file on a public host: the document as a rich message with links that work in the chat and a title, no result for a link that names no Markdown file, a reason naming the problem for a document that is not Markdown or cannot be read, and no request to an address that is not public.

### Modified Capabilities

None. The adapter implements `resource-adapters` as `inline-rich-md` adds it; no requirement of a planned capability changes.

## Impact

- New extension in the codebase of the base: the adapter, registered in the list of known extensions and enabled by the operator by name. It offers the service of the resource adapter contract and uses no update.
- New dependency: a Markdown parser that locates the links of a document by their position, so that only link destinations change and the rest of the document stays as stored (choice recorded in design.md).
- Tests: a fake document host on the loopback of the machine answers scripted documents and records what it served; the adapter under test is told that the loopback is public. An integration test runs a mention through the message feature against the fake Telegram of the base.
- Operator: one more name among the enabled extensions in the run instructions. The adapter has no setting. The server needs direct outbound HTTP and HTTPS to public hosts; the adapter uses no proxy.
- No change to the message feature, to the server core or to the extension host.
