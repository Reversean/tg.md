---
id: decision-27
title: Read a note with the means of the runtime and no new dependency
date: '2026-12-16T22:21:00Z'
status: proposed
---
## Context

The adapter fetches JSON, checks one answer shape and cleans inline HTML. Each step can be done with a library: a schema validator for the shape, and an HTML parser with a sanitizer for the markup, which must not be done with regular expressions; or with what the runtime provides.

## Decision

The adapter uses `fetch` of the runtime with the signal of the contract, `JSON.parse` with hand-written checks of the answer shape, and the HTML rewriter of Bun for the inline markup: element handlers keep the six tags, strip attributes and unwrap or remove the other elements, and a text handler escapes the text. No dependency is added.

## Consequences

One set of packages to install, as the base. The markup passes through a real HTML parser, so attributes with quotes, entities and malformed nesting from the contenteditable editor are handled. The adapter runs on Bun only, as the base does. The shape checks are three: the answer carries a note, the note carries blocks, and every block carries a kind.

## Research

Bun 1.4.5 documents `HTMLRewriter`, built on the HTML rewriter of Cloudflare: `on(selector, { element, text })` with `removeAttribute`, `remove`, `removeAndKeepContent` and `setInnerContent`; `transform` of a string is synchronous, and `replace` on a text chunk escapes the text it writes. Tried on 1.4.5 with the markup of a paragraph: attributes were stripped, a `span` was unwrapped, a `script` element was removed with its content, and a line break tag needs a handler of its own to become a line break. Source: https://bun.com/docs/runtime/html-rewriter

## Alternatives

- A schema library for the answer and a parser library with a sanitizer for the markup: two dependencies and their configuration for one answer shape and six tags. Rejected.
- Regular expressions over the markup: no dependency, but HTML is not a regular language, and the editor produces attributes with quotes and entities. Rejected.
