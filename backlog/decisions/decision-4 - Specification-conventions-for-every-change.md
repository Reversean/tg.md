---
id: decision-4
title: Specification conventions for every change
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

Four changes are planned one after another, each in its own specification branch. Without shared conventions each change names capabilities, writes requirements and draws diagrams its own way, and the main specs become inconsistent once the changes are archived. The first change sets the conventions that the other three follow.

## Decision

- Vocabulary: every artifact uses the working terms of the product with one meaning. A *Telegram user* mentions the bot in a chat. An *operator* runs a personal copy of the server. A *developer* adds an extension. The *server* is the program the operator runs; the *bot* is the Telegram account the server acts as, identified by its token. *Settings* are what the operator provides at start. An *extension* is a self-contained unit of behaviour that a developer adds. A *resource adapter* is an extension that turns a link into a Markdown document. An *update* is what Telegram delivers to the bot, as the Bot API defines it.
- Capability naming: one capability per cohesive concern, in kebab-case, named for a durable behaviour or for what a recipient gets, for example `personal-server` or `extension-hosting`, never for the change. Capabilities live flat under `specs/`. A later change reuses an existing capability path when it changes the requirements of that capability and adds a capability when a new concern appears.
- Requirement format: `### Requirement: <name>` with a short noun phrase as the name. One behaviour per requirement, written as SHALL. Invariants stand in a paragraph of their own, as a formal expression in ASCII characters when that is shorter than traversing branches. Conditions and edge cases stay in the scenarios of their requirement. Technology and internal names stay out.
- Scenario format: `#### Scenario: <situation>` with `- **WHEN**` for the precondition and the trigger, `- **THEN**` for the observable outcome and `- **AND**` for a further outcome or step. Every scenario can be verified by a test or by a documented check.
- Platform facts: a fact of Telegram that an obligation depends on is verified in the official Telegram Bot API documentation. The fact and its source are noted in the Context of design.md and in the implementation notes of the Backlog task, not in the spec.
- Diagrams: Mermaid, inline in design.md. C4 (`C4Context`, `C4Container`, `C4Component`) shows what the system consists of; `sequenceDiagram` shows how a request travels; `stateDiagram-v2` shows how a lifecycle proceeds. One diagram carries its section. Text adds only what a diagram cannot show, as a note next to the element it clarifies. Plain ASCII only.

## Consequences

The artifacts of every change read the same way and the main specs stay consistent after archive. A change that needs a new convention records it as a decision that amends this one.

## Research

Mermaid documents C4 diagrams as part of its syntax with the element types above, and states that a C4 diagram has a fixed style: themes do not apply and the diagrams are hard to read under dark themes. `stateDiagram-v2` is an accepted alias of `stateDiagram`. In a sequence diagram the word "end" can break the diagram, so labels and notes avoid it. Sources: https://mermaid.js.org/syntax/c4.html, https://mermaid.js.org/syntax/sequenceDiagram.html, https://mermaid.js.org/syntax/stateDiagram.html.

## Alternatives

- Project rules in `openspec/config.yaml`: the file belongs to the harness and its rules stay generic; conventions specific to this product do not belong there. Rejected.
- No shared conventions: each change invents its own names and forms, and the four main specs drift apart. Rejected.

