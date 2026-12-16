---
id: TASK-10
title: Propose raw-md-adapter
status: In Progress
assignee: []
created_date: '2026-12-16T21:05:00Z'
updated_date: '2026-12-16T22:32:00Z'
labels: []
dependencies:
  - TASK-6
references:
  - openspec/changes/raw-md-adapter
parent_task_id: TASK-9
type: docs
ordinal: 10000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Propose the OpenSpec change `raw-md-adapter`: proposal, specs, design and implementation plan, with the decisions of the change.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Proposal: openspec/changes/raw-md-adapter/proposal.md on spec/raw-md-adapter states why the first resource adapter comes after inline-rich-md, names the new capability raw-markdown-links, declares that no planned capability changes and excludes other hosts, web page links, non-Markdown files and notex-adapter; verify by reading the file and running openspec validate raw-md-adapter
- [ ] #2 Specs: specs/raw-markdown-links/spec.md under the change holds 8 requirements with 30 scenarios, each stated as SHALL for the Telegram user, the operator or the developer, with an invariant where a branch would be longer and WHEN/THEN scenarios, without internal names; verify with openspec validate raw-md-adapter --strict and a read of the file
- [ ] #3 Design: design.md shows the adapter in the system (C4Context), the components (C4Component), the run of a read (sequenceDiagram) and the lifecycle of a read (stateDiagram-v2) as inline Mermaid, states the contract and check of each component, records the host and Telegram facts with sources and links decisions 17 to 22; verify by reading design.md, checking that each linked decision file exists and that grep -c 'status: proposed' design.md prints 0
- [ ] #4 Tasks: tasks.md lists four stages in dependency order whose twelve checkboxes each name a component and a check, and lands the tests and docs in the stage that owes them; verify by reading tasks.md against design.md and running openspec status --change raw-md-adapter
- [ ] #5 decision-17 Claim raw links by file host and file name: decision-17 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #6 decision-18 Resolve relative links against the address of the document: decision-18 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #7 decision-19 Locate link destinations with a Markdown parse: decision-19 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #8 decision-20 Title the result with the first heading, else the file name: decision-20 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #9 decision-21 Deliver a long file in part and read it no further than a bound: decision-21 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [ ] #10 decision-22 Name the kind of problem, not the detail: decision-22 on the branch is proposed and becomes accepted, or is replaced, before implementation starts; verify with backlog decision list --plain
- [x] #11 Open question, web page link of a file: the adapter reads raw links only and a user copies the Raw link (decision-17); the owner confirms this, or asks for the web page link through its raw redirect; verify the recorded answer under Open questions in the implementation notes of this task
- [x] #12 Open question, a second raw file host: only the raw file host of GitHub is claimed (decision-17); the owner confirms that another host comes as its own change through raw-markdown-links, or names a host for this change; verify the recorded answer under Open questions in the implementation notes of this task
- [x] #13 Open question, HTML headings: a file whose headings are HTML tags is titled with its file name (decision-20); the owner confirms this, or asks that HTML headings count; verify the recorded answer under Open questions in the implementation notes of this task
- [x] #14 Open question, the parser dependency: decision-19 adds mdast-util-from-markdown and keeps the message feature without a parser; the owner accepts the dependency, or chooses the regular-expression alternative of the record; verify the recorded answer under Open questions in the implementation notes of this task
- [ ] #15 Revision: decision-17 is replaced by a decision that lets the adapter read every link whose resource is a Markdown document, on any host, and the specs and design follow; verify with backlog decision list --plain and openspec validate raw-md-adapter --strict
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Proposal of `raw-md-adapter` on branch `spec/raw-md-adapter`, worktree `worktrees/spec-raw-md-adapter`. Commits: proposal `f181612`, specs `886de64`, design `ac8bf09`, tasks `2e38817`, decisions `acb7693`. `openspec validate raw-md-adapter --strict` passes and `openspec status --change raw-md-adapter` shows 4/4 artifacts.

Artifacts: `proposal.md` (why the first resource adapter comes after the message feature, the new capability `raw-markdown-links`, no modified capability, exclusions); `specs/raw-markdown-links/spec.md` (8 requirements, 30 scenarios: the raw link read, the claim of complete links only, the file as stored, links that work in the chat, the title, a long file in part, the five reasons of a failure, the stop at the abort); `design.md` (C4 context and component diagrams, sequence diagram of a read, state machine of a read, platform facts with sources, component contracts and checks, six decisions linked, risks); `tasks.md` (4 stages, 12 checkboxes); `backlog/decisions/decision-17` to `decision-22` on the branch, all proposed.

---
Deviations:
- No remote exists, so no pull request was opened and the task stays `In Progress`.
- The change was planned in parallel with `notex-adapter`: the six decisions were written inside design.md during the run and became Backlog records after both runs; design.md links the records and holds no inline entry.
- The capability is new. No main spec exists before `telegram-bot-server` and `inline-rich-md` are archived, so `resource-adapters` and `rich-md-from-links` are implemented, not modified. The contract of decision-15 carries everything this adapter needs; no gap to report.
- The commits of the proposal and of the specs were redrafted once to add a body, after the convention of the earlier changes was read; the content of both artifacts did not change.
- `https://core.telegram.org/bots/api/rich-messages` answered "Page not found" from this network on 2026-12-17; the section was read as `#rich-messages` of the full page https://core.telegram.org/bots/api (Bot API 10.5).
- How Telegram renders a link destination without a scheme in a rich message was not verified by experiment: no bot was run for this proposal. decision-18 rests on the contract, which requires absolute links.
- The four Mermaid blocks of design.md were parsed with Mermaid 11 in a directory outside the repository and all four parse; none was rendered to an image. The notation-discovery catalogue was left unchanged.

