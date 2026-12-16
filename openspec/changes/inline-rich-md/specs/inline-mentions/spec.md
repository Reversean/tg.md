# Spec Delta

## Purpose

Lets a Telegram user mention the bot in the input field of any chat with Markdown text or a link, pick a result, and have the chat receive a rich Markdown message sent by that user.

## ADDED Requirements

### Requirement: Answered in any chat

The bot SHALL answer a mention of its username in the input field of a chat with results the user picks from, whether or not the bot is a member of the chat and whoever the user is. The bot SHALL ask for no permission.

Invariant: for every mention the bot receives, it answers with at most one result.

#### Scenario: Mention in a chat the bot is not a member of

- **WHEN** a user mentions the bot in the input field of a group the bot is not a member of and types Markdown text
- **THEN** the user sees one result to pick

#### Scenario: Mention in a private chat with the bot

- **WHEN** a user mentions the bot in the input field of the private chat with the bot and types Markdown text
- **THEN** the user sees one result to pick

#### Scenario: Mention without text

- **WHEN** a user mentions the bot and types nothing after the mention
- **THEN** the user sees no result

### Requirement: Sent by the user who picks

When the user picks a result, the chat SHALL receive a rich message sent by that user, with the bot credited next to the sender. The bot SHALL NOT send a message itself.

Invariant: every message that follows from a mention is sent by the user who mentioned the bot; the bot is the sender of none.

#### Scenario: Result picked

- **WHEN** the user picks the result of a mention
- **THEN** the chat receives the rich message under the name of the user
- **AND** the message names the bot next to the sender

#### Scenario: No result picked

- **WHEN** the user sees the result of a mention and picks none
- **THEN** the chat receives nothing

### Requirement: Takes Markdown text or one link

The bot SHALL take the text after the mention, up to 256 characters, as the input. When the text is exactly one web link, the bot SHALL treat it as a link; otherwise as Markdown text.

#### Scenario: Markdown text

- **WHEN** the text after the mention is Markdown that is not a lone link
- **THEN** the result carries the rich message of that Markdown

#### Scenario: One link

- **WHEN** the text after the mention is one web link
- **THEN** the result carries the document of the link, names why it cannot be read, or is absent when no enabled resource adapter reads the link

#### Scenario: Link inside text

- **WHEN** the text after the mention is a web link with other text around it
- **THEN** the bot treats the whole text as Markdown
- **AND** the link stays a link in the rich message

### Requirement: Names each result

The bot SHALL give each result a title that tells what the chat receives when it is picked: the title of the document for a link, the first heading or the first line of the text for Markdown, and the problem for a link that cannot be read.

#### Scenario: Document with a title

- **WHEN** an enabled resource adapter returns a document titled "Release notes" for the link
- **THEN** the result is titled "Release notes"

#### Scenario: Markdown starting with a heading

- **WHEN** the Markdown starts with a heading
- **THEN** the result is titled with the text of the heading

#### Scenario: Markdown starting with plain text

- **WHEN** the Markdown starts with a line that is no heading
- **THEN** the result is titled with that line

#### Scenario: Link that cannot be read

- **WHEN** a resource adapter fails to read the link
- **THEN** the result is titled with the problem

### Requirement: Answers when Telegram refuses a result

When Telegram rejects the results of a mention, the bot SHALL answer the same mention with one result that names the rejection, so that the user is not left without an answer.

#### Scenario: Results rejected

- **WHEN** Telegram rejects the results of a mention
- **THEN** the user gets one result naming the rejection

#### Scenario: Results accepted

- **WHEN** Telegram accepts the results of a mention
- **THEN** the user gets these results and no other

### Requirement: Tells the operator when the bot cannot be mentioned

When enabled, the message feature SHALL check at start whether inline mode is on for the bot. When it is off, it SHALL tell the operator how to switch it on, and the server SHALL keep running.

#### Scenario: Inline mode off

- **WHEN** the operator starts the server with the message feature enabled and inline mode is off for the bot
- **THEN** the output names the cause and the BotFather command that switches inline mode on
- **AND** the server keeps running

#### Scenario: Inline mode on

- **WHEN** the operator starts the server with the message feature enabled and inline mode is on for the bot
- **THEN** the output states that the bot can be mentioned
