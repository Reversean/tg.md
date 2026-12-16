---
id: decision-26
title: Fail with one of five short reasons and write the detail for the operator
date: '2026-12-16T22:21:00Z'
status: proposed
---
## Context

A read fails because the note does not exist, is not published, is empty, or because the service is unreachable, refuses, or answers something unexpected. The contract asks for a short reason without internal detail, which is all the user sees; the operator needs the detail to tell a wrong identifier from a change of the service.

## Decision

The adapter fails with one of five reasons: "Note not found" for a 404 answer, "The note is not public" for a 401 or a 403, "NoteX cannot be reached" when the service cannot be reached or answers with a failure of its own, "The note cannot be read" for any other answer, including one that is not a note, and "The note is empty" when no block carries content. A read aborted by the signal fails with "Reading the note took too long". For every failed read the adapter writes one line to stderr with the UTC time prefix, naming the note and the status or the fault, and no content of the note.

## Consequences

The user can tell a wrong identifier from an outage of NoteX and from a note its author has yet to publish. The operator sees the status behind a short reason; a failed read writes two lines, the one of the adapter with the detail and the one of the message feature with the reason. What the service answers for a note that is not published is not verified; the mapping covers both a 404 and a 401 or 403, and each is honest.

## Research

404 answers `{"message":"Note not found"}`; 400 answers `params/notePublicId must NOT have fewer than 10 characters`; a route that needs a login answers 401 "You must be authenticated to access this resource", and the client of the app maps 403 to "Access Denied". The message of a 400 names a parameter and a code of the service, which the contract forbids as internal detail. Sources: unauthenticated requests to `https://api.notex.so/note/abcdefghij`, to `https://api.notex.so/note/abc` and to `https://api.notex.so/user/editor-tools` on 2026-12-16, and the client code of the app, `https://notex.so/assets/index-853b94f3.js`, for the text of the 403.

## Alternatives

- Pass the message of the service through as the reason: right for "Note not found", wrong for a validation error, which names a parameter and a code. Rejected.
- One reason for every failure, such as "The note cannot be read": the simplest set, but the user cannot tell a typo from an outage or from a note that is not public. Rejected.
