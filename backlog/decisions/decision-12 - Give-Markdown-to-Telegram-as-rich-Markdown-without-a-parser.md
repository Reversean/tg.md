---
id: decision-12
title: Give Markdown to Telegram as rich Markdown without a parser
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

A rich message takes its content as rich Markdown, as rich HTML or as a list of blocks. The message feature can parse the Markdown it is given into blocks before sending, or pass the Markdown through. Parsing adds a dependency and a second implementation of a dialect that Telegram defines and extends with every Bot API release; passing through supports exactly what Telegram supports. The two changes the feature needs on the text, media references and the cut at a limit, can be made on the text itself.

## Decision

The message feature passes the Markdown it is given in the `markdown` field of the rich message, unchanged apart from the two text changes of decision-13 and decision-14. It uses no Markdown parser and no conversion to HTML. A document from a resource adapter is Markdown in the same dialect.

## Consequences

Every construct of the rich Markdown of Telegram works on the day Telegram adds it, and nothing outside it does. A document that uses a construct Telegram does not support renders as Telegram renders it; the feature does not detect it. The title of a result comes from a scan of the lines, the first heading or the first line, not from a parse. An adapter that must produce Markdown from another format, such as a note read as JSON, uses whatever tool it likes; the feature stays without a parser.

## Research

`InputRichMessage` takes "exactly one of the fields html, markdown, or blocks". Rich Markdown "is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML"; the supported HTML tags are parsed inside it. Sources: https://core.telegram.org/bots/api/types/inputrichmessage, https://core.telegram.org/bots/api/rich-messages

## Alternatives

- Parse the Markdown into blocks and send `blocks`: full control over every block, which makes counting and cutting exact, at the price of a dependency and of a second implementation of a dialect that changed in every release from 10.1 to 10.5 (expandable quotations, documents, buttons, table options). Consequence: every Bot API release needs a release of the parser. Rejected.
- Convert the Markdown to rich HTML: the same pass-through with an escaping step and no gain. Rejected.
