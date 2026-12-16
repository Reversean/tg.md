# Spec Delta

## Purpose

Lets a Telegram user mention the bot with the address of a public NoteX note and have the chat receive the paragraphs, headings and lists of the note as a rich Markdown message, or learn why the note cannot be read.

## ADDED Requirements

### Requirement: Reads links to public notes

The resource adapter SHALL read a link that carries the address of a public NoteX note: the NoteX site, the note path and a note identifier of exactly ten letters, digits, hyphens or underscores, with or without a trailing slash. It SHALL claim no other link.

#### Scenario: Note link claimed

- **WHEN** a user mentions the bot with the link `https://notex.so/note/a1b2c3d4e5`
- **THEN** the user sees one result titled with the title of the note
- **AND** when the user picks it, the chat receives the note as a rich message

#### Scenario: Note link written with http

- **WHEN** a user mentions the bot with the note link written with `http://` instead of `https://`
- **THEN** the user sees the same result

#### Scenario: Note link with a trailing slash

- **WHEN** a user mentions the bot with the note link followed by a slash
- **THEN** the user sees the same result

#### Scenario: Identifier not complete

- **WHEN** a user mentions the bot with a note link whose identifier has fewer or more than ten characters, or a character outside letters, digits, hyphens and underscores
- **THEN** the user sees no result

#### Scenario: Invitation to a note

- **WHEN** a user mentions the bot with a link under the NoteX site that invites to join a note instead of reading it
- **THEN** the user sees no result

#### Scenario: Note path on another site

- **WHEN** a user mentions the bot with a link whose site is not the NoteX site and whose path is the note path
- **THEN** the user sees no result

#### Scenario: Adapter not enabled

- **WHEN** the operator does not enable the resource adapter for NoteX notes
- **THEN** a mention with a note link yields no result

### Requirement: Reads a note without an account

The resource adapter SHALL read a public note without an account in NoteX and SHALL need no setting beyond its name among the enabled extensions.

#### Scenario: No account and no setting

- **WHEN** the operator enables the resource adapter and provides no NoteX account and no NoteX setting
- **THEN** a public note is read and offered as a result

### Requirement: Returns the note as a Markdown document

The resource adapter SHALL return the note as a Markdown document in the rich Markdown dialect of Telegram, with absolute links: every paragraph, heading and list of the note, in the order of the note, every other block named as not shown, and nothing added.

Invariant: for a note with blocks `b1` to `bn`, the document is `b1` to `bn` in their order, each as Markdown or as the line of the requirement "Names a block it cannot show"; the document carries nothing else.

#### Scenario: Document returned

- **WHEN** the adapter reads a public note of a heading and three paragraphs
- **THEN** the result carries the title of the note
- **AND** the chat receives the heading and the three paragraphs in their order when the user picks the result

#### Scenario: Whole note returned

- **WHEN** the note is longer than one rich message carries
- **THEN** the chat receives the first blocks of the note within the limit
- **AND** a closing note says that the text was cut and names the link of the note

### Requirement: Titles the result with the title of the note

The resource adapter SHALL title the document with the text of the first block of the note, on one line and without formatting, or with "Untitled" when the first block carries no text. A text longer than one line of the result list SHALL be cut to its beginning, with every character whole.

#### Scenario: Title from the first block

- **WHEN** the first block of the note carries the text "Release notes"
- **THEN** the result is titled "Release notes"

#### Scenario: Title without formatting

- **WHEN** the first block of the note carries bold text and a link
- **THEN** the result is titled with the text without the bold and without the link

#### Scenario: Untitled note

- **WHEN** the first block of the note carries no text
- **THEN** the result is titled "Untitled"

#### Scenario: Long title

- **WHEN** the first block of the note carries a text longer than one line of the result list
- **THEN** the result is titled with the beginning of the text

#### Scenario: Long title with an emoji

- **WHEN** the first block of the note carries a long text with an emoji where the cut falls
- **THEN** the result is titled with the beginning of the text, and the emoji is whole or absent

### Requirement: Keeps the inline formatting of a note

The resource adapter SHALL keep the inline formatting of a note: bold, italic, underline, inline code, marked text and links stay in the Markdown, and a link keeps its address. Text that the rich Markdown of Telegram would read as formatting or as a tag SHALL stay as written.

#### Scenario: Inline formatting kept

- **WHEN** a block carries bold, italic, underlined, inline code and marked text
- **THEN** the chat receives each as bold, italic, underlined, inline code and marked text

#### Scenario: Link kept with its address

- **WHEN** a block carries a link with its text
- **THEN** the chat receives the link text as a link to the same address

#### Scenario: Link with an ampersand in its address

- **WHEN** a block carries a link whose address holds an ampersand
- **THEN** the chat receives the link to the same address, with the ampersand

#### Scenario: Relative link

