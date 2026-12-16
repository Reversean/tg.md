---
id: decision-13
title: Turn media references into links
date: '2026-12-16T21:48:00Z'
status: proposed
---
## Context

A Markdown document, such as a raw file of a repository or a note, may reference images and other media by address. A rich message that is the result of an inline query may use only previously uploaded files, and an inline query result offers no way to upload a file. The feature must settle what the chat receives for such a reference. How Telegram treats a media address in this position is not documented; it was not verified by experiment, because no bot was run for this proposal.

## Decision

The message feature turns every reference to media in the Markdown into a link to the media, with the alternative text, the caption, or the address as the link text. A rich message from the feature carries no media. The forms handled are the Markdown image syntax and the HTML media tags `img`, `video`, `audio` and `tg-document`.

## Consequences

The chat never receives a result that Telegram rejects because of a media address, and the user can open the media from the link, after the confirmation that Telegram shows for a link. A document that relies on images loses its illustrations; a later round may upload media when a way exists. A resource adapter may return media references and needs no handling of its own, as long as their addresses are absolute.

## Research

`InputRichMessageContent.rich_message`: "The message to be sent. Only previously uploaded files may be used in the message." `InputRichMessage.media` lists the media referenced by `tg://photo?id=`, `tg://video?id=`, `tg://document?id=` and `tg://audio?id=` links, each with an `InputMedia` that takes a file identifier, an address or an upload. `answerInlineQuery` takes a JSON body and no upload. "Media blocks support only HTTP and HTTPS URLs" is stated for rich messages in general. `@grammyjs/types` 5.2.0 types the content of an inline result as `InputRichMessage<never>`, which admits no file upload. Sources: https://core.telegram.org/bots/api/types/inputrichmessagecontent, https://core.telegram.org/bots/api/types/inputrichmessage, https://core.telegram.org/bots/api/types/inputrichmessagemedia, https://core.telegram.org/bots/api/methods/answerinlinequery, https://core.telegram.org/bots/api/rich-messages, https://github.com/grammyjs/types/blob/main/inline.ts

## Alternatives

- Pre-upload the media and reference it by identifier: the bot would have to send each file to a chat first to obtain an identifier, and the result takes no upload in the same call. Consequence: one upload per image per mention, and no chat to upload into. Rejected.
- Leave the media as written: Telegram may reject the result, at answer time or when the user picks it, and the user would get nothing or an error the bot cannot see. Rejected: the outcome is undocumented and the risk lands on the user.
- Drop the media silently: the user loses the information that an image exists. Rejected in favour of the link.
