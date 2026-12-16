# Spec Delta

## Purpose

Defines the rich message the chat receives from Markdown text: what Telegram renders of it, what happens to its links and media, and how text longer than one rich message is cut.

## ADDED Requirements

### Requirement: Rendered by Telegram as rich Markdown

The bot SHALL turn the Markdown into a rich message in the rich Markdown dialect of Telegram, so that the chat receives real headings, lists, tables, formulas and code.

Invariant: the Markdown of the rich message equals the Markdown that was given, apart from the media and the cut this capability defines.

#### Scenario: Structured Markdown

- **WHEN** the Markdown holds a heading, a list, a table, a formula and a code block
- **THEN** the chat receives them as a heading, a list, a table, a formula and a code block

#### Scenario: Code block with a language

- **WHEN** a code block names a programming language
- **THEN** the chat receives the block highlighted as that language

#### Scenario: Inline formatting

- **WHEN** the Markdown holds bold, italic and inline code
- **THEN** the chat receives them as bold, italic and inline code

#### Scenario: Construct outside the dialect

- **WHEN** the Markdown holds a construct the rich Markdown of Telegram does not define
- **THEN** the bot still offers the result
- **AND** the chat receives what Telegram makes of the construct

### Requirement: Keeps links

Links in the Markdown SHALL stay links in the rich message, with the text they were given.

#### Scenario: Inline link

- **WHEN** the Markdown holds a link written with link text
- **THEN** the chat receives the link text as a link to the same address

#### Scenario: Bare address

- **WHEN** the Markdown holds a bare web address
- **THEN** the chat receives the address as a link

### Requirement: Turns media into links

The rich message SHALL carry no media. A reference to media in the Markdown SHALL become a link to the media, with its alternative text when it has one, otherwise with its caption, otherwise with its address.

#### Scenario: Image with alternative text

- **WHEN** the Markdown holds an image with alternative text
- **THEN** the chat receives a link to the image, with the alternative text as the link text
- **AND** the message carries no media

#### Scenario: Image with a caption

- **WHEN** the Markdown holds an image without alternative text and with a caption
- **THEN** the chat receives a link to the image, with the caption as the link text

#### Scenario: Image with neither

- **WHEN** the Markdown holds an image without alternative text and without a caption
- **THEN** the chat receives a link to the image, with the address as the link text

#### Scenario: Media written as an HTML tag

- **WHEN** the Markdown holds an image, a video, an audio file or a document written as an HTML tag
- **THEN** the chat receives a link to the media and no media

### Requirement: Cuts text longer than a rich message

When the Markdown exceeds what one rich message carries, 32768 characters or 500 blocks, the bot SHALL cut it at the end of a paragraph and SHALL add a closing note that says the text was cut and names the source when there is one.

#### Scenario: Document over the limit

- **WHEN** an enabled resource adapter returns a document of 40 000 characters for a link
- **THEN** the chat receives the first paragraphs of the document within the limit
- **AND** a closing note says the text was cut and names the link

#### Scenario: Text within the limit

- **WHEN** the Markdown is within both limits
- **THEN** the chat receives the Markdown whole and no note

#### Scenario: Limit inside a code block

- **WHEN** the character limit falls inside a code block
- **THEN** the cut lands before the code block
- **AND** the chat receives the code block not at all and the note after the last whole paragraph
