---
id: decision-31
title: Fail with one of five reasons, naming a document that is not Markdown
date: '2026-12-16T22:41:00Z'
status: proposed
---
## Context

The contract requires a short reason that a Telegram user understands and that names no internal detail (decision-15). Decision-22 fixed five reasons for a read on one known host. The claim rule of decision-29 now requests links that turn out to be something else, such as a web page that shows a file, and reads a resource typed as a generic binary stream when its content is text, which the reason "not text" of decision-22 contradicts. This decision replaces decision-22.

## Decision

The adapter fails with one of five fixed reasons, chosen by the outcome of the read: "Document not found" when the host answers 404, which covers a missing document and a private one; "Document is not Markdown" when the answer is not a Markdown document: a type that is neither Markdown nor plain text nor absent nor a generic binary stream, content that holds a NUL byte, or a web page; "Document is empty" when the document holds no text; "Document unavailable, try later" when the host refuses or fails in any other way; "Document could not be reached" when the host cannot be reached from the server, when a name does not resolve, and when an address or a redirect is refused by decision-30. A read the feature stops waiting for rejects with the abort, and the feature names the time itself.

## Consequences

A user who pastes the web page link of a file learns that the link leads to something that is not a Markdown document, instead of seeing no result. A refusal for safety and an unknown name read alike, so the reasons reveal nothing about the network of the operator; the output of the server keeps the difference for the operator. A binary file under a Markdown file name and a web page read alike: one reason for one act, checking the link. No status code, no error page and no library message reaches the chat. The reasons are English, as every text the bot offers.

## Research

Direct requests on 2026-12-17: a web page that shows a Markdown file answers `text/html` on GitHub, GitLab and Codeberg; `https://www.gnu.org/README.md` answers 403 with `text/html; charset=iso-8859-1`, a page that refuses the request. Bun 1.4.5 rejects a request to an unreachable host with `TypeError` and throws `AbortError` from the body read of an aborted request. Community reports describe 429 answers of the raw file host of GitHub to unauthenticated requests in bulk and 404 answers for files of private repositories. Sources: https://github.com/orgs/community/discussions/157887, https://stackoverflow.com/questions/61142919

## Alternatives

- Keep the reasons of decision-22 and add a sixth: "not text" and "not Markdown" would differ only in the declared type, and both ask the user for the same act. Rejected in favour of one reason.
- No result for a link that turns out not to be a Markdown document: the feature cannot take back a claim, and the contract gives a claimed link two outcomes, a document or a failure. Rejected.
- One reason for every failure, or the status code as the reason: as in decision-22. Rejected.
