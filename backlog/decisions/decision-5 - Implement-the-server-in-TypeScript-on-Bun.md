---
id: decision-5
title: Implement the server in TypeScript on Bun
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

The server is a long-running process that talks to the Telegram Bot API over HTTPS, runs extensions in its own process, and is changed and shared by other developers. The Bot API changes several times a year: rich messages arrived with 10.1 in June 2026 and versions 10.2 to 10.5 followed by November 2026. A language whose main Bot API library follows the API within days matters more than the language itself. The toolchain of the owner already runs on Bun. No code exists yet.

## Decision

The server is written in TypeScript and runs on Bun. Bun is the package manager, the test runner (`bun test`) and the runtime. Biome lints and formats the code; `tsc` type-checks it.

## Consequences

One toolchain installs, runs and tests the server. An operator needs Bun on the machine. Extensions are TypeScript modules loaded in the process of the server. The Markdown tooling of the JavaScript ecosystem is available to `inline-rich-md`.

## Alternatives

- TypeScript on Node.js: the same language and libraries, with a separate package manager and test runner, and the widest compatibility with npm packages. Consequence: more tools for no gain of this server.
- Python with python-telegram-bot or aiogram: python-telegram-bot tracked full support of Bot API 10.1 in issue #5261 from the day of the release, 2026-06-11, to 2026-12-01 (closed, milestone v23). Consequence: the typed API lacked rich messages for almost six months.
- Go with telego or telebot: one binary is convenient for an operator; extensions can only be compiled into the server and Markdown tooling is thinner. Consequence: a developer adds an extension by rebuilding the server.

## Research

grammY 1.48.0 on npm advertises Bot API 10.5 in its README and lists a `bun` adapter (`Bun.serve`) for webhooks, so the library runs on Bun. The Bun documentation states that Bun reads `.env` files automatically. An open Bun issue (#23962) reports `bun run` not loading `.env` for a package script, so the run instructions are verified as written. Sources: https://github.com/grammyjs/grammY, https://grammy.dev/guide/deployment-types, https://bun.com/docs/runtime/environment-variables.

