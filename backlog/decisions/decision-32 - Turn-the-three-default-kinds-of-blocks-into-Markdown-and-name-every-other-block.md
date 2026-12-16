---
id: decision-32
title: >-
  Turn the three default kinds of blocks into Markdown and name every other
  block
date: '2026-12-16T22:54:00Z'
status: proposed
---
## Context

A note is a list of blocks whose kinds depend on the tools its author enabled: three default tools that every account has, `header`, `paragraph` and `list`, a catalogue of further tools, and any tool from any address. Decision-24 mapped fourteen kinds: the three default kinds and the kinds of the catalogue whose data shape the tool package settles, and named every other block. The owner limits the adapter for now to the three default kinds and wants every other block named. The public test note of the owner holds only the default kinds, and its list differs from the shape the tool package saves, so a mapping that rests on packages and not on real notes is a risk the owner does not take yet. This decision replaces decision-24.

## Decision

The adapter turns three kinds of blocks into Markdown: `paragraph` as a paragraph, `header` as a heading of its level, and `list` as an ordered or an unordered list, with a checklist and nested items where the block carries them. Every other block, of the catalogue, of a tool from outside the catalogue or raw HTML, becomes one placeholder line that says that a block is not shown, names the kind of the block and links to the note. A block is matched by its `type` alone.

## Consequences

A note written with the default tools arrives whole in the chat. A note with a code block, a table, an image or a file arrives with a line where the block is, and the reader opens the note for it; a developer note with code loses its code in the chat. The adapter needs one row per default kind and one rule for everything else, and a new kind needs no update: it is named. A later change adds a kind by extending the requirement, the mapping table and the fixtures, with the shape verified on a real note first.

## Research

Verified on 2026-12-16 without a login. `GET https://api.notex.so/note/pa70FsVja-`, the public test note of the owner, answers 200 with a JSON object of four members: `note` with `id`, `createdAt`, `updatedAt`, `creatorId` and `content.blocks`, `accessRights`, `tools` and `parents`. Each block is `{ type, data, id }`. The note holds eleven blocks of the three default kinds: `header` `{ level, text }` of levels 1 to 4, `paragraph` `{ text }` and `list` `{ style, items }` with the items as plain strings and no `meta` member. The inline markup on the note is `<b>`, `<i>`, `<code>`, `<mark>` and `<a href>` without attributes. The list differs from the package: `@editorjs/list` 2.0.2, the package the catalogue names and serves, saves items as objects with `content`, `meta` and `items`, and a `meta` member; that shape was not seen on a real note, and the adapter reads both. `GET https://api.notex.so/editor-tools/all` lists the default tools and the catalogue without a login. Sources: the answer of the test note, the catalogue, and the `save` of `@editorjs/list` 2.0.2 on https://cdn.jsdelivr.net/npm/@editorjs/list@2.0.2

## Alternatives

- The three default kinds and the kinds of the catalogue whose data shape the tool package settles (decision-24): fourteen kinds arrive, code, tables, checklists and images among them. Consequence: eleven mappings rest on tool packages and not on real notes, as the list of the test note shows that a package can differ from a note, and every new tool of NoteX asks for a row. Rejected by the owner for now.
- A generic rendering of an unknown kind from its text fields, such as a `text` or a `caption` field: more blocks arrive, but a field of the same name can mean something else in another tool, and the output is wrong without anyone noticing. Rejected.
- Leaving every other block out silently: the shortest document, but the reader does not know that a code block or an image is missing. Rejected in favour of the placeholder, which says what is missing.
