---
id: TASK-17
title: Research extension loading
status: In Progress
assignee: []
created_date: '2026-12-16T22:20:00Z'
updated_date: '2026-12-16T22:32:00Z'
labels:
  - spike:research
  - spike:prototype
dependencies: []
parent_task_id: TASK-2
type: spike
ordinal: 17000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Decision-8 of `telegram-bot-server` registers extensions as TypeScript modules in a static list of the server source, without a research of the alternatives. The owner wants a personal copy of the server to take extensions that are developed and installed apart from the server, and asks which way the chosen stack supports.

Find out how an extension can be added to a personal copy in the planned stack, TypeScript on Bun: one package that holds the server and its extensions; extension packages named in the settings; extension packages discovered among the installed packages; a folder of extension files; extensions in separate processes. For each way, determine how the server and an extension share their contract and its versions, how an operator installs an extension, how settings reach an extension, and what an extension can do to the server. Compare with established plugin systems. Prototype the most promising ways on Bun outside the repository.

Record the results in a Backlog doc and propose the way, and how an extension receives its settings, as a Backlog decision. The revisions of `telegram-bot-server` and `raw-md-adapter` use both.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Backlog doc describes, with sources, each way to add an extension to a personal copy in the planned stack: one package, packages named in the settings, discovered packages, a folder of files, separate processes; and states for each how the contract and its versions are shared, how an operator installs an extension, how settings reach an extension, and what an extension can do to the server
- [ ] #2 Backlog doc reports a prototype on Bun of at least the two most promising ways, with what worked and what broke
- [ ] #3 Backlog decision proposes the way and how an extension receives its settings
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
---
Decision of the owner, 2026-12-17: dynamically connected extensions are not needed in this round; decision-8 stays and is accepted. The research is cancelled before its doc and its decisions.

Found before the stop by a prototype on Bun 1.4.5, with no written sources: dynamic `import()` of an installed package by name, of a TypeScript file outside the project, of a subprocess, and of a custom scheme through `Bun.plugin` with the `namespace` form all work. A compiled executable built with `bun build --compile` (about 90 MB) embeds the runtime, transpiles TypeScript from disk, resolves packages from the working directory and reads `.env` from the working directory. A package loaded by path needs its own `node_modules`; a types-only contract needs no copy; `bun add` fails on an unpublished peer dependency. Not researched: the forms of distribution, the settings of an extension, the established plugin systems.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Cancelled by the owner: adapters are built into the package of the server under decision-8. The prototype findings stay in the implementation notes for a later research.
<!-- SECTION:FINAL_SUMMARY:END -->
