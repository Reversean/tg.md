---
id: decision-11
title: Answer a mention as an inline query result
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

The product promises a rich Markdown message sent by the user in any chat, after the user mentions the bot with Markdown text or a link. The Bot API offers three ways to invoke a bot in a chat it is not a member of: an inline query typed in the input field, a message that mentions or commands the bot, and a guest query (Bot API 10.0). They differ in who sends the resulting message, in which chats they work, and in the limit of the text the user types. The invocation must be settled on platform facts before any requirement is written.

## Decision

A mention is an inline query. The user types the username of the bot in the input field of any chat, followed by Markdown text or one link of at most 256 characters; the bot answers with results; the user picks one; Telegram sends the rich message as that user, with the bot credited next to the sender. The bot never sends the message itself. Inline mode must be on for the bot; the message feature checks this at start and tells the operator when it is off. Messages and commands are not inputs of this round.

## Consequences

The feature works in any chat without the bot being a member and regardless of the privacy mode of the bot. The message is sent by the user, with the bot credited. The text after the mention is at most 256 characters: typed Markdown is short, longer documents come through a link. The client sends a query for every change of the text, so the bot answers many partial queries while the user types. The user picks a result; the bot does not learn which one unless inline feedback is switched on, which this round does not use. The operator switches inline mode on once with BotFather.

## Research

Verified on 2026-12-17 in the official Telegram Bot API documentation:

- "Users can interact with your bot via inline queries straight from the message field in any chat. All they need to do is start a message with your bot's @username and enter a keyword. Having received the query, your bot can return some results. As soon as the user selects one, it is sent to the relevant chat." Inline functionality "has to be enabled via @BotFather, or your bot will not receive inline Updates." Source: https://core.telegram.org/bots/features#inline-requests
- "As soon as the user taps on an item, it's immediately sent to the recipient, and the input field is cleared." "Messages sent with the help of your bot will show its username next to the sender's name." `/setinline` toggles inline mode and takes the placeholder. Source: https://core.telegram.org/bots/inline
- `InlineQuery.query` is the "Text of the query (up to 256 characters)"; `chat_type` is optional. `Message.via_bot` is the "Bot through which the message was sent". Sources: https://core.telegram.org/bots/api/types/inlinequery, https://core.telegram.org/bots/api/types/message
- `getMe` returns `BotFullInfo` with `supports_inline_queries` and `inline_query_placeholder`. Source: https://core.telegram.org/bots/api/types/botfullinfo
- A bot with privacy mode receives in a group only commands meant for it, general commands when it was the last bot to write, messages sent via it, and replies to its messages: a message that merely mentions the bot is not delivered. Source: https://core.telegram.org/bots/faq#what-messages-will-my-bot-get
- `InputRichMessageContent` is allowed as the content of an inline query result since Bot API 10.1 (2026-06-11). Source: https://core.telegram.org/bots/api-changelog

grammY 1.48.0 exposes `bot.inlineQuery`, `ctx.inlineQuery` and `ctx.answerInlineQuery(results, other, signal)`, and `@grammyjs/types` 5.2.0 carries `InputRichMessageContent` and `InlineQueryResultArticle`. Source: https://github.com/grammyjs/grammY/blob/main/src/context.ts, https://github.com/grammyjs/types/blob/main/inline.ts

## Alternatives

- The bot replies to a command or a message in a group or in the private chat with `sendRichMessage`: the bot sends the rich message itself, with up to 32768 characters of content, and the text the user typed stays visible in the chat. Consequence: the message is the bot's, not the user's, and it works only where the bot is a member or in the private chat. Rejected: the product promises a message sent by the user in any chat.
- Guest mode (Bot API 10.0): a user mentions a guest bot in a chat it is not a member of; the bot receives a guest query and may issue one reply. Consequence: the reply is a message of the bot, and the mention stays in the chat. Rejected for the same reason.
