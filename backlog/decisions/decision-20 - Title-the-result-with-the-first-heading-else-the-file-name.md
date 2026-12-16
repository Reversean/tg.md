---
id: decision-20
title: Title the result with the first heading, else the file name
date: '2026-12-16T22:13:00Z'
status: proposed
---
## Context

The contract requires a title; it names the result the user picks from the list, next to the link as its description. The message feature titles typed Markdown with its first heading, else its first line. A raw file has a file name as a second candidate, and its first line is often a badge reference or an HTML banner rather than text.

## Decision

The adapter titles the document with the text of the first Markdown heading of the file, wherever it stands in the file; when the file holds none, with the file name of the link as the host names it, percent-decoded, with its extension.

## Consequences

Typed Markdown and a raw file with a heading are titled alike. A file without a Markdown heading shows a file name such as `README.md`, which tells the user what they pick. A file whose headings are HTML tags, as README files with a centred banner have, shows its file name.

## Alternatives

- The file name always: predictable and known before the read. Consequence: the title says nothing about the content. Rejected.
- The first line of the file, as the feature does for typed Markdown. Consequence: a badge reference or an HTML banner becomes a title of link syntax. Rejected.
- The first line of text after skipping badges and banners. Consequence: a heuristic that grows with every file that does not fit. Rejected.
