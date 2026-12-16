# Telegram Rich MD

`tg-rich-md` is a Telegram bot that sends rich Markdown messages on behalf of the user. In any chat, a user mentions the bot together with Markdown text or a link, and the chat receives a message with real headings, lists, tables, formulas and code - without Telegram Premium.

An operator runs a personal copy of the server. A developer extends the bot with extensions; a resource adapter is an extension that turns a link into a Markdown document.

The repository keeps the tool and its planning together. The root checkout on `main` holds the Backlog task state and the harness. Every result - specifications, decisions, docs and code - is developed in git worktrees under `worktrees/` and reaches `main` through a merge request. One change is delivered as a stack of merge requests.
