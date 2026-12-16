---
id: decision-3
title: A resource adapter is an extension
date: '2026-12-16T21:25:00Z'
status: accepted
---
## Context

A resource adapter turns a link into a Markdown document. It can be a plugin known only to the message feature, or an extension of the server like any other. The choice decides whether the server needs one extension mechanism or two, and how an operator enables an adapter. The owner decides.

## Decision

A resource adapter is an extension. A developer adds it like any extension, an operator enables it by name like any extension, and it offers its service to the message feature through the services that extensions offer each other.

## Consequences

The base needs one extension mechanism only. `inline-rich-md` settles the contract a resource adapter must satisfy, namely the service it offers, and does not introduce a second plugin mechanism. An operator enables a resource adapter in the same way as the message feature and chooses freely which adapters to run with it. A resource adapter receives updates like any extension, even when it does not use them.

