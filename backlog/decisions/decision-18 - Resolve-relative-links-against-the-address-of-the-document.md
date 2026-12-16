---
id: decision-18
title: Resolve relative links against the address of the document
date: '2026-12-16T22:13:00Z'
status: proposed
---
## Context

A Markdown file of a repository links to its neighbours by relative paths: other documents, images, anchors. The contract requires absolute links and the message feature rewrites none. A relative link in a rich message has no documented outcome on the Telegram page, and a link that opens nothing is a visible defect in the chat.

## Decision

The adapter resolves every link destination that has no scheme of its own and does not start with `#` against the final address of the document on the raw file host, and leaves every other destination as written. The final address is the one the host gives after its redirects.

## Consequences

A link to another Markdown file of the repository points to its raw file, and a mention of the bot with that link delivers that file: a documentation tree can be read from the chat one file at a time. An image reference points to the raw image, which the message feature turns into a link. A relative link opens a raw file as plain text in a browser, not the rendered web page. In-document links lead inside the message; links with a scheme keep their address.

## Research

The rich messages page of Bot API 10.5 documents `[inline URL](https://t.me/)`, `<a href="#chapter-1">in-document link</a>` with its anchor, and "Other supported links are rendered as regular inline links"; it states no outcome for a destination without a scheme. No bot was run for this proposal, so the outcome of a relative link was not observed. Source: https://core.telegram.org/bots/api#rich-messages

## Alternatives

- Resolve against the web page view of the file: a click opens the rendered page. Consequence: the adapter needs the address scheme of the web page of every host it reads, and images need another mapping than documents. Rejected for the first adapter.
- No resolution: nothing to build. Consequence: the chat gets relative links with an undocumented outcome, and the contract is not met. Rejected.
