---
id: TASK-14
title: Propose notex-adapter
status: Review
assignee: []
created_date: '2026-12-16T21:05:00Z'
updated_date: '2026-12-16T23:01:00Z'
labels: []
dependencies:
  - TASK-6
references:
  - openspec/changes/notex-adapter
  - worktrees/spec-notex-adapter
  - https://github.com/Reversean/tg.md/pull/4
parent_task_id: TASK-13
type: docs
ordinal: 14000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Propose the OpenSpec change `notex-adapter`: proposal, specs, design and implementation plan, with the decisions of the change.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Proposal: openspec/changes/notex-adapter/proposal.md on spec/notex-adapter states why the adapter comes after the message feature, names the new capability notex-notes, lists no modified capability, and excludes invitation links, custom host names, child notes, media upload, a rendering of any other kind of block and any change to the resource adapter contract; verify by reading the file and running openspec validate notex-adapter
- [ ] #2 Specs: specs/notex-notes/spec.md under the change holds 10 requirements with 41 scenarios, each stated as SHALL and WHEN/THEN, without internal names, on the links read, the document, its title, the inline formatting, headings, paragraphs and lists, every other block named, the five reasons and the report to the operator; verify with openspec validate notex-adapter --strict and a read of the file
- [ ] #3 Design: design.md shows the system context (C4Context), the components (C4Component), the ordinary run of a mention with a note address (sequenceDiagram) and the lifecycle of a read (stateDiagram-v2) as inline Mermaid, states the platform facts of the NoteX service on the answer of the public test note and of Telegram with sources and the contract and check of each part, and links decision-23, decision-25 to decision-28 and decision-32; verify by reading design.md and checking that each linked decision path exists
- [ ] #4 Tasks: tasks.md lists eight stages in dependency order whose eighteen checkboxes each name a component and a check, with fixtures from the public test note, and lands the tests and docs in the stage that owes them; verify by reading tasks.md against design.md
- [ ] #5 decision-23 Claim a link only when it carries a complete note identifier: decision-23 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [x] #6 decision-24 Turn every block of a known kind into Markdown and name every other block: decision-24 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #7 decision-25 Keep the inline formatting of a note as the tags Telegram supports: decision-25 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #8 decision-26 Fail with one of five short reasons and write the detail for the operator: decision-26 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #9 decision-27 Read a note with the means of the runtime and no new dependency: decision-27 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #10 decision-28 Title the result with the text of the first block as NoteX does: decision-28 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [x] #11 Blocks beyond the default kinds: the owner confirms that the adapter turns the 14 kinds of the catalogue of NoteX into Markdown and names every other block (decision-24), or restricts the scope to the three default kinds as a change of the specs; verify the recorded answer under Open questions in the implementation notes of TASK-14
- [x] #12 Invitation links: the owner confirms that an invitation link yields no result (decision-23), or asks for a result naming the problem as a new decision; verify the recorded answer under Open questions in the implementation notes of TASK-14
- [x] #13 Line for a failed read: the owner confirms that the adapter writes one line per failed read next to the line of the message feature (decision-26), or asks to drop it as a change of the specs; verify the recorded answer under Open questions in the implementation notes of TASK-14
- [x] #14 Shape of a real note: the owner provides a public test note and a note that is not published before implementation starts, or accepts that tasks 1.1 and 1.2 verify the shape first; verify the recorded answer under Open questions in the implementation notes of TASK-14
- [x] #15 Revision: decision-24 is replaced by a decision that turns the three default kinds of blocks into Markdown and names every other block, and the specs and design follow; verify with backlog decision list --plain and openspec validate notex-adapter --strict
- [ ] #16 decision-32 Turn the three default kinds of blocks into Markdown and name every other block: decision-32 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Proposal of `notex-adapter` on branch `spec/notex-adapter`, worktree `worktrees/spec-notex-adapter`, rebased onto `spec/raw-md-adapter`. Commits: proposal `4c01c37`, specs `acc92f5`, design `67cbf60`, tasks `4e313ec`, decisions `61955e7`. `openspec validate notex-adapter --strict` passes and `openspec status --change notex-adapter` shows 4/4 artifacts.

