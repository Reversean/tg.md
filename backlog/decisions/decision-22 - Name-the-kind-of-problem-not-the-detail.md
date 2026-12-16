---
id: decision-22
title: Name the kind of problem, not the detail
date: '2026-12-16T22:13:00Z'
status: superseded
---
## Context

The contract requires a short reason that a Telegram user understands and that names no internal detail (decision-15). A raw link fails in ways that call for different acts: check the link, check the access, wait, or check the network of the server. One reason for every failure tells the user nothing; the message of a library tells too much.

## Decision

The adapter fails with one of five fixed reasons, chosen by the outcome of the read: "Document not found" when the host answers 404, which covers a missing file, a missing revision and a private repository; "Document is not text" when the declared type is not text or the content holds a NUL byte; "Document is empty" when the file holds no text; "Document unavailable, try later" when the host refuses or fails in any other way, or redirects to a host outside the list; "Document could not be reached" when the host cannot be reached from the server. A read the feature stops waiting for rejects with the abort, and the feature names the time itself.

## Consequences

The user tells a wrong link from a temporary problem. A private file and a missing file read alike, as the host answers both the same way. No status code, no error page and no library message reaches the chat. The reasons are English, as every text the bot offers.

## Research

Direct requests to the raw file host on 2026-12-17: a missing file and a missing revision answer 404 with the body "404: Not Found". Community reports describe 429 answers to unauthenticated requests in bulk, with no published limit, and 404 answers for files of private repositories. Bun 1.4.5 rejects a request to an unreachable host with `TypeError` and throws `AbortError` from the body read of an aborted request. Sources: https://github.com/orgs/community/discussions/157887, https://stackoverflow.com/questions/61142919

## Alternatives

- One reason for every failure: one text to maintain and no choice to make. Consequence: the user cannot tell a typo from an outage. Rejected.
- The status code or the message of the error as the reason: precise for a technical user. Consequence: an internal detail for everyone else, which the contract forbids. Rejected.
