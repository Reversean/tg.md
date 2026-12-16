# Spec Delta

## Purpose

Lets a Telegram user mention the bot with a link that names a Markdown file on a public host, such as a raw link of a file in a repository, and have the chat receive the document as a rich message whose links work, or learn why the document cannot be read.

## ADDED Requirements

### Requirement: Reads a link to a Markdown document

When a user mentions the bot with a link to a Markdown document on a public host and the operator has enabled the adapter, the bot SHALL offer one result, and the chat SHALL receive the document as a rich message when the user picks it. The host SHALL NOT matter: every public host that serves the document as text is read.

#### Scenario: Raw link to a file of a repository

- **WHEN** a user mentions the bot with the raw link to a Markdown file of a public repository on GitHub, the link the Raw button of the file gives
- **THEN** the user sees one result
- **AND** when the user picks it, the chat receives the file as a rich message

#### Scenario: Markdown document on another host

- **WHEN** a user mentions the bot with a link to a Markdown document on another public host, such as a raw link of GitLab or Codeberg or a package CDN
- **THEN** the chat receives the document as a rich message

#### Scenario: Any path before the file name

- **WHEN** the path of the link names folders, a revision or whatever else the host uses, before a file name that marks a Markdown file
- **THEN** the chat receives the document

#### Scenario: Link over plain HTTP

- **WHEN** the link starts with `http://` and the host moves it to `https://`
- **THEN** the chat receives the document

#### Scenario: Link with a query or a fragment

- **WHEN** the link carries a query string or a fragment after the file name
- **THEN** the chat receives the document

### Requirement: Claims only a complete link that names a Markdown file

The adapter SHALL claim a link exactly when the link is a web link whose path ends with the name of a Markdown file. Every other link SHALL yield no result, and no result naming a problem SHALL appear while a link is being typed.

Invariant: the adapter claims `l` if and only if `l` has the scheme `http` or `https` and the last segment of its path ends with a file name extension that marks a Markdown file, in any letter case, on any host.

#### Scenario: Link typed up to the file name

- **WHEN** a user mentions the bot and has typed a link up to a file name whose extension is not complete
- **THEN** the user sees no result

#### Scenario: File name complete

- **WHEN** the typed link ends with a complete Markdown file name
- **THEN** the user sees one result

#### Scenario: Link to a web page without a Markdown file name

- **WHEN** a user mentions the bot with a link to a web page whose path does not end with a file name that marks a Markdown file
- **THEN** the user sees no result

#### Scenario: Link to a file of another kind

- **WHEN** a user mentions the bot with a link to a file that is not Markdown, such as an image or a file without an extension
- **THEN** the user sees no result

### Requirement: Reads only what is a Markdown document

After the request, the adapter SHALL read the resource only when it is a Markdown document: when the host declares it as Markdown or as plain text, or when the host declares no type or a generic binary type and the content is text. For any other answer the adapter SHALL fail with the reason that the document is not Markdown.

Invariant: the body of a resource that is not a Markdown document is not read.

#### Scenario: Document declared as Markdown or as plain text

- **WHEN** the host declares the document as Markdown, or as plain text as the raw file hosts of GitHub, GitLab and Codeberg do
- **THEN** the chat receives the document

#### Scenario: Document declared with no type or as a binary stream

- **WHEN** the host declares no type, or a generic binary type, and the content is text
- **THEN** the chat receives the document

#### Scenario: Web page that shows a file

- **WHEN** the link leads to a web page that shows a Markdown file, such as the page of a repository that renders the file
- **THEN** the result names that the document is not Markdown
- **AND** nothing of the page reaches the chat

#### Scenario: File of another kind under a Markdown file name

- **WHEN** the link ends with a Markdown file name and the host serves an image, a PDF or another document that is not Markdown
- **THEN** the result names that the document is not Markdown

### Requirement: Returns the document as it is stored

The adapter SHALL return the content of the document as the Markdown of the result, decoded as text. Nothing of the document SHALL change apart from the link destinations that the requirement on links resolves.

Invariant: the Markdown of the document equals the content the host serves, apart from link destinations.

#### Scenario: Structured Markdown

- **WHEN** the document holds headings, a list, a table, a formula and a code block
- **THEN** the chat receives them as the message feature renders them

#### Scenario: HTML in the document

- **WHEN** the document holds HTML tags, as README files of repositories often do
- **THEN** the chat receives the tags as written

### Requirement: Returns links that work in the chat

The adapter SHALL turn every link and image reference of the document that is relative to the document into an absolute link to the file it names, at the place where the document is stored. In-document links and links with a scheme of their own SHALL stay as written.

Invariant: for every link destination `d` of the document, `d` has a scheme or starts with `#`; the adapter changes `d` only when neither holds, to `d` resolved against the address of the document.

