# Tasks

## 1. Fake Telegram

- [ ] 1.1 Extend the fake Telegram so that `getMe` carries `supports_inline_queries` as the test script sets it; verify an integration test obtains `true` and `false` from two scripts through the facade of the base.
- [ ] 1.2 Extend the fake Telegram so that `getUpdates` returns scripted `inline_query` updates and `answerInlineQuery` records `inline_query_id`, `results` and `cache_time`, and answers an error when the script asks for a refusal; verify an integration test feeds one inline query update to a fixture extension, asserts the recorded call, and obtains the error from the facade when scripted.

## 2. Resource adapter contract

- [ ] 2.1 Define `MarkdownDocument`, `ResourceAdapter` and the service name `resource-adapter` as types in the contract module of the feature; verify `bun run typecheck` passes with a fixture adapter definition that offers the service under the name and the host test of the base hands it to another fixture extension.
- [ ] 2.2 Write the resource adapter contract and the steps to add an adapter in the developer section of the README; verify the documented steps add the fixture adapter of 2.1 and the test of 2.1 passes as written.

## 3. Rich message builder

- [ ] 3.1 Implement the media-to-links step of the builder for the Markdown image syntax (alternative text, caption, address as the link text) and the HTML tags `img`, `video`, `audio` and `tg-document`; verify unit tests assert the link text of every form and that code spans and fenced code blocks stay unchanged.
- [ ] 3.2 Implement the cut of the builder at 32 000 characters and at the block estimate, never inside a fenced code block, with the note that names the source; verify unit tests with a document of 40 000 characters, one of 600 short paragraphs, a limit inside a code block and a text within the limits assert the cut position, the note and its absence.
- [ ] 3.3 Implement the title of the builder (first heading, else first line, cut to one line); verify unit tests assert the heading text, the first plain line, the cut and the title of an empty text.

## 4. Link resolver

- [ ] 4.1 Implement the resolver's choice of the first enabled adapter that claims the link in list order; verify a unit test with two fixture adapters that claim the same link asserts that the first is asked to read and the second is not.
- [ ] 4.2 Implement the time bound of the resolver with the abort signal and the mapping of rejections to reasons; verify unit tests with a fixture that never settles assert the reason of the time after the bound, and a fixture that rejects with a reason asserts the reason passed through.

## 5. Message feature

- [ ] 5.1 Implement the definition `rich-md`: `start` asks Telegram for the bot and reports whether inline mode is on, with the BotFather command when it is off; `onUpdate` ignores an update without an inline query; verify integration tests assert the output line for each flag of the fake and that a `message` update causes no answer.
- [ ] 5.2 Implement the mention handler: empty text, one link, Markdown text; the article result with its id, title, description and rich message content; the answer with `cache_time` 0; verify unit tests with a recording facade assert the results of every scenario of the specs `inline-mentions` and `rich-md-from-links`.
- [ ] 5.3 Implement the second answer after a refusal by Telegram; verify a unit test whose facade rejects the first answer asserts a second answer with the result naming the description of Telegram.
- [ ] 5.4 Implement the output lines of the feature (answered, link not supported, adapter failed) with the UTC time prefix; verify an integration test asserts the lines for a Markdown mention, an unsupported link and a failing fixture adapter, and the check of the base finds no token in any line.
- [ ] 5.5 Register the feature in the list of known extensions and document the name `rich-md` and the `/setinline` step with its placeholder in the operator section of the README; verify an integration test starts the feature by its name from the settings, an unknown name is still refused as the base specifies, and each documented command runs as written.

## 6. Integration checks

- [ ] 6.1 Run `bun run lint`, `bun run format` and `bun run typecheck` on the final tree; verify each passes.
- [ ] 6.2 Follow the README once from a fresh clone with a test bot: switch inline mode on, mention the bot in a chat with Markdown text and with a link no adapter reads; verify the chat receives the rich message sent by the user with the bot credited, the unsupported link yields no result, and record the result in the implementation notes of the Backlog task. A link that an adapter reads is verified against the fake Telegram here and with a real adapter in `raw-md-adapter`.

## Workflow follow-up

- Archive the change in the `Finalize inline-rich-md` task after the pull request stack merges.
