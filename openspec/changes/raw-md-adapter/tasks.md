# Tasks

## 1. Adapter definition and link matcher

- [ ] 1.1 Create the adapter module and the extension definition `raw-md` that offers the adapter under `resource-adapter`, built for the one raw file host of the design; verify a unit test asserts the name and the offered service of the definition, and the host test of the base hands the service to a fixture extension.
- [ ] 1.2 Implement `claims`: the scheme, the host in the list and the last path segment with a Markdown extension in any letter case, with the query and the fragment ignored; verify a unit test per scenario of the requirement "Claims only a complete link to a raw Markdown file" asserts the answer, and a test asserts that the `http` scheme and a link with a query or a fragment are claimed.
- [ ] 1.3 Register `raw-md` in the list of known extensions and name it next to `rich-md` in the operator section of the README; verify the server starts against the fake Telegram with `TELEGRAM_RICH_MD_EXTENSIONS=rich-md,raw-md`, and an unknown name is refused as the base specifies.

## 2. Fake file host and fetcher

- [ ] 2.1 Build the fake file host with the scripted answers of the design, a nested path and a path with a query among them, and its record of requests, bytes served and closed requests; verify a unit test obtains each scripted answer through `fetch` and reads the record.
- [ ] 2.2 Implement the checks of `read` after the answer: a 404 to the reason not found, any other status outside 2xx and a final host outside the list to unavailable, a declared type outside `text/` to not text, a NUL byte to not text, no text to empty, a network error to not reached; verify a unit test per scenario of the requirement "Names the kind of problem when a file cannot be read" asserts the exact reason, a test asserts that no reason carries a status code or an address, and a test asserts that the redirect within the host, the nested path and the path with a query deliver the file.
- [ ] 2.3 Implement the bounded read and the abort: chunks kept up to the bound and cut at it, the rest of the body cancelled, the signal rejecting the read; verify a unit test with the 1 MiB file asserts that the fake served no more than the bound and one chunk and that the text is delivered in part (scenario "File far larger than the limit"), and a test with the never-answering path aborts through the signal and finds the request closed (scenario "Host too slow" of the requirement "Stops reading when the bot stops waiting").

## 3. Document builder

- [ ] 3.1 Add `mdast-util-from-markdown` as a dependency; verify `bun install` succeeds and `bun run typecheck` passes with a fixture that imports `fromMarkdown`.
- [ ] 3.2 Implement the location and resolution of link destinations: links, images, reference definitions and the `href` and `src` of HTML tags resolved against the final address from the end of the text backwards, in-document links and links with a scheme untouched; verify a unit test per scenario of the requirement "Returns links that work in the chat" and of the requirement "Returns the file as it is stored" asserts the exact output text.
- [ ] 3.3 Implement the title: the text of the first heading, else the last path segment of the final address, percent-decoded; verify a unit test per scenario of the requirement "Titles the result with the first heading or the file name" asserts the title.

## 4. Integration checks

- [ ] 4.1 Run a mention with a raw link through the message feature against the fake Telegram and the fake file host, with a fixture extension offering the adapter built for the fake host; verify an integration test asserts the recorded result for a text file (the title, the Markdown with absolute links), the result naming the reason for a missing file, the beginning and the note for a long file (scenario "File longer than a rich message"), and the output lines.
- [ ] 4.2 Run `bun run lint`, `bun run format` and `bun run typecheck` on the final tree; verify each passes.
- [ ] 4.3 Follow the README once with a test bot: mention the bot with a raw link to a Markdown file of a public repository in a folder at a branch, with the same link over `http://`, with a raw link to a missing file and with the web page link of a file; verify the chat receives the file as a rich message sent by the user with links that open the raw files, the reason for the missing file and no result for the web page link, and record the result in the implementation notes of the Backlog task.

## Workflow follow-up

- Archive the change in the `Finalize raw-md-adapter` task after the pull request stack merges.
