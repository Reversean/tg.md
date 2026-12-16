---
id: TASK-6
title: Propose inline-rich-md
status: Review
assignee: []
created_date: '2026-12-16T21:05:00Z'
updated_date: '2026-12-16T23:01:00Z'
labels: []
dependencies:
  - TASK-2
references:
  - openspec/changes/inline-rich-md
  - worktrees/spec-inline-rich-md
  - https://github.com/Reversean/tg.md/pull/2
parent_task_id: TASK-5
type: docs
ordinal: 6000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Propose the OpenSpec change `inline-rich-md`: proposal, specs, design and implementation plan, with the decisions of the change.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Proposal: openspec/changes/inline-rich-md/proposal.md on spec/inline-rich-md states why the message feature comes after the base, lists the new capabilities inline-mentions, markdown-to-rich-message, rich-md-from-links and resource-adapters, and excludes concrete adapters, media upload and bot-sent messages; verify by reading the file and running openspec validate inline-rich-md
- [ ] #2 Specs: specs/inline-mentions/spec.md, specs/markdown-to-rich-message/spec.md, specs/rich-md-from-links/spec.md and specs/resource-adapters/spec.md under the change hold 6, 4, 4 and 5 requirements, each with SHALL, an invariant or formal expression where a branch would be longer, and WHEN/THEN scenarios, without internal names; verify with openspec validate inline-rich-md --strict and a read of the four files
- [ ] #3 Design: design.md shows the system context (C4Context), the components (C4Component), the ordinary run for typed Markdown and for a link (sequenceDiagram) and the lifecycle of a mention (stateDiagram-v2) as inline Mermaid, states the platform facts with sources and the contract and check of each component, and links decision-11 to decision-16; verify by reading design.md and checking that each linked decision path exists
- [ ] #4 Tasks: tasks.md lists six stages in dependency order whose checkboxes each name a component and a check, and lands the tests and docs in the stage that owes them; verify by reading tasks.md against design.md
- [ ] #5 decision-11 Answer a mention as an inline query result: decision-11 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #6 decision-12 Give Markdown to Telegram as rich Markdown without a parser: decision-12 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #7 decision-13 Turn media references into links: decision-13 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #8 decision-14 Cut a document at the rich message limit and say so: decision-14 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #9 decision-15 Shape the resource adapter contract as claims and read: decision-15 on the branch is proposed and becomes accepted, or is replaced, before raw-md-adapter is planned; verify with backlog decision list --plain
- [ ] #10 decision-16 Offer no result for an unsupported link and one naming the problem for an unreadable link: decision-16 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [x] #11 Typed Markdown of at most 256 characters after a mention: the owner confirms that the limit suits this round, or names a second input for longer text as a new decision; verify the recorded answer under Open questions in the implementation notes of TASK-6
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Proposal of `inline-rich-md` on branch `spec/inline-rich-md`, worktree `worktrees/spec-inline-rich-md`. Commits: proposal `e27cd14`, specs `f06f10e`, decisions `ac52414`, design `c9f0dbd`, tasks `e7efdd7`. `openspec validate inline-rich-md --strict` passes and `openspec status --change inline-rich-md` shows 4/4 artifacts.

Artifacts: `proposal.md` (why the message feature comes after the base, four new capabilities, exclusions); `specs/inline-mentions/spec.md` (6 requirements), `specs/markdown-to-rich-message/spec.md` (4), `specs/rich-md-from-links/spec.md` (4), `specs/resource-adapters/spec.md` (5); `design.md` (C4 context and component diagrams, sequence diagrams for typed Markdown and for a link, state machine of a mention, platform facts with sources, component contracts and checks, six decisions linked, risks); `tasks.md` (6 stages, 16 checkboxes); `backlog/decisions/decision-11` to `decision-16` on the branch, all proposed.

---
Deviations:
- No remote exists, so no pull request was opened and the task stays `In Progress`.
- `personal-server` is not modified: no main spec exists before `telegram-bot-server` is archived, and `openspec validate` rejects a delta against a capability that is not in `openspec/specs/`. The BotFather step for inline mode and the extension name land in the README through tasks 5.5 and 2.2 of this change; no requirement of the base changes.
- The Mermaid diagrams follow the official syntax and the conventions of decision-4 but were not rendered: no local renderer exists. The notation-discovery catalogue was left unchanged because the fit in the actual destination is unverified.
- The link `https://core.telegram.org/bots/api/types/inputrichmessagecontent` named in the Context of `telegram-bot-server` answered 404 on 2026-12-17; the same path with the `.md` suffix serves the page. The base change was left untouched; this change names the working URL.
- How Telegram treats a media address inside an inline result was not verified by experiment: no bot was run for this proposal. decision-13 rests on the documented sentence "Only previously uploaded files may be used in the message" and is robust either way.