- **WHEN** a block carries a link written relative to the NoteX site
- **THEN** the chat receives the link with its full address under the NoteX site

#### Scenario: Link of another kind

- **WHEN** a block carries a link whose address is neither a web address, a mail address nor a phone address
- **THEN** the chat receives the link text without a link

#### Scenario: Text that looks like formatting

- **WHEN** a block carries stars, underscores, an ampersand, a hash, a pipe, brackets, a backslash and the tag-like text `<x>`
- **THEN** the chat receives all of them as written

#### Scenario: Line break inside a block

- **WHEN** a block carries a line break inside its text
- **THEN** the chat receives the text after the break on a new line

### Requirement: Turns headings and paragraphs into Markdown

The resource adapter SHALL turn a heading of the note into a heading of the same level, from 1 to 6, and a paragraph into a paragraph of the Markdown.

#### Scenario: Heading

- **WHEN** the note holds a heading of level 3
- **THEN** the chat receives a heading of level 3

#### Scenario: Paragraph

- **WHEN** the note holds a paragraph
- **THEN** the chat receives a paragraph

#### Scenario: Block without text

- **WHEN** the note holds a heading or a paragraph without text, between two blocks with text
- **THEN** the chat receives nothing for that block and the two blocks around it in their order

### Requirement: Turns lists into Markdown

The resource adapter SHALL turn a list of the note into a list of the Markdown: an ordered list keeps its numbering and its first number, an unordered list stays unordered, a checklist keeps the state of every item, and a nested item stays nested under its parent.

#### Scenario: Ordered list

- **WHEN** the note holds an ordered list of three items
- **THEN** the chat receives an ordered list with the three items numbered 1, 2 and 3

#### Scenario: Ordered list starting at another number

- **WHEN** the note holds an ordered list that starts at 3
- **THEN** the chat receives the list numbered from 3

#### Scenario: Unordered list

- **WHEN** the note holds an unordered list
- **THEN** the chat receives an unordered list

#### Scenario: Checklist

- **WHEN** the note holds a checklist with a checked and an unchecked item
- **THEN** the chat receives a task list with the two items in their states

#### Scenario: Nested item

- **WHEN** the note holds a list whose second item carries a nested list
- **THEN** the chat receives the nested list under the second item

### Requirement: Names a block it cannot show

A block of the note of a kind other than paragraph, heading and list, such as a code block, a table or an image, SHALL become one short line in the document that says that a block is not shown, names its kind and carries a link to the note. The other blocks of the note SHALL be shown.

#### Scenario: Code block between two paragraphs

- **WHEN** the note holds a code block between two paragraphs
- **THEN** the chat receives the two paragraphs and, between them, a line that names the code block and links to the note

#### Scenario: Image

- **WHEN** the note holds an image
- **THEN** the chat receives the line that names the image
- **AND** the chat receives no link to the image and no image

#### Scenario: Block of a kind the adapter does not know

- **WHEN** the note holds a block of a kind the adapter does not know, between a paragraph and a list
- **THEN** the chat receives the paragraph and the list and, between them, a line that names the kind of the block and links to the note

### Requirement: Names the problem when a note cannot be read

When the resource adapter cannot deliver the note, it SHALL fail with one of these reasons: "Note not found", "The note is not public", "NoteX cannot be reached", "The note cannot be read", or "The note is empty". The bot SHALL offer one result that names the reason.

#### Scenario: Note not found

- **WHEN** a user mentions the bot with a note link whose identifier matches no note
- **THEN** the user sees one result that names "Note not found"

#### Scenario: Note not public

- **WHEN** a user mentions the bot with a note link whose note is not published
- **THEN** the user sees one result that names "The note is not public"

#### Scenario: NoteX cannot be reached

- **WHEN** the NoteX service cannot be reached, or answers with a failure of its own
- **THEN** the user sees one result that names "NoteX cannot be reached"

#### Scenario: Answer that is not a note

- **WHEN** the NoteX service answers with something that is not a note
- **THEN** the user sees one result that names "The note cannot be read"

#### Scenario: Empty note

- **WHEN** the note holds no block with content
- **THEN** the user sees one result that names "The note is empty"

#### Scenario: Later mention after a failed read

- **WHEN** a read fails and the user mentions the bot again with the same link after the cause is gone
- **THEN** the user sees the note as usual

### Requirement: Reports a failed read to the operator

When a read fails, the resource adapter SHALL write one line to the output of the server that names the note and the cause as the NoteX service answered it. The line SHALL carry no content of the note.

#### Scenario: Service refuses the note

- **WHEN** the NoteX service answers a read with a refusal
- **THEN** the output names the note and the status of the refusal

#### Scenario: Answer unusable

- **WHEN** the NoteX service answers with something that is not a note
- **THEN** the output names the note and states that the answer is not a note
