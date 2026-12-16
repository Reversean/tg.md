---
id: TASK-1
title: telegram-bot-server
status: To Do
assignee: []
created_date: '2026-12-16T21:04:00Z'
updated_date: '2026-12-16T21:04:00Z'
labels: []
dependencies: []
references:
  - openspec/changes/telegram-bot-server
type: feature
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tracking task for the OpenSpec change `telegram-bot-server`.

Telegram Rich MD is a Telegram bot that sends rich Markdown messages on behalf of the user. An operator runs a personal copy of the server. A developer extends the bot.

`telegram-bot-server` is the base: it settles what an operator and a developer get from the server before any message feature exists.

- Running a personal copy: an operator starts the server with own settings and keeps it running.
- Changing a personal copy: anyone may run the server, change it and share the changes within the license.
- Extending: a developer adds a new kind of behaviour as an extension, and an operator enables it. A resource adapter is one kind of extension.

The message feature and the resource adapters are separate changes: `inline-rich-md`, `raw-md-adapter` and `notex-adapter`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 TASK-2
- [ ] #2 TASK-3
- [ ] #3 TASK-4
<!-- AC:END -->
