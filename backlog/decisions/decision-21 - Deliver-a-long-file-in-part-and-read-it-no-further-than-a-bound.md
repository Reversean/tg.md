---
id: decision-21
title: Deliver a long file in part and read it no further than a bound
date: '2026-12-16T22:13:00Z'
status: proposed
---
## Context

One rich message carries at most 32768 characters, and the message feature cuts a longer document at a paragraph and adds a note (decision-14). A raw file can be as large as the host's limit of 100 MiB, and the feature waits five seconds for a read. The adapter has to settle how much of a file it reads and whether a long file is a failure.

## Decision

The adapter reads at most the first 256 KiB of a file and delivers what it read, decoded; it cancels the rest of the transfer. A long file is never a failure of the adapter: the message feature cuts it at its limit and adds its note. The bound is a constant of the adapter, not a setting.

## Consequences

The server never downloads a large file, and the five seconds of the feature bound the transfer of at most 256 KiB. The feature cuts a document at 32 000 characters, which is at most 128 KiB in UTF-8, before the byte bound can matter; a character cut at the byte bound falls after the cut of the feature. The bound grows with the limit of the feature, should that change. A file that holds no text is a failure with the reason that the document is empty, because an empty rich message is of no use.

## Research

The raw file host answers a `.md` file with `content-length` and `accept-ranges: bytes`; GitHub "blocks files larger than 100 MiB". Bun 1.4.5 delivered a 1000-byte body as one chunk in the experiment, so a chunk may exceed the bound by itself and the adapter cuts at the bound. Sources: https://raw.githubusercontent.com/grammyjs/grammY/main/README.md, https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

## Alternatives

- Refuse a file over the bound with a reason: exact and simple. Consequence: the user gets nothing of a long document. Rejected, as decision-14 rejected the same for the feature.
- Read the whole file and let the feature cut. Consequence: the server downloads up to 100 MiB for a document of which 32 KiB is shown, within five seconds. Rejected.
- Trust the declared length and refuse when it exceeds the bound. Consequence: a host may omit or misstate the length; the stream bound holds for every host. Rejected.
