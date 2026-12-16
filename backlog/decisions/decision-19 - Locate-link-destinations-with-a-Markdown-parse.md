---
id: decision-19
title: Locate link destinations with a Markdown parse
date: '2026-12-16T22:13:00Z'
status: proposed
---
## Context

Link destinations have to be found in the file exactly: link syntax appears in prose, in code blocks, in code spans, in HTML tags and in reference definitions. A missed destination leaves a relative link in the chat; a false hit changes code the user sees. Decision-12 keeps the message feature without a parser and leaves the tool to an adapter.

## Decision

The adapter parses the file once with `mdast-util-from-markdown` and locates links, images, reference definitions and HTML tags by their offsets in the text. It replaces only the destination text of the relative ones; every other byte of the file stays as stored. The same parse yields the first heading for the title. HTML tags are searched for `href` and `src` attributes inside the located HTML nodes only.

## Consequences

One new dependency of pure JavaScript, with the micromark dependency tree under it. A construct the parser does not know is left as it is, so the dialect question of decision-12 stays with Telegram. The parse reports the offsets of the whole construct and the decoded destination, not the offsets of the destination text, so the destination is found by a short scan inside the construct. The parser is the CommonMark one without the GitHub extensions: a table is read as a paragraph and its links are still found.

## Research

Experiment on 2026-12-17 with Bun 1.4.5 and `mdast-util-from-markdown` 2.1.0, the current version on npm, on a document holding an inline link with a title, an absolute link, an in-document link, a `mailto:` link, an image, a fenced code block with link syntax, a code span with link syntax, a reference definition, `a` and `img` tags and a table row: the parse reports a `link`, `image`, `definition` or `html` node for each with offsets into the source and the decoded `url`; the code block and the code span yield no link node; the in-document link is reported with the url `#title`, which is why in-document links are excluded from the resolution. Sources: https://github.com/syntax-tree/mdast-util-from-markdown, https://npmjs.com/package/mdast-util-from-markdown

## Alternatives

- Regular expressions over the text, with a line scan that skips fenced code blocks and code spans: no dependency; the scan has to reimplement the destination grammar (angle brackets, balanced parentheses, titles, reference definitions) and the fence rules (indentation, tilde fences, closing fences with trailing text); a mistake changes code or misses a link. Rejected.
- Regenerating the whole document from the parse tree: loses the text as stored, because a serializer applies its own escaping and emphasis characters. Rejected.
