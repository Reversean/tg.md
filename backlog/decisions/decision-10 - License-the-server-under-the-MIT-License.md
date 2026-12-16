---
id: decision-10
title: License the server under the MIT License
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

An operator may run a personal copy of the server, change it and share the changes. Without a license a copy may be run but not changed and shared. The license also decides whether a shared copy has to stay open. The owner has stated the permission; the license text is proposed here.

## Decision

The server is distributed under the MIT License. The license text is a file of the repository and the package metadata names the license.

## Consequences

Anyone may run, change and share the server, including as part of a closed version. A shared copy does not have to stay open.

## Alternatives

- AGPL-3.0: a shared copy, including one run as a service, stays under the same license. Consequence: some developers and companies avoid AGPL code, and the license text is long.
- Apache-2.0: permissive, with an explicit patent grant and contribution terms. Consequence: close to MIT with a notice file and more formality.
- No license: all rights stay with the owner. Consequence: nobody else may change and share a copy. Rejected.

