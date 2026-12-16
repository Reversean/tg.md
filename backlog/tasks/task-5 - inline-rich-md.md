---
id: TASK-5
title: inline-rich-md
status: To Do
assignee: []
created_date: '2026-12-16T21:05:00Z'
updated_date: '2026-12-16T21:05:00Z'
labels: []
dependencies: []
references:
  - openspec/changes/inline-rich-md
type: feature
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tracking task for the OpenSpec change `inline-rich-md`.

In any chat, a user mentions the bot together with Markdown text or a link, and the chat receives a rich Markdown message sent by the user.

- Typed text: the Markdown the user types after the bot mention.
- Link: the bot finds out what the link points to. For a supported kind of content, it reads the content and turns it into a Markdown document.
- Resource adapters: the extensions that turn a link into a Markdown document. `inline-rich-md` settles what the message feature needs from every resource adapter.

`raw-md-adapter` and `notex-adapter` add the first resource adapters on top of this change. `inline-rich-md` starts after `telegram-bot-server`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 TASK-6
- [ ] #2 TASK-7
- [ ] #3 TASK-8
<!-- AC:END -->
