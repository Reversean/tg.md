---
id: decision-9
title: Take settings from environment variables
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

An operator provides the bot token and the enabled extensions. The token is a credential: it stays out of the program files, out of the output of the server and out of the version control of a personal copy. Settings need a source that is simple to provide on a home machine and in a service unit, and that tests can fake.

## Decision

Settings come from environment variables: `TELEGRAM_BOT_TOKEN`, required, and `TELEGRAM_RICH_MD_EXTENSIONS`, optional, with the comma-separated names of the enabled extensions and no extension by default. Bun loads a `.env` file from the working directory automatically; `.env` is ignored by git and an `.env.example` is delivered. The server validates the settings before it contacts Telegram and names the first fault it finds.

## Consequences

The secret and the other settings travel through one mechanism, and service managers and containers set environment variables natively. The settings are flat: an extension that needs structured settings gets them in its own change. The run instructions verify that the documented start command loads `.env`.

## Alternatives

- JSON settings file with a path option: structured and nestable for the settings of future extensions. Consequence: a token inside a file is one careless commit away from publication, and the server needs a path option.
- Settings in a program file, such as a TypeScript configuration module: the simplest to read. Consequence: the token ends up in version control as soon as an operator fills it in. Rejected.
- Command line options only: a command line ends up in process lists and shell history. Rejected for the token.

## Research

The Bun documentation states that Bun reads `.env` files automatically; the open Bun issue #23962 reports `bun run` not loading `.env` for a package script, so the start command is verified. Telegram describes the token as something that "can be used by anyone to control your bot". Sources: https://bun.com/docs/runtime/environment-variables, https://core.telegram.org/bots/features#botfather.

