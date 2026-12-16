---
id: decision-28
title: Title the result with the text of the first block as NoteX does
date: '2026-12-16T22:21:00Z'
status: proposed
---
## Context

A note has no title field: its first block is the title, whatever its kind, and it may be empty. The list of notes of NoteX names a note by a rule the app applies to the same data.

## Decision

The adapter titles the document with the plain text of the first block on one line, cut to 50 characters, and with "Untitled" when the first block carries no text. The first block stays in the document as every other block.

## Consequences

The result is titled as the note is titled in NoteX, so a reader finds it again. A note whose first block is a long paragraph is titled with its beginning.

## Research

The app names a note in its list by the text of its first block, with `&nbsp;` replaced by a space, cut to 50 characters, and "Untitled" when empty. Source: the client code of the app, `https://notex.so/assets/index-853b94f3.js`.

## Alternatives

- The first heading of any level, else the first line, which is the rule of the message feature for typed Markdown. Consequence: a note whose first block is a paragraph is titled by another rule than NoteX uses. Rejected in favour of the rule of the app.
