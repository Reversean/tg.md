---
id: decision-23
title: Claim a link only when it carries a complete note identifier
date: '2026-12-16T22:21:00Z'
status: proposed
---
## Context

The client sends a query for every change of the text after the mention, so a note address arrives incomplete many times before it is complete. An adapter that claims an incomplete address produces the result naming a problem on every keystroke; an adapter that waits for a complete address keeps the result list calm. The address of a note carries an identifier of a fixed length; the address of an invitation carries a hash whose length the app does not fix.

## Decision

The adapter claims a link exactly when its host is `notex.so`, its scheme is `http` or `https`, and its path is the note path with an identifier of exactly ten letters, digits, hyphens or underscores, followed by nothing but one optional slash. A query or a fragment of the link is ignored. The adapter claims no invitation link and no link under another host, including a custom host name of a note.

## Consequences

The result appears when the identifier is complete and disappears when the user types past it, because the link has stopped being a note address. An invitation link yields no result, as every link that no enabled adapter reads. A note under a custom host name yields no result.

## Research

The app validates an identifier with `^[a-zA-Z0-9-_]{10}$` and routes `/note/:id` without a login; `/join/:hash` requires one. The service answers 400 to an identifier shorter or longer than ten characters and 404 to ten characters of any kind, so it checks the length only; the adapter follows the stricter rule of the app. `http://notex.so/note/<id>` answers 301 to the `https` address; `www.notex.so` serves nothing. Sources: the client code of the app, `https://notex.so/assets/index-853b94f3.js`; unauthenticated requests to `https://api.notex.so/note/<id>`, to `http://notex.so/note/<id>` and to `https://www.notex.so/note/<id>` on 2026-12-16.

## Alternatives

- Claim the note path with an identifier of any length and let the read fail: produces "Note not found" on every keystroke of an incomplete identifier. Rejected.
- Claim invitation links and name the problem, for instance that the link invites to a note and needs a login: helpful to the user, but the hash has no known length, so the result flickers while it is typed. Rejected; a later change may add it with a known length.
