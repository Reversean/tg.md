---
id: decision-16
title: Offer no result for an unsupported link and one naming the problem for an unreadable link
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

When a mention carries a link, three outcomes exist: a document, a link that no enabled adapter reads, and a link that an adapter claims but cannot deliver. The bot can tell the user something only through the results it offers, or through a button above the results that must open a Mini App or the private chat with the bot. The client sends a query for every change of the text, so a link arrives incomplete many times before it is complete.

## Decision

A link that no enabled resource adapter claims yields no result. A link that an adapter claims but cannot deliver yields exactly one result, titled with the problem; when the user picks it, the chat receives a short rich message naming the link and the problem. A mention without text yields no result. The server output names a link that no adapter reads, for the operator.

## Consequences

While the user types a link, the result list stays empty until an adapter claims the link. A user who mentions the bot with an unsupported link gets no explanation in the chat; the operator finds the link in the output. A problem result can be sent to the chat by a pick, which is harmless. An adapter that claims a link too early, before it is complete, produces problem results while the user types; that is the adapter's concern.

## Research

`InlineQueryResultsButton` requires exactly one of `web_app` and `start_parameter`, so a button cannot only show a text. "When the user sends an empty query, your bot could return some default or trending results." `answerInlineQuery` takes an empty list of results. Sources: https://core.telegram.org/bots/api/types/inlinequeryresultsbutton, https://core.telegram.org/bots/api/types/inlinequery, https://core.telegram.org/bots/api/methods/answerinlinequery

## Alternatives

- A result also for the unsupported link: the user learns that the kind of link is not supported, at the price of a result that appears and disappears on every keystroke of an incomplete link. Rejected.
- No result in every case: the calmest list, but the user cannot tell a broken link from an unsupported one. Rejected.
- A button above the results with the explanation: the button must open a Mini App or the private chat of the bot. Rejected.
