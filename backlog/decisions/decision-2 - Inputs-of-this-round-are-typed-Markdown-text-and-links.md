---
id: decision-2
title: Inputs of this round are typed Markdown text and links
date: '2026-12-16T21:25:00Z'
status: accepted
---
## Context

A Telegram user can give a bot many kinds of input: typed text, a link, a file, a forwarded message, a voice message. The base must know which inputs the message feature handles, so that its extension point covers them and no more, and the resource adapters know what they resolve. The owner fixes the inputs of this round.

## Decision

In this round the bot takes two inputs: the Markdown text a Telegram user types after the bot mention, and a link. Every other input is out of this round.

## Consequences

`inline-rich-md` handles typed Markdown and resolves links through resource adapters; `raw-md-adapter` and `notex-adapter` each resolve one kind of link. The base provides an extension point that serves both inputs and nothing else. A later round adds an input as a new extension without changing the base.

