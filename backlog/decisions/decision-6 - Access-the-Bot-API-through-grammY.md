---
id: decision-6
title: Access the Bot API through grammY
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

The server must receive updates by long polling, confirm them by offset, serialize the parameters that the Bot API expects as JSON-encoded strings, call any method as the bot, including the rich message methods that `inline-rich-md` needs, and report Bot API errors to extensions. Written over plain HTTP, all of this is re-implemented and maintained against a Bot API that changes several times a year.

## Decision

The server accesses the Bot API through grammY. It creates the bot, runs long polling with `bot.start()`, installs its own error handler with `bot.catch`, and hands extensions a facade over the raw methods of the Bot API client. The facade exposes neither the bot object nor the token.

## Consequences

Polling, offset confirmation, retries and error typing come from the library and follow the Bot API releases. New Bot API methods reach the server when grammY releases them, which took days so far. `bot.start()` removes a webhook that another program set for the same bot; this is stated in the Risks of the design. Simple long polling handles about 5 000 updates per hour, enough for a personal copy.

## Alternatives

- Own thin client over HTTP: no dependency and full control, and the server implements offset confirmation, retries, the double serialization of JSON-encoded parameters and error typing itself, and types every new Bot API class by hand. Consequence: more code to maintain for the same behaviour.
- Telegraf or another framework: not researched; grammY is the library whose Bot API 10.5 coverage was verified.

## Research

The README of grammY 1.48.0 carries the badge "Bot API 10.5". In the source of `bot.ts`, `start()` calls `getMe` and `deleteWebhook` with retries and polls with a timeout of 30 seconds; a batch of updates is handled sequentially; `getUpdates` is retried after network errors, 5xx and 429, and a 401 or 409 answer is rethrown; `Bot.token` is a public property; `sensitiveLogs` defaults to false, so the token is not logged. Source: https://github.com/grammyjs/grammY/blob/main/src/bot.ts.