Artifacts: `proposal.md` (why the adapter comes after the message feature, one new capability, the exclusions); `specs/notex-notes/spec.md` (12 requirements, 52 scenarios); `design.md` (C4 context and component diagrams, sequence diagram of a mention with a note address, state machine of a read, platform facts of the NoteX service and of Telegram with sources, component contracts and checks, six decisions linked, risks); `tasks.md` (8 stages, 21 checkboxes); `backlog/decisions/decision-23` to `decision-28` on the branch, all proposed.

---

Deviations:
- No remote exists, so no pull request was opened and the task stays `In Progress`.
- The change was planned in parallel with `raw-md-adapter`: the decisions were written inline in `design.md` during the run and recorded with the CLI after both runs ended; the branch was then rebased onto `spec/raw-md-adapter`.
- `https://core.telegram.org/bots/api/rich-messages` serves a "Page not found" page with HTTP 200 on 2026-12-16; the section "Rich Message Formatting Options" lives in the main page at `https://core.telegram.org/bots/api#rich-message-formatting-options`. This change names the working address; the earlier changes that name the other address were left untouched.
- The Mermaid diagrams were parsed with Mermaid 11 in a headless DOM and not rendered, because no local renderer exists; the notation-discovery catalogue was left unchanged, as it lives outside the repository.
- No real public note was available in this run. The shape of the answer rests on the client code of the app; the design records it as a risk and tasks 1.1 and 1.2 verify it first.
- The NoteX account tools of the environment and its NoteX credential were not used; the planning rested on public information only.

---

Open questions for the owner:
- decision-23 to decision-28 are proposed. Accept or replace them before implementation starts.
- decision-24 maps 14 block kinds of the catalogue of NoteX, beyond the three default kinds named in the brief. Confirm, or restrict the scope to the default kinds.
- decision-23: an invitation link (`/join/<hash>`) yields no result. Confirm, or ask for a result naming the problem; the length of the hash must be known then.
- decision-26: a failed read writes one line of the adapter next to the line of the message feature. Confirm, or drop the line.
- The shape of the answer for a real public note, the base address of an attachment and the answer for a note that is not published are not verified. Provide a public test note and a note that is not published; tasks 1.1 and 1.2 verify both first.
- decision-4 (specification conventions) remains proposed and this change follows it; accept it, as TASK-2 #8 requires, before approving this change.

---

