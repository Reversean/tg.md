---
id: decision-1
title: Split the bot into four changes planned in order
date: '2026-12-16T21:25:00Z'
status: accepted
---
## Context

The bot has to deliver a runnable base, a message feature and two resource adapters. Planned as one change, nothing is runnable until everything is planned, and the message feature is planned together with the server it runs on. The owner decides the split and the planning order.

## Decision

The bot is split into four changes, planned in this order:

1. `telegram-bot-server`: the runnable base. What an operator and a developer get before any message feature exists.
2. `inline-rich-md`: the message feature. It settles what the message feature needs from every resource adapter.
3. `raw-md-adapter`: a resource adapter for links to raw Markdown files.
4. `notex-adapter`: a resource adapter for links to public NoteX notes.

Each change is specified before the next one starts, and each later change builds on the earlier ones.

## Consequences

An operator gets a runnable server after the first change. The two adapter changes can rely on the resource adapter contract that `inline-rich-md` settles. Whatever a later change needs from the base is settled in the base as a generic guarantee to extensions; everything specific to messages belongs to the later change.

