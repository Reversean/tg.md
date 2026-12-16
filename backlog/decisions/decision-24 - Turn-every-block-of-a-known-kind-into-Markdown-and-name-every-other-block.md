---
id: decision-24
title: Turn every block of a known kind into Markdown and name every other block
date: '2026-12-16T22:21:00Z'
status: superseded
---
## Context

A note is a list of blocks whose kinds depend on the tools its author enabled: three default tools, a catalogue of tools, and any tool from any address. The adapter can map the three default kinds, the kinds whose shape the catalogue settles, or guess a rendering for a kind it does not know.

## Decision

The adapter turns these block kinds into Markdown or into links: heading, paragraph, list with its checklist and nested items, code, quotation, table, warning, delimiter, image, attached file, link block and embedded content. Every other block becomes the placeholder line that names the kind of the block and links to the note. The kinds are the three default tools of NoteX and the tools of its catalogue whose data shape is settled by the package the catalogue names. Raw HTML is not rendered and becomes the placeholder, like a block of an unknown kind.

## Consequences

A note written with the default tools and with the common tools of the catalogue arrives whole in the chat, including its code, tables and checklists. A note with a tool from outside the catalogue, such as a diagram, arrives with a line where the diagram is, and the reader can open the note for it. The mapping rests on the data shapes of the tool packages and not on a real note; a kind whose shape differs in NoteX becomes a placeholder or a malformed block and is corrected in one row of the table.

## Research

`GET https://api.notex.so/editor-tools/all` answers without a login and names the default tools `header`, `paragraph` and `list` and the catalogue. The data shapes were read from the `save` of each package the catalogue names. Two facts differ from what the names suggest: `list` is version 2.0.2 of the package, whose items are objects with `content`, `meta` and `items` and whose style is `ordered`, `unordered` or `checklist`, so one tool covers the list, the checklist and the nested list; `code` 2.9.4 stores `{ code }` and no language, so a code block of a note carries no language to highlight. The catalogue carries user-added entries: three tools named `code`, three image tools under different names and three entries without a name. Sources: `https://api.notex.so/editor-tools/all` and the `save` of each package under `https://cdn.jsdelivr.net/npm/@editorjs/<name>@<version>`, read on 2026-12-16.

## Alternatives

- The three default kinds only, and the placeholder for everything else: the least work and fully covered by the known kinds, but a note with a code block or a table, which is what a developer writes in a note, arrives with holes. Rejected.
- A generic rendering of an unknown kind from its text fields, such as a `text` or a `caption` field: more blocks arrive, but a field of the same name can mean something else in another tool, and the output is wrong without anyone noticing. Rejected in favour of the placeholder, which says what is missing.