Verified facts of the NoteX service (2026-12-16, without a login; the service has no published interface documentation):
- `GET https://api.notex.so/note/<id>` answers without a login; the web app calls the same address for a visitor without a session. Source: client code of the app, https://notex.so/assets/index-853b94f3.js (`getNoteById` is `transport.get("/note/" + id)`; an anonymous session sends no authorization header)
- An unknown identifier answers 404 `{"message":"Note not found"}`; an identifier of fewer or more than ten characters answers 400 `params/notePublicId must NOT have fewer than 10 characters` or `... more than 10 characters`; ten characters of any kind answer 404, so the service checks the length only. Source: unauthenticated requests
- The answer carries `note` with `content.blocks`, and `accessRights.canEdit`, `tools`, `parentNote`, `parents`. Not verified on a real public note. Source: client code of the app
- A new note starts with a header of level 1 and a paragraph; the content is saved as `{ blocks: [{ type, data }] }`. The app names a note by the text of its first block, `&nbsp;` replaced by a space, cut to 50 characters, "Untitled" when empty; it accepts an identifier of `^[a-zA-Z0-9-_]{10}$` on `/note/:id`, which needs no login, while `/note/:id/settings` and `/join/:hash` need one; a note is public through the setting "Note is published"; a note may have a custom host name. Source: client code of the app
- `http://notex.so/note/<id>` answers 301 to the `https` address; `www.notex.so` serves nothing. The catalogue `GET https://api.notex.so/editor-tools/all` is public: the default tools `header`, `paragraph` and `list`, and the marketplace tools `Simple image`, `image`, `embed`, `link`, `attaches`, `table`, `quote`, `warning`, `delimiter`, `nestedList`, `checklist`, `code`, `raw`, `marker`, `inlineCode`, `underline`, `textVariantTune`, `simple-image`, `mermaid`, plus three entries without a name; an account may add a tool from any address. Source: unauthenticated requests; client code of the app
- Data shapes from the `save` of the packages the catalogue names (https://cdn.jsdelivr.net/npm/@editorjs/<name>@<version>): `header` 2.8.1 `{ text, level }` with levels 1 to 6; `paragraph` 2.11.3 `{ text }`; `list` 2.0.2 `{ style: ordered, unordered or checklist, meta: { start, counterType }, items: [{ content, meta: { checked }, items }] }`; `nestedList` 1.4.3 `{ style, items: [{ content, items }] }`; `checklist` 1.6.0 `{ items: [{ text, checked }] }`; `code` 2.9.4 `{ code }` without a language; `quote` 2.7.6 `{ text, caption, alignment }`; `table` 2.4.6 `{ withHeadings, content }`; `warning` 1.4.1 `{ title, message }`; `delimiter` 1.4.2 `{}`; `image` 2.10.3 `{ file: { url }, caption }`; `simple-image` 1.6.0 `{ url, caption }`; `attaches` 1.3.2 `{ file: { url }, title }`; `link` 2.6.2 `{ link, meta }`; `embed` 2.8.0 `{ service, source, embed, caption }`; `raw` 2.5.1 `{ html }`. The text of a block is inline HTML: `<b>`, `<i>` and `<a href target rel>` (editorjs 2.31.7), `<code class="inline-code">` (inline-code 1.5.2), `<mark class="cdx-marker">` (marker 1.4.0), `<u class="cdx-underline">` (underline 1.2.1)
- A route that needs a login answers 401 "You must be authenticated to access this resource"; the client of the app maps 403 to "Access Denied". Sources: unauthenticated request to `https://api.notex.so/user/editor-tools`; client code of the app

---

Verified facts of Telegram (official Bot API documentation, "Rich Message Formatting Options", 2026-12-16; source for every bullet: https://core.telegram.org/bots/api#rich-message-formatting-options):
- Rich Markdown "is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML. Supported rich message HTML tags are parsed as described in Rich HTML style." "In inline tags, nested **markdown** is parsed."
- Rich HTML style supports `b`, `strong`, `i`, `em`, `u`, `ins`, `s`, `strike`, `del`, `code`, `mark`, `sub`, `sup`, `tg-spoiler`, `a` with `href` to a web, mail, phone or anchor address, `h1` to `h6`, `p`, `pre`, `blockquote`, `cite`, `ul`, `ol` with `start`, `li` with a check box, `hr`, `img`, `video`, `audio`, `tg-document`
- Rich Markdown syntax covers headings of six levels, bold, italic, strikethrough, inline code, `==marked==`, `||spoiler||`, links, paragraphs, fenced code blocks with a language, `---`, unordered and ordered list items, task list items `- [ ]` and `- [x]`, block quotations, media with a caption, tables and formulas
- Limits: 32768 UTF-8 characters, 500 blocks, 16 levels of nesting, 50 media attachments, 20 table columns. "Table cells can contain only inline formatting." "Media blocks support only HTTP and HTTPS URLs." "Media can be specified only as a separate block."
- A rich message in an inline query result may use "only previously uploaded files". Source: https://core.telegram.org/bots/api/types/inputrichmessagecontent
- The documentation shows a backslash escape for one character (`\#hashtag`); the escaping of the other Markdown characters is verified with a test bot in task 8.2

Runtime fact: Bun 1.4.5 documents `HTMLRewriter`, built on the HTML rewriter of Cloudflare: `on(selector, { element, text })` with `removeAttribute`, `remove`, `removeAndKeepContent` and `setInnerContent`; `transform` of a string is synchronous; `replace` on a text chunk escapes the text it writes. Tried on 1.4.5 with the markup of a paragraph: a line break tag needs a handler of its own. Source: https://bun.com/docs/runtime/html-rewriter

---
Answers of the owner, 2026-12-17: for now the adapter is limited to the three default kinds of blocks (paragraph, header, list), and every other block is named; decision-24 is replaced accordingly. An invitation link yields no result (decision-23). The fixed address of the NoteX service is accepted for now, because a note can be read in no other way. Open: the line for a failed read (decision-26) and a public test note.

---
Answers of the owner, 2026-12-17.

A failed read: the adapter writes its line for the operator (decision-26), because the output of the server is the only channel for the errors of the bot.

Public test note: https://notex.so/note/pa70FsVja- , created for this change on 2026-12-16 with the three default kinds of blocks and their edge cases. Verified the same day without a login: `GET https://api.notex.so/note/pa70FsVja-` answers 200 with `note` (`id`, `createdAt`, `updatedAt`, `creatorId`, `content.blocks` of `type`, `data`, `id`), `accessRights` with `canEdit: false`, `tools` (the three default tools with their CDN source) and an empty `parents`. A note that is not published is left to tasks 1.1 and 1.2.

---

Revision of `notex-adapter` on `spec/notex-adapter`, on the revised `spec/raw-md-adapter`. Commits: specs `fbe2857`, decision `8f35b86`, design `0482bf2`, tasks `987d47f`, proposal `f68baad`. decision-32 replaces decision-24, which is superseded. `openspec validate notex-adapter --strict` passes.

Revised artifacts: `specs/notex-notes/spec.md` (10 requirements, 41 scenarios: the two requirements on code, quotations, tables, images and files are gone, the placeholder requirement names the three default kinds, and an ampersand in a link address, the escaped punctuation of the test note and an emoji at the cut of a title are new scenarios); `design.md` (platform facts on the answer of the test note, a mapping table of the three default kinds and the placeholder, decision-32 linked in place of decision-24); `tasks.md` (8 stages, 18 checkboxes: the first stage keeps only the answer for a note that is not published, the fixtures follow the test note, the integration check reads a note written in the editor); `proposal.md` (paragraphs, headings and lists as what the chat receives, a rendering of any other kind of block outside the change).

---

Deviations of the revision:
- The list of the test note holds its items as plain strings and no `meta`, while `@editorjs/list` 2.0.2, the package the catalogue names and serves, saves the items as objects with `content`, `meta` and `items`. The platform facts rest on the test note; the renderer reads both shapes, and task 8.2 verifies a list written in the editor of NoteX. The scenarios on the first number, the checklist and the nested item rest on the package and were not seen on a real note.
- The inline markup on the test note carries no attributes; the classes, `target` and `rel` come from the packages. The adapter strips attributes, so both forms arrive as written.
- The answer of the test note has no `parentNote` member, which the client code reads; the adapter uses `note` and `content.blocks` only.
- decision-32 is recorded as proposed, as the revision asks, although the owner chose the scope; the record becomes accepted with the approval of the change.
- The headings of the test note cover the levels 1 to 4; the requirement keeps the levels 1 to 6 of the package.

---

Open questions for the owner after the revision:
- decision-32 and the standing decisions 23 and 25 to 28 are proposed. Accept or replace them before implementation starts.
- A note that is not published: its answer is not verified. Provide one, or accept that task 1.1 verifies it first.
- A note written in the editor of NoteX with a list: provide one for the integration check, or accept that task 8.2 asks for it then.
- decision-4 (specification conventions) remains proposed and this change follows it; accept it, as TASK-2 #8 requires, before approving this change.

---

Verified on the public test note (2026-12-16, without a login): `GET https://api.notex.so/note/pa70FsVja-` answers 200 with `application/json` and an object of four members: `note` (`id`, `createdAt`, `updatedAt`, `creatorId`, `content.blocks` of eleven blocks, each `{ type, data, id }` with an identifier of ten characters), `accessRights` (`canEdit: false`), `tools` (`header`, `paragraph` and `list`, each with `id`, `name`, `title`, `exportName`, `isDefault`, `userId` and `source`) and `parents` (empty). The blocks: `header` `{ level, text }` with levels 1 to 4; `paragraph` `{ text }` with `<b>`, `<i>`, `<code>`, `<mark>` and `<a href>` without attributes, `&amp;` in the text and in an address, characters outside ASCII (Cyrillic, CJK, an emoji), stars, underscores, a hash, a pipe, brackets and a backslash; `list` `{ style, items }` with the items as strings, one unordered and one ordered, and no `meta`. Source: the answer of the test note.
<!-- SECTION:NOTES:END -->