---
Open questions for the owner:
- decision-11 to decision-16 are proposed. Accept or replace them before implementation starts; decision-15 is needed before `raw-md-adapter` is planned.
- Typed Markdown after a mention is at most 256 characters (platform limit of an inline query). Confirm that this suits this round, or name a second input for longer text (for example a command in the private chat with the bot, which sends the message as the bot) as a new decision.
- decision-4 (specification conventions) remains proposed and this change follows it; accept it, as TASK-2 #8 requires, before approving this change.

---
Verified platform facts (official Telegram Bot API documentation, 2026-12-17):
- A user calls a bot by typing its `@username` in the message field of any chat; the bot receives an `inline_query` update; "as soon as the user selects one [result], it is sent to the relevant chat". Inline mode is switched on with `/setinline` in BotFather or with `setMySettings` (10.5); without it the bot receives no inline update. Sources: https://core.telegram.org/bots/features#inline-requests, https://core.telegram.org/bots/inline, https://core.telegram.org/bots/api/methods/setmysettings
- "Messages sent with the help of your bot will show its username next to the sender's name"; `Message.via_bot` is the bot through which the message was sent. Sources: https://core.telegram.org/bots/inline#spreading-virally, https://core.telegram.org/bots/api/types/message
- `InlineQuery.query` holds up to 256 characters; `chat_type` is optional; an empty query is allowed. Source: https://core.telegram.org/bots/api/types/inlinequery
- `answerInlineQuery` allows at most 50 results; `cache_time` defaults to 300 seconds; `next_offset` is at most 64 bytes; `InlineQueryResultsButton` must carry exactly one of `web_app` and `start_parameter`. Sources: https://core.telegram.org/bots/api/methods/answerinlinequery, https://core.telegram.org/bots/api/types/inlinequeryresultsbutton
- `InlineQueryResultArticle`: `id` of 1-64 bytes, required `title` and `input_message_content`, optional `description`; all URLs in results are public. Sources: https://core.telegram.org/bots/api/types/inlinequeryresultarticle, https://core.telegram.org/bots/api/types/inlinequeryresult
- `InputMessageContent` admits `InputRichMessageContent` since Bot API 10.1 (2026-06-11), in results of inline, guest and Web App queries; its `rich_message` is an `InputRichMessage` and "only previously uploaded files may be used in the message". Sources: https://core.telegram.org/bots/api-changelog, https://core.telegram.org/bots/api/types/inputmessagecontent, https://core.telegram.org/bots/api/types/inputrichmessagecontent
- `InputRichMessage` takes exactly one of `html`, `markdown`, `blocks`, plus `media` (files referenced by `tg://photo?id=` and the like), `is_rtl`, `skip_entity_detection`. Source: https://core.telegram.org/bots/api/types/inputrichmessage
- Rich message limits: 32768 UTF-8 characters (including custom emoji alternative text and formula source), 500 blocks (including nested blocks, list items, table rows, quotation and details blocks), 16 nesting levels, 50 media attachments, 20 table columns. Rich Markdown follows GitHub Flavored Markdown where possible and accepts supported HTML tags; media only as a separate block with HTTP and HTTPS URLs; plain URLs and the like are detected automatically; clients show an alert before opening an inline link. Source: https://core.telegram.org/bots/api/rich-messages
- `getMe` returns `BotFullInfo` with `supports_inline_queries` and `inline_query_placeholder`. Source: https://core.telegram.org/bots/api/types/botfullinfo
- Privacy mode: a bot receives in a group only commands meant for it, general commands when it was the last bot to write, messages sent via it and replies to its messages; a message that merely mentions the bot is not delivered. Sources: https://core.telegram.org/bots/faq#what-messages-will-my-bot-get, https://core.telegram.org/bots/features#privacy-mode
- `ChosenInlineResult` updates need inline feedback switched on. Source: https://core.telegram.org/bots/api/types/choseninlineresult
- Current Bot API version 10.5 (2026-11-22). Source: https://core.telegram.org/bots/api-changelog

Library facts: grammY 1.48.0 (`src/context.ts`) exposes the filter query `inline_query`, `ctx.inlineQuery` and `ctx.answerInlineQuery(results, other, signal)`, which calls `api.answerInlineQuery(ctx.inlineQuery.id, ...)`; `@grammyjs/types` 5.2.0 (`inline.ts`, `rich.ts`) carries `InlineQueryResultArticle`, `InputRichMessageContent` with `rich_message: InputRichMessage<never>`, and `InputRichMessage` with `markdown`, `html`, `blocks`, `media`. Sources: https://github.com/grammyjs/grammY/blob/main/src/context.ts, https://github.com/grammyjs/types/blob/main/inline.ts, https://github.com/grammyjs/types/blob/main/rich.ts

---
Answer of the owner, 2026-12-17, to the open question on typed Markdown: the limit of 256 characters is a limit of Telegram on inline queries and suits this round; no second input for longer text is planned in this round. The rich message that reaches the chat keeps the platform limit of 32768 characters and 500 blocks, which decision-14 handles.
<!-- SECTION:NOTES:END -->
