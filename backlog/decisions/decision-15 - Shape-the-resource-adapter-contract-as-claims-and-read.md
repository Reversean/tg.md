---
id: decision-15
title: Shape the resource adapter contract as claims and read
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

The message feature turns a link into a document through extensions it does not know when it is written; two adapters are planned, `raw-md-adapter` and `notex-adapter`. The contract between them settles how an adapter says which links it reads, what it returns, how it fails, and how long it may take. It is the public contract between the feature and every adapter, as decision-3 foresees, and both adapter changes are planned against it.

## Decision

A resource adapter offers, under the name `resource-adapter`, an object with two functions. `claims(url)` answers synchronously whether the adapter reads the link. `read(url, signal)` returns a promise of a document, `{ title, markdown }`, with the Markdown in the rich Markdown dialect of Telegram and with absolute links, or rejects with an error whose message is a short reason for the user; `signal` aborts a read that the feature stops waiting for. For every link, the feature asks the first enabled adapter in the order of the list of known extensions that claims the link, and no other. The feature waits a bounded time for a read and then offers the result that names the problem. The feature rewrites no link of a document and needs no update to serve an adapter.

## Consequences

Adding an adapter is adding an extension that offers one object. Two adapters that claim the same link are resolved by the order of the list, which the base fixes. The feature stays without a Markdown parser: an adapter delivers Markdown or fails. The time bound is one value of the feature, not a setting per adapter. An adapter that ignores the abort signal cannot block the feature. An adapter that returns a relative link produces a broken link in the chat; the contract states the obligation and the feature does not check it.

## Research

The base delivers `Host.services<T>(name): T[]`, collected before the first `start`, which is the channel decision-3 names for the service of an adapter. `URL` is a standard type of the runtime, so the predicate takes a parsed link and an adapter needs no parsing of its own. No library was researched: the contract is a TypeScript interface, as the extension contract of the base.

## Alternatives

- Declarative patterns in the extension definition, such as a host list and a path prefix: validatable at start, but a host and a prefix cannot express a raw link to a file with a Markdown extension or a note identifier without a pattern dialect. Consequence: a second small language to specify and to test. Rejected in favour of a type-checked predicate function.
- A result union, `{ ok: true, document } | { ok: false, reason }`, instead of rejecting: the same information with more ceremony; the network failures an adapter wraps arrive as exceptions. Rejected for simplicity.
- Asking every adapter that claims a link and taking the first document: more robust against a broken adapter, at the price of duplicate fetches and of an output that depends on timing. Rejected in favour of the fixed order.
- A time bound per adapter in its definition: flexible, but no adapter needs a different bound yet, and it would be a setting of an extension, which the base leaves to a later change. Rejected.
