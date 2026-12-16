# Tasks

## 1. Shape of a real note

- [ ] 1.1 Read a public note of the owner with one unauthenticated request to the note service and record the fields of the answer in the implementation notes of the Backlog task; verify the answer carries `note` with `content.blocks` of typed blocks, the inline markup and the attachment addresses as the platform facts of the design state, or report the difference to the owner before any fixture is written.
- [ ] 1.2 Read a note of the owner that is not published with the same request; record the status and the body in the implementation notes; verify the status is one that the failure mapping of the design covers, or report it to the owner.

## 2. Fake note service and fixtures

- [ ] 2.1 Implement the fake note service as an in-process HTTP server that answers `GET /note/<id>` from the script of a test with a note, a status with a body, a non-JSON body or no answer until the test ends it, and records the path, the method and the headers of every call; verify a unit test obtains each scripted answer through `fetch` of the runtime and reads the recorded headers.
- [ ] 2.2 Write the fixture notes from the data shapes of the design: one per row of the mapping table, one with every form of inline markup, one that mixes known kinds with an unknown kind and a raw HTML block, and one without content; verify a unit test loads every fixture and asserts the kind and the fields of each block.

## 3. Link matcher

- [ ] 3.1 Implement `noteIdOf` for the NoteX host, the `http` and `https` schemes and the note path with an identifier of exactly ten letters, digits, hyphens and underscores; verify unit tests assert the identifier for the address with `https`, with `http`, with a trailing slash and with a query, and no identifier for nine and eleven characters, a character outside the alphabet, the invitation path, another host and a subpath of a note.

## 4. Inline step

- [ ] 4.1 Implement the element handling of `inline` with the HTML rewriter of the runtime: the six tags kept without attributes, an `a` kept with a web, mail or phone address, a relative address resolved against the NoteX site, any other address dropped to its text, a line break tag turned into a line break, script-like and media elements removed and every other element unwrapped; verify unit tests assert the output for a paragraph with each tag, a relative link, a `mailto:` link, a script link, a fragment, a line break, a `span` and a script element.
- [ ] 4.2 Implement the text handler of `inline` and the set of escaped characters in one module, with the characters that begin a line escaped at the start of a block; verify unit tests assert the escaped output for every character of the set, for an entity and for a tag-like text.
- [ ] 4.3 Implement the plain mode of `inline`; verify a unit test asserts the plain text of the paragraph of 4.1.

## 5. Reader

- [ ] 5.1 Implement `fetchNote` with one request to the service address, the `Accept` header, no authorization header, the signal of the contract and the three shape checks; verify unit tests against the fake obtain the note from the scripted fixture, the failure "The note cannot be read" for a non-JSON body and for a body without blocks, and that no recorded call carries an authorization header.
- [ ] 5.2 Implement the failure mapping of the reader for 404, 401, 403, a network error, 5xx, any other status and the aborted signal; verify unit tests against the fake assert the reason of each, with a hanging answer aborted by the signal.
- [ ] 5.3 Implement the output line of a failed read with the UTC time prefix, naming the note and the status with the message of the service, or that the answer is not a note; verify a unit test asserts the line for a refusal and for an unusable answer and that neither carries content of a note.

## 6. Document

- [ ] 6.1 Implement the title of the document: the plain text of the first block on one line, cut to 50 characters, "Untitled" without text; verify unit tests assert the title of a heading, of a bold first block, of a long first block and of an empty first block.
- [ ] 6.2 Implement the rendering of heading, paragraph and the list styles ordered, unordered and checklist with nested items, and of `nestedList` and `checklist`; verify unit tests assert the Markdown of one fixture per kind, an ordered list that starts at 3, a checklist, a nested list, and that a block without content is left out.
- [ ] 6.3 Implement the rendering of code, quotation, table, warning and delimiter; verify unit tests assert the Markdown of each, a fence longer than the backticks inside the code, a table with and without a header row, and the placeholder for a table of more than 20 columns.
- [ ] 6.4 Implement the rendering of image, attached file, link block and embedded content, with a relative address resolved against the service address; verify unit tests assert the Markdown of each and the placeholder for an image without an address.
- [ ] 6.5 Implement the placeholder for every other kind and the failure "The note is empty"; verify unit tests assert the placeholder with its link to the note between two paragraphs for an unknown kind and for raw HTML, and the failure for the fixture without content.
- [ ] 6.6 Implement `toDocument` as the composition of the title and the blocks in their order, separated by one blank line, through the inline step; verify a unit test asserts the whole document of the mixed fixture, title and Markdown block by block.

## 7. Extension

- [ ] 7.1 Define the extension `notex` with the service under `resource-adapter`: `claims` over the link matcher, `read` over the reader and the document, no hook; verify `bun run typecheck` passes against the contract types of the message feature and a unit test obtains a document through `read` from the fake for a note address and no claim for another link.
- [ ] 7.2 Register the definition in the list of known extensions after the message feature and name `notex` with its sentence in the operator section of the README; verify an integration test starts the server core against the fake Telegram and the fake note service, enables `notex` by its name, feeds one inline query per scenario of the requirements "Reads links to public notes", "Names the problem when a note cannot be read" and "Reports a failed read to the operator", asserts the recorded answer and the output lines, and asserts no answer with `notex` not enabled.

## 8. Integration checks

- [ ] 8.1 Run `bun run lint`, `bun run format` and `bun run typecheck` on the final tree; verify each passes.
- [ ] 8.2 Follow the README once from a fresh clone with a test bot and the public note of the owner: mention the bot with the note address, with the address of a note that does not exist and with a note address while the adapter is not enabled; verify the chat receives the note sent by the user with the bot credited, that the inline formatting, the escaped characters and the media links render as written, that the missing note yields the result naming the problem and that the disabled adapter yields no result, and record the result and every character whose escape Telegram shows in the implementation notes of the Backlog task.

## Workflow follow-up

- Archive the change in the `Finalize notex-adapter` task after the pull request stack merges.
