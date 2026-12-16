# Spec Delta

## Purpose

Lets a Telegram user mention the bot with a link and have the chat receive the document behind the link as a rich Markdown message, or learn why the document cannot be read.

## ADDED Requirements

### Requirement: Reads a link an enabled adapter reads

When the link is one that an enabled resource adapter reads, the bot SHALL offer one result. When the user picks it, the chat SHALL receive the document the adapter returns as a rich message.

#### Scenario: Supported link

- **WHEN** a user mentions the bot with a link that an enabled resource adapter reads
- **THEN** the user sees one result titled with the document's title
- **AND** when the user picks it, the chat receives the document as a rich message

### Requirement: Offers no result for an unsupported link

When no enabled resource adapter reads the kind of link, the bot SHALL offer no result, and nothing is sent to the chat.

#### Scenario: Unsupported link

- **WHEN** a user mentions the bot with a link of a kind that no enabled resource adapter reads
- **THEN** the user sees no result

#### Scenario: Adapter not enabled

- **WHEN** a resource adapter that reads the kind of link is known but not enabled
- **THEN** the user sees no result

### Requirement: Names the problem when a link cannot be read

When a resource adapter reads the kind of link but cannot deliver the document, because it is unavailable, not found, private, malformed, or too slow, the bot SHALL offer one result that names the problem. When the user picks it, the chat SHALL receive a short message naming the link and the problem.

#### Scenario: Not found

- **WHEN** the resource adapter reports that the document behind the link does not exist
- **THEN** the result names that it was not found

#### Scenario: Too slow

- **WHEN** the resource adapter does not deliver within the time the bot waits
- **THEN** the result names that reading the link took too long

#### Scenario: Adapter fails

- **WHEN** the resource adapter fails while reading the link
- **THEN** the result names the failure
- **AND** a later mention is answered as usual

### Requirement: Reads a link with one adapter

The bot SHALL have every link read by at most one resource adapter: the first enabled adapter that reads that kind of link, in a fixed order.

Invariant: for every link `l`, at most one enabled adapter is asked to read `l`, and the one asked claims `l`.

#### Scenario: Two adapters read the same kind of link

- **WHEN** two enabled resource adapters read the kind of link
- **THEN** the first in the fixed order delivers the document
- **AND** the other is not asked to read the link
