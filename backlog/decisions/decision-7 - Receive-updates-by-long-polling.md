---
id: decision-7
title: Receive updates by long polling
date: '2026-12-16T21:25:00Z'
status: proposed
---
## Context

The Bot API offers two mutually exclusive ways to receive updates: an outgoing webhook and long polling with `getUpdates`. A webhook needs a public HTTPS endpoint on port 443, 80, 88 or 8443 and a certificate; long polling needs outgoing HTTPS only. An operator runs a personal copy, usually on a home machine or a small server without a public endpoint.

## Decision

The server receives updates by long polling. It offers no webhook.

## Consequences

A personal copy needs no public endpoint, no certificate and no HTTP server, and runs behind a home network. Telegram answers a long poll as soon as an update exists, so an update arrives without a polling delay. grammY supports a webhook behind the same middleware, so a webhook can be added later as a setting without changing extensions.

## Alternatives

- Webhook: fewer requests and better throughput under load. It needs a public HTTPS endpoint, certificate handling, the check of a secret token, an HTTP server in the process and a second code path. Consequence: an operator needs a domain and a certificate to run a personal copy.
- Both ways, chosen by the operator: covers both deployments at the price of two code paths and their settings, while no operator needs a webhook yet. Consequence: more surface and tests for a need that does not exist.

## Research

Telegram Bot API: there are "two mutually exclusive ways of receiving updates"; `getUpdates` "will not work if an outgoing webhook is set up"; `setWebhook` takes an HTTPS URL, supports ports 443, 80, 88 and 8443, and a `secret_token` of 1-256 characters sent in the header `X-Telegram-Bot-Api-Secret-Token`. grammY: long polling is the default with a 30 second timeout, and the documentation sees no major drawbacks for a bot without a reason for webhooks. Sources: https://core.telegram.org/bots/api#getting-updates, https://core.telegram.org/bots/api/methods/getupdates, https://core.telegram.org/bots/api/methods/setwebhook, https://grammy.dev/guide/deployment-types.