---
Open questions for the owner:
- decision-17 to decision-22 are proposed. Accept or replace them before implementation starts.
- decision-4 (specification conventions) remains proposed and this change follows it.
- Web page link of a file: the adapter reads raw links only, so a user copies the link of the Raw button. Confirm, or ask for the web page link through its `?raw=true` redirect (the third alternative of decision-17).
- A second raw file host: only `raw.githubusercontent.com` is claimed, so that no Telegram user can make the server request an arbitrary address. Confirm that another host comes as its own change through `raw-markdown-links`, or name a host for this change.
- HTML headings: a file whose headings are HTML tags gets its file name as title (decision-20). Confirm, or ask that HTML headings count.
- The parser dependency: decision-19 adds `mdast-util-from-markdown` and keeps the message feature without a parser. Accept, or choose the regular-expression alternative of the record.

---
Verified facts (2026-12-17).

The raw file host of GitHub, `raw.githubusercontent.com`, by direct requests:
- A `.md` file answers 200 with `text/plain; charset=utf-8`, `content-length`, `accept-ranges: bytes` and `cache-control: max-age=300`. Source: https://raw.githubusercontent.com/grammyjs/grammY/main/README.md
- A missing file and a missing revision answer 404, `text/plain`, with the body "404: Not Found". `HEAD` works as a revision. The query string and the fragment of a raw link change nothing. An empty path segment redirects to the canonical path.
- `http://` redirects once to `https://` on the same host. `github.com/<owner>/<repo>/raw/<ref>/<path>` redirects once to the raw host and `blob/<ref>/<path>?raw=true` twice; the blob page without it is `text/html`.
- A file without an extension answers `text/plain`; an image answers `image/png`. "GitHub blocks files larger than 100 MiB." Source: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- A private repository answers 404 to a request without credentials, and the host answers 429 to unauthenticated requests in bulk. Community reports, no official statement. Sources: https://stackoverflow.com/questions/61142919, https://github.com/orgs/community/discussions/157887
- The file name extensions that mark Markdown: `.md`, `.livemd`, `.markdown`, `.mdown`, `.mdwn`, `.mkd`, `.mkdn`, `.mkdown`, `.ronn`, `.scd`, `.workbook`. Source: https://github.com/github/linguist/blob/master/lib/linguist/languages.yml

Telegram, official Bot API documentation, Bot API 10.5, section "Rich messages" (https://core.telegram.org/bots/api#rich-messages):
- Rich Markdown takes `[inline URL](https://t.me/)`. "Supported rich message HTML tags are parsed as described in Rich HTML style" inside it, and rich HTML takes `<a href="https://t.me/">inline URL</a>`.
- `<a href="#chapter-1">in-document link</a>` with its `<a name="chapter-1"></a>` anchor: a destination that starts with `#` leads inside the message. "Links mailto:..., tel:..., and tg://user?id=... are rendered as e-mail links, phone links, and inline mentions respectively. Other supported links are rendered as regular inline links." The page states no outcome for a destination without a scheme.
- "Telegram clients will display an alert to the user before opening an inline link ('Open this link?' together with the full URL)."
- "Media can be specified only as a separate block." "Media blocks support only HTTP and HTTPS URLs." "Media type is determined by the MIME type and the URL of the media."
- "Rich Markdown is compatible with GitHub Flavored Markdown where possible and can contain arbitrary HTML." "Markdown isn't parsed inside block HTML tags other than <details>, <tg-collage> and <tg-slideshow>."

Runtime and library, experiments on 2026-12-17 in a directory outside the repository:
- Bun 1.4.5: `fetch` follows redirects by default and reports the final address in `response.url`; `redirect: "manual"` answers the 3xx itself; a body arrives in chunks that may exceed any bound by themselves (a 1000-byte body arrived as one chunk); the body read of an aborted request throws `AbortError`; an unreachable host rejects with `TypeError`.
- `mdast-util-from-markdown` 2.1.0, the current version on npm, on Bun 1.4.5: `link`, `image`, `definition` and `html` nodes carry offsets into the source and the decoded `url`; a code block and a code span yield no link node; an in-document link is reported with the url `#title`, which is why in-document links are excluded from the resolution; a table row is read as a paragraph without the GitHub extensions and its link is found. Sources: https://github.com/syntax-tree/mdast-util-from-markdown, https://npmjs.com/package/mdast-util-from-markdown
- Mermaid 11 parses the four diagrams of design.md: two C4, one sequence, one state diagram.

---
Answer of the owner, 2026-12-17, to the open question on a second raw file host: the addresses an adapter reads become a setting of the adapter that the operator configures. The research on how extensions are loaded and configured (TASK-17) comes first; decision-17 is replaced with its result, together with the settings of an extension in `telegram-bot-server`.

---
Update of the owner, 2026-12-17, to the question on the hosts an adapter reads; it replaces the answer recorded above: the adapter reads every link whose resource is a Markdown document, on any host. `raw.githubusercontent.com` was an example only, and no setting of hosts is planned. Decision-17 is replaced accordingly.

Answers of the owner, 2026-12-17, to the remaining questions: a web page that shows a file is not a Markdown resource and is not read. The parser dependency (decision-19) and the title rule for HTML headings (decision-20) are parts of their decisions and need no separate answer.
<!-- SECTION:NOTES:END -->
