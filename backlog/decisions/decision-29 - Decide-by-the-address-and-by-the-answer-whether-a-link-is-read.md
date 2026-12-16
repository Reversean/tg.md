---
id: decision-29
title: Decide by the address and by the answer whether a link is read
date: '2026-12-16T22:41:00Z'
status: proposed
---
## Context

The adapter has to answer synchronously, for every link a mention carries, whether it reads it, and the client sends a query for every change of the text. Decision-17 claimed raw links on the raw file host of GitHub only; the owner wants every link whose resource is a Markdown document read, on any host, and no list of hosts. The address alone cannot tell a Markdown file from a web page that shows one: the web page of a file ends with the same file name as its raw link. The answer alone cannot keep the list of results calm while a link is typed, because every partial link would be requested. This decision replaces decision-17.

## Decision

The adapter decides by both. Before any request, it claims a link exactly when the link is an `http` or `https` link whose last path segment ends with a file name extension that marks a Markdown file, in any letter case; no host is excluded or privileged, and the query and the fragment of the link are ignored. After the request, it reads the resource only when it is a Markdown document: when the host declares it as Markdown or as plain text, or when the host declares no type or a generic binary type and the content is text. Any other answer, a web page that shows a file included, fails with the reason that the document is not Markdown, and nothing of it is read.

## Consequences

The result appears once the file name is typed to its extension, so no result naming a problem appears while the user types, and a link that evidently names another kind of file costs no request. A Markdown document is read from every public host that serves it as text, whatever its type: raw file hosts answer plain text and package CDNs answer Markdown. A Markdown document served under an address without a Markdown file name, such as an extensionless path, is not read: the address names no Markdown file, and no result appears. A link to a web page that shows a Markdown file is requested once, since its address names a Markdown file, and is then refused with a reason that tells the user what the link leads to. The request goes to public addresses only (decision-30). The reasons of a failure are those of decision-31.

## Research

Direct requests on 2026-12-17. Raw file hosts answer a `.md` file as `text/plain; charset=utf-8`: raw.githubusercontent.com, gitlab.com with `/-/raw/`, codeberg.org with `/raw/`. Package CDNs answer `text/markdown; charset=utf-8`: cdn.jsdelivr.net, unpkg.com. The web pages that show the same file answer `text/html`: `blob` on GitHub and GitLab, `src` on Codeberg. The default table of nginx holds no Markdown entry and its default type is `application/octet-stream`, so a static server on nginx types a Markdown file as a binary stream; the Markdown entry of Apache is commented out; Python and Bun type it `text/markdown`. `text/markdown` is registered by IANA in RFC 7763. Sources: https://raw.githubusercontent.com/grammyjs/grammY/main/README.md, https://gitlab.com/gitlab-org/gitlab/-/raw/master/README.md, https://codeberg.org/forgejo/forgejo/raw/branch/forgejo/README.md, https://cdn.jsdelivr.net/gh/grammyjs/grammY@main/README.md, https://unpkg.com/grammy@1.48.0/README.md, https://github.com/nginx/nginx/blob/master/conf/mime.types, https://github.com/apache/httpd/blob/trunk/docs/conf/mime.types, https://www.iana.org/assignments/media-types/text.csv

## Alternatives

- By the address only, on any host: a string comparison and nothing else. Consequence: the address of a web page that shows a file ends with the same file name as the raw link, so the page is requested and its HTML reaches the chat as Markdown. Rejected.
- By the answer only, claiming every web link: reads every Markdown document, whatever its address. Consequence: the client sends a query for every change of the text, so every partial link is requested from arbitrary hosts while the user types, and a result naming a problem appears with the first characters. Rejected.
- A list of raw file hosts (decision-17): precise and calm, at the price of a list to keep and of every other host unread. Rejected by the owner.
