---
id: TASK-2
title: Propose telegram-bot-server
status: In Progress
assignee: []
created_date: '2026-12-16T21:05:00Z'
updated_date: '2026-12-16T22:20:00Z'
labels: []
dependencies: []
references:
  - openspec/changes/telegram-bot-server
parent_task_id: TASK-1
type: docs
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Propose the OpenSpec change `telegram-bot-server`: proposal, specs, design and implementation plan, with the decisions of the change.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Proposal: openspec/changes/telegram-bot-server/proposal.md on spec/telegram-bot-server states why the base comes first, lists the new capabilities personal-server and extension-hosting, and excludes message behaviour and resource adapters; verify by reading the file and running openspec validate telegram-bot-server
- [ ] #2 Specs: specs/personal-server/spec.md and specs/extension-hosting/spec.md under the change hold 7 and 8 requirements, each with SHALL, an invariant or formal expression where a branch would be longer, and WHEN/THEN scenarios, without internal names; verify with openspec validate telegram-bot-server --strict and a read of both files
- [ ] #3 Design: design.md shows the system context (C4Context), the components (C4Component), the ordinary run and the delivery of an update (sequenceDiagram) and the lifecycle (stateDiagram-v2) as inline Mermaid, states the contract and check of each component, and links all ten decisions; verify by reading design.md and checking that each linked decision path exists
- [ ] #4 Tasks: tasks.md lists five stages in dependency order whose checkboxes each name a component and a check, and lands the tests and docs in the stage that owes them; verify by reading tasks.md against design.md
- [ ] #5 decision-1 Split the bot into four changes planned in order: backlog/decisions/decision-1 on the branch is accepted and names the four changes in order; verify with backlog decision list --plain
- [ ] #6 decision-2 Inputs of this round are typed Markdown text and links: decision-2 on the branch is accepted; verify with backlog decision list --plain
- [ ] #7 decision-3 A resource adapter is an extension: decision-3 on the branch is accepted; verify with backlog decision list --plain
- [ ] #8 decision-4 Specification conventions for every change: decision-4 exists with status proposed and becomes accepted, or is replaced by an accepted decision, before inline-rich-md is proposed; verify with backlog decision list --plain
- [ ] #9 decision-5 Implement the server in TypeScript on Bun: decision-5 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #10 decision-6 Access the Bot API through grammY: decision-6 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #11 decision-7 Receive updates by long polling: decision-7 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #12 decision-8 Register extensions in a static list and enable them by name: decision-8 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #13 decision-9 Take settings from environment variables: decision-9 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #14 decision-10 License the server under the MIT License: decision-10 exists with status proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #15 Spike TASK-17 Research extension loading: backlog/docs holds the research doc that compares the ways to add an extension to a personal copy in the planned stack, with a prototype of the most promising ways, and backlog/decisions holds the proposed decision on the way and on how an extension receives settings; verify with backlog doc list --plain and backlog decision list --plain
- [ ] #16 Revision after TASK-17: extension-hosting and personal-server follow the accepted decision on how extensions are loaded and configured, design.md and tasks.md follow, decision-8 is superseded, and openspec validate telegram-bot-server --strict passes; verify with openspec validate telegram-bot-server --strict and backlog decision list --plain
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Proposal of `telegram-bot-server` on branch `spec/telegram-bot-server`, worktree `worktrees/spec-telegram-bot-server`. Commits: proposal `07ad9f5`, specs `ddc8ece`, decisions `2ea1cf5`, design `b948000`, tasks `45d3752`. `openspec validate telegram-bot-server --strict` passes and `openspec status --change telegram-bot-server` shows 4/4 artifacts.

Artifacts: `proposal.md` (why the base comes first, new capabilities `personal-server` and `extension-hosting`); `specs/personal-server/spec.md` (7 requirements) and `specs/extension-hosting/spec.md` (8 requirements); `design.md` (C4 context and component diagrams, ordinary run and update delivery sequence diagrams, lifecycle state machine, component contracts and checks, ten decisions linked, risks); `tasks.md` (5 stages, 24 checkboxes); `backlog/decisions/decision-1` to `decision-10` on the branch.

---
Deviations:
- Context7 quota was exceeded; the tooling research (grammY, Mermaid, Bun, Biome) was done from the official documentation and web search instead.
- No merge request was opened and the task stays `In Progress`: the repository has no remote.
- The Mermaid diagrams follow the official syntax (c4.html, sequenceDiagram, stateDiagram) but were not rendered: no local renderer exists. The notation-discovery catalogue was left unchanged because the fit in the actual destination (GitLab) is unverified.
- No remote exists, so there were no updates of `main` or of the task branch to check before starting.

---
Open questions for the owner:
- `decision-10` (MIT) and `decision-4` to `decision-9` are proposed. Accept or replace them before implementation starts; `decision-4` is needed before `inline-rich-md` is proposed.

---
Verified platform facts (official Telegram Bot API documentation, 2026-12-16):
- Rich messages exist since Bot API 10.1 (2026-06-11); `InputRichMessageContent` is allowed as the content of an inline query result. The current version is 10.5 (2026-11-22), which added `setMySettings` and `BotFullInfo`. Source: https://core.telegram.org/bots/api-changelog
- `getMe` tests the token and returns `BotFullInfo`: `id`, `first_name`, optional `username`, `supports_inline_queries`. Sources: https://core.telegram.org/bots/api/methods/getme, https://core.telegram.org/bots/api/types/botfullinfo
- `getUpdates` and an outgoing webhook are mutually exclusive; `getUpdates` does not work while a webhook is set; `deleteWebhook` removes it. Source: https://core.telegram.org/bots/api#getting-updates
- An update is confirmed by the next `getUpdates` offset; the earliest 100 unconfirmed updates are returned; updates are kept 24 hours at most. Sources: https://core.telegram.org/bots/api/methods/getupdates, https://core.telegram.org/bots/faq#getting-updates
- `allowed_updates` empty means every update type except `chat_member`, `message_reaction` and `message_reaction_count`. Source: https://core.telegram.org/bots/api/methods/getupdates
- `InlineQuery.query` holds up to 256 characters; `answerInlineQuery` allows at most 50 results; inline mode is switched on per bot with `/setinline`. Sources: https://core.telegram.org/bots/api/types/inlinequery, https://core.telegram.org/bots/api/methods/answerinlinequery, https://core.telegram.org/bots/inline
- The token comes from BotFather `/newbot`; `/token` issues a new one. Source: https://core.telegram.org/bots/features#botfather
- Limits: one message per second per chat, 20 per minute per group, about 30 per second overall; flood control answers 429 with `retry_after`. Sources: https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this, https://core.telegram.org/bots/api/types/responseparameters

Library facts: grammY 1.48.0 advertises Bot API 10.5 in its README; `bot.start()` and `bot.stop()` were read in `src/bot.ts` (retries on network errors, 5xx and 429; rethrow on 401 and 409; `deleteWebhook` at start; `Bot.token` public).
<!-- SECTION:NOTES:END -->
