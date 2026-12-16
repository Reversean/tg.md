---
id: decision-17
title: Claim raw links by file host and file name
date: '2026-12-16T22:13:00Z'
status: superseded
---
## Context

The adapter has to answer synchronously, for every link a mention carries, whether it reads it, and the client sends a query for every change of the text. A Markdown file can be addressed by its raw link, by the web page that shows it, or by a raw link on another host. Any Telegram user can make the server fetch a link, so the set of links the adapter reads is also the set of addresses the server can be made to request.

## Decision

The adapter claims a link exactly when it is an `http` or `https` link on the raw file host of GitHub, `raw.githubusercontent.com`, and the last segment of its path ends with a file name extension that GitHub's language detection marks as Markdown, in any letter case. The query and the fragment of the link are ignored. No other link is claimed.

## Consequences

The result appears once the file name is typed to its extension, because the extension is the last part of a raw link, so no result naming a problem appears while the user types. The server requests addresses on a host the adapter chooses, never one the user chooses. A file on another host yields no result; a later change adds a host by extending the list and the requirement. The web page link of a file, which is what a browser shows, is not read; the user copies the link of the Raw button.

## Research

Direct requests to the raw file host on 2026-12-17: a `.md` file answers 200 with `text/plain; charset=utf-8`; a missing file and a missing revision answer 404; `HEAD` works as a revision; `http://` redirects to `https://` on the same host; the blob page answers `text/html` and redirects to the raw host only with `?raw=true`. GitHub's language detection lists the Markdown file name extensions. Sources: https://raw.githubusercontent.com/grammyjs/grammY/main/README.md, https://github.com/github/linguist/blob/master/lib/linguist/languages.yml

## Alternatives

- Any host with a Markdown file name: covers every raw Markdown file on the web, and every web page rendered from a Markdown file, which would reach the chat as HTML source; and any Telegram user could make the operator's server request any address, including addresses of the operator's private network. Rejected.
- Probing the content type before claiming: tells a raw file from a web page on any host, but costs a request per query while the user types, and the contract wants a synchronous answer (decision-15). Rejected.
- Reading the web page link through its `?raw=true` form, which redirects to the raw host: supports the link a browser shows. Consequence: the address scheme of the web page becomes part of an adapter for raw links, and it differs per host. Left to a later change.
