# Spec Delta

## Purpose

Defines what a developer provides as a resource adapter and what the message feature guarantees around it, so that every adapter plugs into the message feature the same way.

## ADDED Requirements

### Requirement: Added as an extension that offers one service

A developer SHALL be able to add a resource adapter as an extension that offers one service, reading a link into a Markdown document, without changing the message feature.

Invariant: adding a resource adapter changes only the files of the adapter and the list of extensions the server knows.

#### Scenario: Adapter added and enabled

- **WHEN** a developer adds a resource adapter and the operator enables it
- **THEN** the bot offers the documents of the adapter for the links it reads

#### Scenario: Adapter not enabled

- **WHEN** the operator does not enable a resource adapter the server knows
- **THEN** the bot offers nothing for the links of that adapter

### Requirement: Claims the links it reads

A resource adapter SHALL tell, for a link, whether it reads it. The message feature SHALL ask only an adapter that claims a link to read it.

#### Scenario: Link claimed

- **WHEN** an enabled resource adapter claims a link
- **THEN** the message feature asks that adapter to read the link

#### Scenario: Link not claimed

- **WHEN** an enabled resource adapter does not claim a link
- **THEN** the message feature does not ask that adapter to read the link

### Requirement: Returns a titled Markdown document

For a claimed link, a resource adapter SHALL return a title and Markdown text in the rich Markdown dialect of Telegram, with links that are absolute.

Invariant: the links of a document reach the chat as the adapter returned them; the message feature rewrites none.

#### Scenario: Document returned

- **WHEN** the adapter returns a title and Markdown text for a link
- **THEN** the result carries the title
- **AND** the chat receives the Markdown as a rich message when the user picks the result

#### Scenario: Links as returned

- **WHEN** the adapter returns a document with links
- **THEN** the chat receives every link with the address the adapter returned

### Requirement: Fails with a reason the user understands

When a resource adapter cannot deliver the document, it SHALL fail with a short reason that a Telegram user understands and that names no internal detail. The message feature SHALL show the reason to the user as given.

#### Scenario: Reason shown to the user

- **WHEN** the adapter fails with the reason "Note not found"
- **THEN** the result names "Note not found"

### Requirement: Settles within the time the bot waits

A resource adapter SHALL settle every read, with a document or with a failure, within the time the message feature waits. The message feature SHALL give up a read that does not settle and offer the result that names the problem.

#### Scenario: Read within the time

- **WHEN** the adapter settles within the time the message feature waits
- **THEN** the document or the reason reaches the user

#### Scenario: Read past the time

- **WHEN** the adapter does not settle within the time the message feature waits
- **THEN** the user gets the result that names the problem
- **AND** a later read of the same adapter is awaited as usual
