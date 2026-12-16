---
id: decision-14
title: Cut a document at the rich message limit and say so
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

One rich message carries at most 32768 UTF-8 characters and 500 blocks. A document from a resource adapter may exceed either limit, while typed Markdown never does. The feature must settle what the chat receives for a document that is too long, and whether the user learns that something is missing.

## Decision

When the Markdown exceeds a limit, the message feature cuts it after the last paragraph that fits and appends a note that the text was cut and that names the source link. The cut never falls inside a code block. The limits applied leave room for the note. The number of blocks is an upper estimate from a scan of the lines (paragraph starts, list items, table rows), so the cut may come earlier than Telegram would require.

## Consequences

A long document arrives in part, with a link to the whole of it, and the user is never left without a result. A document of many short paragraphs may be cut earlier than necessary. A miscount that Telegram rejects at answer time is caught by the fallback result of the feature. Typed Markdown is never cut.

## Research

"Rich messages are subject to the following limits: Up to 32768 UTF-8 characters in the rich message text, including custom emoji alternative text and formula source. Up to 500 blocks, including nested blocks, list items, ordered list items, table rows, quotation blocks, and details blocks." Source: https://core.telegram.org/bots/api/rich-messages

## Alternatives

- Refuse and offer a result that says the document is too long for a rich message: exact and simple, but the user gets nothing of the document. Rejected.
- Split the document into parts, one result per part: the user gets everything, at the price of picking several results that arrive as separate messages out of order. Rejected: more complexity than this round needs; a later round may add it.
