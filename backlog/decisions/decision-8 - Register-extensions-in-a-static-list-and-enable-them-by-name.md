---
id: decision-8
title: Register extensions in a static list and enable them by name
date: '2026-12-16T21:25:00Z'
status: accepted
---
## Context

A developer adds an extension as a self-contained unit, and an operator enables it by name in the settings. The server must find the extensions it can run: through a list in the source that names them, or by scanning a directory at run time. This choice is the public contract between the server and every extension.

## Decision

An extension is a TypeScript module that exports a definition: a unique name, the services it offers under a name, and three hooks: told to start, told to stop, and handle an update. One list in the source names every known extension through static imports. At start, the server starts the extensions whose names are enabled in the settings, in the order of the list. A name that is enabled but unknown, or carried by two extensions, stops the start. Every enabled extension receives every update, one after the other in the order of the list, each awaited before the next. The services of the enabled extensions are available to all of them before any is told to start.

## Consequences

Adding an extension means adding its module and one line in the list. The setting of the operator is a list of names, and a typo is reported at start. Extensions run in the process of the server and are not sandboxed by it; the Risks of the design state this. A slow extension delays the other extensions and the following updates.

## Alternatives

- Directory scan with dynamic imports: no central file to edit. Consequence: the name comes from the file name, the definition is type-checked weaker, and bundlers and test discovery need extra care. Rejected: the list keeps the set of extensions explicit and type-checked.
- Extensions as npm packages named in the settings: an operator installs a package instead of changing the source. Consequence: the server needs a stable package API, version handling and an install step, while the planned extensions live in this repository. Not needed now.
- A middleware chain in which an extension decides whether the next one sees an update, the native model of grammY: an extension can swallow updates. Rejected in favour of delivering every update to every enabled extension, so that isolation does not depend on the discipline of an extension.
- Concurrent delivery to all extensions per update: a slow extension would not delay the others, at the price of the order of updates per extension and of a simple control flow. Rejected: sequential delivery in a fixed order is predictable; a concurrent runner can be adopted later.

