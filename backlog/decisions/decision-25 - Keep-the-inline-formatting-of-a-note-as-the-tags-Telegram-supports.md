---
id: decision-25
title: Keep the inline formatting of a note as the tags Telegram supports
date: '2026-12-16T22:21:00Z'
status: proposed
---
## Context

The text of a block is inline HTML: six kinds of tags from the inline tools of the editor, with attributes, entities and line breaks. The document must be rich Markdown of Telegram, which parses Markdown syntax and, inside it, the HTML tags of its rich HTML style. The adapter can keep the tags, convert them to Markdown syntax, or strip them.

## Decision

The adapter keeps `b`, `i`, `u`, `code`, `mark` and `a` as tags, removes every attribute but the address of a link, resolves a relative link against the NoteX site, drops the address of a link that is neither web, mail nor phone, turns a line break tag into a line break, removes script-like and media elements with their content, unwraps every other element, and escapes the text between the tags so that Telegram parses no Markdown and no tag from it.

## Consequences

Every inline format a note can carry renders in Telegram, because the six tags are part of what Telegram supports. A reader of the Markdown source sees HTML in a paragraph rather than Markdown syntax; the source is what Telegram receives, not what a person edits. Text with Markdown characters stays as written as far as Telegram honours backslash escapes, which the integration checks verify with a test bot.

## Research

The inline tools produce exactly these tags: `<b>`, `<i>` and `<a href target rel>` in the core of the editor 2.31.7; `<code class="inline-code">`, `<mark class="cdx-marker">` and `<u class="cdx-underline">` in the packages of the catalogue. Telegram: "Rich Markdown is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML. Supported rich message HTML tags are parsed as described in Rich HTML style", and the rich HTML style lists `b`, `i`, `u`, `code`, `mark` and `a` with an address among its tags. Sources: `https://cdn.jsdelivr.net/npm/@editorjs/editorjs@2.31.7/dist/editorjs.umd.js`, the packages `@editorjs/inline-code@1.5.2`, `@editorjs/marker@1.4.0` and `@editorjs/underline@1.2.1` under `https://cdn.jsdelivr.net/npm/@editorjs/`, and https://core.telegram.org/bots/api#rich-message-formatting-options.

## Alternatives

- Convert the tags to Markdown syntax, such as `**` for bold and `==` for marked text: adjacent and nested markers are ambiguous, underline has no Markdown syntax and stays a tag anyway, and the text still needs escaping. Rejected.
- Strip every tag and deliver plain text: the simplest path, at the price of losing bold, links and inline code in every note. Rejected.
