# Proposal

## Why

`inline-rich-md` delivers the message feature and settles what every resource adapter provides, but no adapter exists: a mention with a link yields no result. The first adapter turns the most common source of Markdown on the web into rich messages: a raw file of a repository, such as a README or a page of documentation, that a Telegram user links in any chat.

## What Changes

- The first resource adapter, as an extension: a Telegram user mentions the bot with a raw link to a Markdown file of a public GitHub repository, such as the link the Raw button of the file gives, and the chat receives the file as a rich message sent by that user.
- Which links it reads: a raw link whose path ends with a Markdown file name, on the raw file host of GitHub. It claims a link only once the file name is complete, so no result naming a problem appears while the user types. A link to the web page of a file, a raw link to a file of another kind, and a Markdown file name on any other host yield no result.
- What it returns: the file as it is stored, with every link and image reference that is relative to the file turned into an absolute link to the file it names, so that the links work in the chat; in-document links and links with a scheme of their own stay as written. The result is titled with the first heading of the file, or with its file name when the file holds no heading. A file longer than one rich message carries reaches the chat in part, with the note of the message feature.
- How it fails: a reason that names the kind of problem and nothing internal. The document is not found (also when the repository is private), is not text, is empty, is unavailable and to be tried later, or could not be reached.
- The operator enables the adapter by name together with the message feature; the run instructions name it.
- Not in this change: any other host than the raw file host of GitHub, links to web pages of files, files that are not Markdown, upload of media, any change to the message feature or to the resource adapter contract, and `notex-adapter`.

## Capabilities

### New Capabilities

- `raw-markdown-links`: what a Telegram user gets when the mention carries a link to a raw Markdown file: the file as a rich message with links that work in the chat and a title, no result for a link that is not a raw link to a Markdown file, and a reason naming the problem for a file that cannot be read.

### Modified Capabilities

None. The adapter implements `resource-adapters` as `inline-rich-md` adds it; no requirement of a planned capability changes.

## Impact

- New extension in the codebase of the base: the adapter, registered in the list of known extensions and enabled by the operator by name. It offers the service of the resource adapter contract and uses no update.
- New dependency: a Markdown parser that locates the links of a file by their position, so that only link destinations change and the rest of the file stays as stored (choice recorded in design.md).
- Tests: a fake file host answers scripted files and records what it served; an integration test runs a mention through the message feature against the fake Telegram of the base.
- Operator: one more name among the enabled extensions in the run instructions. The adapter has no setting.
- No change to the message feature, to the server core or to the extension host.
