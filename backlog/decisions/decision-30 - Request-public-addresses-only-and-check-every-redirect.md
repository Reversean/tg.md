---
id: decision-30
title: Request public addresses only and check every redirect
date: '2026-12-16T22:41:00Z'
status: accepted
---
## Context

Any Telegram user can make the server request a link, and after decision-29 every host is readable. A link can name the loopback of the operator, a host of their home network, the metadata address of a cloud, or a name that resolves to one of them; a redirect can lead there too. Left to itself, the runtime follows redirects, resolves the name again at every request and honours the proxy of the environment, so a check made before the request would not bind the request.

## Decision

Before every request, the adapter resolves the host name to all of its addresses and refuses the link when any address is not public: loopback, private, shared, link-local, unspecified, multicast and reserved ranges of IP version 4, and the corresponding ranges of version 6, with a version 4 address mapped into version 6 checked as version 4. It then dials a checked address itself and names the origin in the request, so the name is not resolved again. It follows redirects itself, at most ten, and resolves and checks every hop the same way; a hop to another scheme than `http` and `https` is refused. It uses no proxy of the environment. A refused link yields the reason that the document could not be reached, the same as a name that does not resolve, and the output of the server names the refused address for the operator.

## Consequences

The personal copy never sends a request to an address that is not public, whatever link a user types or whatever a public host answers. The user learns nothing about the network of the operator from the reasons: a private address and an unknown name read alike. A host on the network of the operator is not readable and no setting changes that. An operator who reaches the web only through a proxy gets the reason that the document could not be reached for every link, because a proxy would resolve the name instead of the adapter. A name with several public addresses is tried in turn until one connects. Every hop costs one name resolution within the time the message feature waits.

## Research

The documentation of Bun describes "Connecting to a specific address": "To send a request for a hostname to an address you resolved and checked yourself, put the address in the URL and name the origin in the Host header and in tls.serverName. Bun dials the address, sends Host (as :authority over HTTP/2 and HTTP/3), uses serverName for SNI, and verifies the certificate against serverName." "Pass proxy: false. Otherwise Bun judges the environment's proxy and NO_PROXY against the address in the URL, not against the hostname." "Follow redirects yourself (redirect: "manual")." "A name with several addresses has no fallback here. Try each address yourself." Experiment on Bun 1.4.5 on 2026-12-17: `lookup(host, { all: true })` returns every address, four of version 4 and four of version 6 for the raw file host of GitHub; `BlockList` of `node:net` flags the private, loopback and link-local ranges and a version 4 address mapped into version 6; a request to the checked address with `Host` and `tls.serverName` answers 200 `text/plain; charset=utf-8` with the whole file; `redirect: "manual"` answers the 301 of `http://` with its `Location`; a request to the loopback of a local server with a chosen `Host` reaches that server. Source: https://bun.com/docs/runtime/networking/fetch

## Alternatives

- Leave the request to the runtime: follow redirects, resolve by name and honour the proxy of the environment, after a check of the resolved name. Consequence: the name is resolved again inside the request, so a name that answers a public address to the check and a private one to the request passes, and every redirect is followed unchecked. Rejected.
- An allowlist of hosts, as decision-17 had: every request stays on a known public host. Consequence: no file of any other host is read. Rejected by the owner.
- A setting that allows the addresses of the own network of the operator. Consequence: a setting of an extension, which the base leaves to a later change, and a door into that network for any Telegram user. Rejected.
