# Tasks

## 1. Scaffold

- [ ] 1.1 Create the Bun package with `package.json` (scripts `start`, `test`, `lint`, `format`, `typecheck`), `tsconfig.json` in strict mode and `biome.json`; verify `bun install` succeeds and `bun run lint`, `bun run typecheck` and `bun test` pass on the empty project.
- [ ] 1.2 Add the MIT `LICENSE` file and name the license in the package metadata; verify the file holds the MIT text and `package.json` carries `"license": "MIT"`.
- [ ] 1.3 Add `.gitignore` entries for `.env` and `node_modules` and deliver `.env.example` with both settings variables; verify `git check-ignore .env` succeeds and `.env.example` names `TELEGRAM_BOT_TOKEN` and `TELEGRAM_RICH_MD_EXTENSIONS`.
- [ ] 1.4 Add grammY as a dependency; verify `bun install` succeeds and `bun run typecheck` passes with a fixture that imports `RawApi` and `Update` from `grammy/types`.

## 2. Settings and output

- [ ] 2.1 Implement the settings loader that reads `TELEGRAM_BOT_TOKEN` and `TELEGRAM_RICH_MD_EXTENSIONS` from the environment with the defaults of the design; verify a unit test obtains the token and the parsed names from a given environment, and no extension from an empty one.
- [ ] 2.2 Implement the validation of the settings (missing or empty token; blank name; unknown name; name carried by two known extensions) that stops at the first fault and names it; verify a unit test per fault asserts the reported name.
- [ ] 2.3 Implement the output with the UTC time prefix and the token redaction on stdout and stderr; verify a unit test writes lines containing a fake token and asserts the placeholder in every line.

## 3. Extension host

- [ ] 3.1 Define the `Extension` and `Host` contracts as types; verify `bun run typecheck` passes with a fixture definition that implements the contract and a fixture host that satisfies it.
- [ ] 3.2 Implement the list of known extensions as one module with a static array (empty in this change) and the duplicate-name check; verify a unit test with two fixture definitions of the same name asserts the reported name.
- [ ] 3.3 Implement the start of the host: services collected, enabled extensions started in the order of the list with the host handed over; verify a unit test with two fixture extensions asserts the order of the `start` calls and that `services(name)` returns the services of both before the first `start`.
- [ ] 3.4 Implement the delivery of the host: every update to every started extension in the order of the list, a failure reported with the name of the extension and the update still delivered to the others; verify a unit test with a failing fixture asserts the order of the `onUpdate` calls and the report.
- [ ] 3.5 Implement the stop of the host: started extensions told to stop in reverse order, no `onUpdate` after `stop`, a failure of `stop` reported and the stop continued; verify a unit test asserts the order of the `stop` calls and the report of the failing fixture.
- [ ] 3.6 Write the developer section of the README with the extension contract and the steps to add an extension; verify the documented steps add a fixture extension that passes the test of 3.3.

## 4. Server core and update reception

- [ ] 4.1 Implement the Bot API facade as a plain object over the raw methods of the grammY client; verify a unit test searches everything the facade and the host hand to a fixture extension for the token and finds nothing.
- [ ] 4.2 Implement the fake Telegram as an in-process HTTP server that answers `getMe`, `deleteWebhook` and `getUpdates` with scripted responses and records the calls; verify a unit test asserts the recorded sequence of one `getMe` and one `getUpdates` call.
- [ ] 4.3 Implement the bot creation with the overridable Bot API address and the `bot.catch` handler that reports a failure and keeps the server running; verify an integration test whose fake fails one `getUpdates` call and then returns an update asserts the report and the delivered update.
- [ ] 4.4 Implement the start: validate the settings, confirm the token, report the bot and the enabled extensions, start the extensions; verify integration tests assert the report with the username from the fake, the report without a username when the fake omits it, the exit with a failure status when the fake rejects the token or an extension fails to start, and no call to the fake when the settings are invalid.
- [ ] 4.5 Implement the reception report and the delivery: every update reported by kind and passed to the host; verify an integration test with a fake that returns a `message` update and an `inline_query` update asserts both reports and the two `onUpdate` calls of a fixture extension in that order.
- [ ] 4.6 Implement the failure policy: retry while the fake is unreachable or answers 5xx, at start and while running; exit with a failure status when the fake answers 401 or 409; verify integration tests assert the run that follows the recovery of the fake and the exit status for each of the two codes.
- [ ] 4.7 Implement the stop on `SIGINT` and `SIGTERM`: polling stops, the update being delivered is finished, the started extensions are told to stop, exit with a success status; verify an integration test sends the signal and asserts the order of the `stop` calls and the exit status.
- [ ] 4.8 Implement the assertion that the token appears in no line of the output; verify it runs in every integration test with a token known to the test.
- [ ] 4.9 Write the operator section of the README (what the machine needs, BotFather and the token, the settings, start, stop, running as a service, the removed webhook and the second copy); verify each command in the section runs as written from the repository root.

## 5. Integration checks

- [ ] 5.1 Run `bun run lint`, `bun run format` and `bun run typecheck` on the final tree; verify each passes.
- [ ] 5.2 Follow the README once from a fresh clone to a running copy and to a stopped copy, with a test bot token kept outside the repository; verify the reported username and the success status and record the result in the implementation notes of the Backlog task.

## Workflow follow-up

- Archive the change in the `Finalize telegram-bot-server` task after the merge request stack merges.
