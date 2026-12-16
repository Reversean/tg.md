# Spec Delta

## Purpose

Lets a Telegram user mention the bot with a link to a raw Markdown file, such as a raw link of a GitHub repository, and have the chat receive the file as a rich message whose links work, or learn why the file cannot be read.

## ADDED Requirements

### Requirement: Reads a raw link to a Markdown file

When a user mentions the bot with a raw link to a Markdown file of a public GitHub repository and the operator has enabled the adapter, the bot SHALL offer one result, and the chat SHALL receive the file as a rich message when the user picks it. A raw link addresses the file as it is stored, not a web page that shows it.

#### Scenario: Raw link to a file

- **WHEN** a user mentions the bot with a raw link to a Markdown file of a public GitHub repository, for example the link the Raw button of the file gives
- **THEN** the user sees one result
- **AND** when the user picks it, the chat receives the file as a rich message

#### Scenario: File in a folder at a revision

- **WHEN** the raw link names a file in a folder of the repository at a branch, a commit or the latest revision
- **THEN** the chat receives the file at that revision

#### Scenario: Link over plain HTTP

- **WHEN** the raw link starts with `http://` and the host moves it to `https://`
- **THEN** the chat receives the file

#### Scenario: Link with a query or a fragment

- **WHEN** the raw link carries a query string or a fragment after the file name
- **THEN** the chat receives the file

### Requirement: Claims only a complete link to a raw Markdown file

The adapter SHALL claim a link only when the link can lead to a Markdown file, so that every other link yields no result and no result naming a problem appears while a link is being typed.

Invariant: the adapter claims `l` if and only if `l` is an `http` or `https` link on the raw file host of GitHub whose last path segment ends with a Markdown file extension, in any letter case.

#### Scenario: Link typed up to the file name

- **WHEN** a user mentions the bot and has typed a raw link up to a file name whose extension is not complete
- **THEN** the user sees no result

#### Scenario: File name complete

- **WHEN** the typed link ends with a complete Markdown file name
- **THEN** the user sees one result

#### Scenario: Link to the web page of a file

- **WHEN** a user mentions the bot with the link of the web page that shows a Markdown file of a GitHub repository
- **THEN** the user sees no result

#### Scenario: Raw link to a file of another kind

- **WHEN** a user mentions the bot with a raw link to a file that is not Markdown, such as an image or a file without an extension
- **THEN** the user sees no result

#### Scenario: Markdown file name on another host

- **WHEN** a user mentions the bot with a link whose path ends with a Markdown file name on a host other than the raw file host of GitHub
- **THEN** the user sees no result

### Requirement: Returns the file as it is stored

The adapter SHALL return the content of the file as the Markdown of the document, decoded as text. Nothing of the file SHALL change apart from the link destinations that the requirement on links resolves.

Invariant: the Markdown of the document equals the content of the file apart from link destinations.

#### Scenario: Structured Markdown

- **WHEN** the file holds headings, a list, a table, a formula and a code block
- **THEN** the chat receives them as the message feature renders them

#### Scenario: HTML in the file

- **WHEN** the file holds HTML tags, as README files of repositories often do
- **THEN** the chat receives the tags as written

### Requirement: Returns links that work in the chat

The adapter SHALL turn every link and image reference that is relative to the file into an absolute link to the file it names, at the place where the document is stored. In-document links and links with a scheme of their own SHALL stay as written.

Invariant: for every link destination `d` of the document, `d` has a scheme or starts with `#`; the adapter changes `d` only when neither holds, to `d` resolved against the address of the document.

#### Scenario: Relative link to another Markdown file

- **WHEN** the file links to another Markdown file of the same repository with a relative path
- **THEN** the chat receives the link with an address to that file at the place where the document is stored
- **AND** the bot delivers that file when a user mentions it with that address

#### Scenario: Relative image reference

- **WHEN** the file references an image with a relative path
- **THEN** the chat receives a link to the image file at the place where it is stored, with the link text the message feature gives media

#### Scenario: Link syntax in code

- **WHEN** the file holds link syntax inside a code block or inline code
- **THEN** the chat receives the code as written and the syntax is no link

#### Scenario: In-document link

- **WHEN** the file links to a heading of the same document with `#` and the name of the heading
- **THEN** the chat receives the link as written, leading inside the message

#### Scenario: Link with a scheme of its own

- **WHEN** the file holds a web address, an e-mail address or a `tg://` link
- **THEN** the chat receives the link with its address as written

#### Scenario: Link written as HTML

- **WHEN** the file holds an HTML tag with a relative address in its `href` or `src` attribute
- **THEN** the chat receives the tag with the address made absolute

#### Scenario: Link defined on a line of its own

- **WHEN** the file defines a link destination on a line of its own, with a relative path, and uses it in the text
- **THEN** the chat receives every use of it with the absolute address

### Requirement: Titles the result with the first heading or the file name

The adapter SHALL title the document with the text of the first heading of the file, or with the file name of the link when the file holds no heading.

#### Scenario: File with a heading

- **WHEN** the file holds a heading
- **THEN** the result is titled with the text of the first heading of the file

#### Scenario: Heading after an introduction

- **WHEN** the file starts with a paragraph and holds a heading after it
- **THEN** the result is titled with the text of that heading

#### Scenario: File without a heading

- **WHEN** the file holds no heading
- **THEN** the result is titled with the file name of the link, such as `README.md`

### Requirement: Delivers a long file in part

The adapter SHALL NOT refuse a file because it is long. It SHALL read a bounded amount of the file and deliver what it read; the message feature cuts the document at the limit of a rich message and adds its note.

Invariant: the adapter reads at most a fixed amount of a file, whatever the size of the file.

#### Scenario: File longer than a rich message

- **WHEN** the file holds more than one rich message carries
- **THEN** the chat receives the first paragraphs of the file within the limit
- **AND** the note names the link

#### Scenario: File far larger than the limit

- **WHEN** the file is many times larger than the amount the adapter reads
- **THEN** the server stops reading the file after that amount
- **AND** the chat receives the beginning of the file with the note

### Requirement: Names the kind of problem when a file cannot be read

When the file cannot be read, the adapter SHALL fail with a short reason that names the kind of problem and no internal detail: the document is not found, is not text, is empty, is unavailable and to be tried later, or could not be reached.

#### Scenario: File does not exist

- **WHEN** the repository, the revision or the file does not exist, or the repository is private
- **THEN** the result names that the document was not found

#### Scenario: File is not text

- **WHEN** the file at the link is not a text document
- **THEN** the result names that the document is not text

#### Scenario: File is empty

- **WHEN** the file holds no text
- **THEN** the result names that the document is empty

#### Scenario: Host refuses or fails

- **WHEN** the host refuses the request or fails
- **THEN** the result names that the document is unavailable and to be tried later

#### Scenario: Host cannot be reached

- **WHEN** the host cannot be reached from the server
- **THEN** the result names that the document could not be reached

#### Scenario: Reason names no internal detail

- **WHEN** the adapter fails for any reason
- **THEN** the reason names no status code, no error page and no path inside the server

### Requirement: Stops reading when the bot stops waiting

The adapter SHALL stop reading a file when the message feature stops waiting, and SHALL ask the host for nothing more after that.

#### Scenario: Host too slow

- **WHEN** the host does not deliver the file within the time the bot waits
- **THEN** the user gets the result that names the time, as the message feature offers it
- **AND** the adapter closes its request to the host