#### Scenario: Relative link to another Markdown file

- **WHEN** the document links to another Markdown file at the same host with a relative path
- **THEN** the chat receives the link with an address to that file at the place where the document is stored
- **AND** the bot delivers that file when a user mentions the bot with that address

#### Scenario: Relative image reference

- **WHEN** the document references an image with a relative path
- **THEN** the chat receives a link to the image file at the place where it is stored, with the link text the message feature gives media

#### Scenario: Link syntax in code

- **WHEN** the document holds link syntax inside a code block or inline code
- **THEN** the chat receives the code as written and the syntax is no link

#### Scenario: In-document link

- **WHEN** the document links to a heading of the same document with `#` and the name of the heading
- **THEN** the chat receives the link as written, leading inside the message

#### Scenario: Link with a scheme of its own

- **WHEN** the document holds a web address, an e-mail address or a `tg://` link
- **THEN** the chat receives the link with its address as written

#### Scenario: Link written as HTML

- **WHEN** the document holds an HTML tag with a relative address in its `href` or `src` attribute
- **THEN** the chat receives the tag with the address made absolute

#### Scenario: Link defined on a line of its own

- **WHEN** the document defines a link destination on a line of its own, with a relative path, and uses it in the text
- **THEN** the chat receives every use of it with the absolute address

### Requirement: Titles the result with the first heading or the file name

The adapter SHALL title the document with the text of the first heading of the document, or with the file name of the link when the document holds no heading.

#### Scenario: Document with a heading

- **WHEN** the document holds a heading
- **THEN** the result is titled with the text of the first heading of the document

#### Scenario: Heading after an introduction

- **WHEN** the document starts with a paragraph and holds a heading after it
- **THEN** the result is titled with the text of that heading

#### Scenario: Document without a heading

- **WHEN** the document holds no heading
- **THEN** the result is titled with the file name of the link, such as `README.md`

### Requirement: Delivers a long document in part

The adapter SHALL NOT refuse a document because it is long. It SHALL read a bounded amount of the document and deliver what it read; the message feature cuts the document at the limit of a rich message and adds its note.

Invariant: the adapter reads at most a fixed amount of a document, whatever the size of the document.

#### Scenario: Document longer than a rich message

- **WHEN** the document holds more than one rich message carries
- **THEN** the chat receives the first paragraphs of the document within the limit
- **AND** the note names the link

#### Scenario: Document far larger than the limit

- **WHEN** the document is many times larger than the amount the adapter reads
- **THEN** the server stops reading the document after that amount
- **AND** the chat receives the beginning of the document with the note

### Requirement: Requests no address that is not public

The adapter SHALL request a link only from a public address. It SHALL NOT request a host that is, or that resolves to, an address that is not public, neither directly nor through a redirect. It SHALL follow at most ten redirects and SHALL NOT follow a redirect to another scheme. A link refused this way SHALL yield the same reason as a host that cannot be reached, and the output of the server SHALL name the refused address.

#### Scenario: Address of a private network

- **WHEN** a user mentions the bot with a link whose host is an address of a private network, of the loopback or of the local link, such as the page of a router or the metadata address of a cloud
- **THEN** the result names that the document could not be reached
- **AND** the server requests nothing
- **AND** the output of the server names the address

#### Scenario: Name that resolves to an address that is not public

- **WHEN** the host of the link is a name that resolves to an address that is not public
- **THEN** the result names that the document could not be reached
- **AND** the server requests nothing

#### Scenario: Redirect to an address that is not public

- **WHEN** a public link redirects to an address that is not public
- **THEN** the result names that the document could not be reached
- **AND** the server requests nothing from that address

#### Scenario: Redirect to another scheme

- **WHEN** the link redirects to a link of another scheme than `http` and `https`
- **THEN** the result names that the document could not be reached

#### Scenario: Too many redirects

- **WHEN** the link redirects more than ten times
- **THEN** the result names that the document could not be reached

### Requirement: Names the kind of problem when a document cannot be read

When the document cannot be read, the adapter SHALL fail with a short reason that names the kind of problem and no internal detail: the document is not found, is not Markdown, is empty, is unavailable and to be tried later, or could not be reached.

#### Scenario: Document does not exist

- **WHEN** the document behind the link does not exist or is private
- **THEN** the result names that the document was not found

#### Scenario: Document is empty

- **WHEN** the document holds no text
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

The adapter SHALL stop reading a document when the message feature stops waiting, and SHALL ask the host for nothing more after that.

#### Scenario: Host too slow

- **WHEN** the host does not deliver the document within the time the bot waits
- **THEN** the user gets the result that names the time, as the message feature offers it
- **AND** the adapter closes its request to the host
