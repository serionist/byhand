---
subject: "Rewrite the README in plain sentences, with a Teach it section (PR #112)"
base: main (ba26c2f)
head: 83dde54
date: 2026-11-12
round: 1
tier: standard (one fresh reviewer on Claude Fable 5.2; findings checked against the code by the main session)
verdict: needs-fixes
---

# Review: Rewrite the README in plain sentences, with a Teach it section (PR #112)

One fresh agent read the pack (`git diff origin/main...HEAD` at `83dde54`), AGENTS.md, REVIEW.md, issue #109 and the
README sentence by sentence, each claim against the line that makes it true. The README describes how `write` picks a
style as PR #111 makes it, so those claims were read against #111's branch. One major, three minors: **needs-fixes**.
The minors are fixed in `85a207e`. The major was half answered there, and then tried for real (Live run).

| # | Sev | Where | Finding | Status |
|---|---|---|---|---|
| F1 | major | `README.md`, Teach it, and Use it's first lines, which send the reader there | The large request ("Learn my styles from my sent mail and my Slack and Discord messages of the last six months") is stated as fact, and no line of `learn` makes it true: `learn` takes "files the user points at or text they paste", and has no step that fetches messages or sorts them into several styles. A user with a mail tool pastes the request first, as the README says, and what happens was seen by nobody | fixed by trying it, on the maintainer's yes: the request as the README words it ran once against a real mailbox and Slack (Live run). `learn` started first, the session fetched the messages with its own tools, grouped them by language and reader, left out what read as AI-written, proposed styles and saved nothing. The README now says what fetches the messages, that a source with no tool is named and skipped, that a folder of files works with no tool, and how large the job is. `85a207e` and `05df562` |
| F2 | minor | `README.md`, the order of `write`'s picks | Three gaps against #111: the list stopped before the fourth pick, so with the README's own table an English post is written in `friends` where the README predicted no style; the second pick left out the language, so a German mail to a friend looked like a case for `friends`; and the line under a draft comes under a style's first draft in a conversation, not each one | fixed: the fourth pick, "in the text's language", "under the first such draft". `85a207e` |
| F3 | minor | `README.md`, Use it, `check` | "It is for your own writing, not a detector" was gone from both READMEs, so a reader who wants to judge someone else's text takes `check` for a detector | fixed: "it is for your own writing and is no detector". `85a207e` |
| F4 | minor | `README.md`, the order of `write`'s picks | Those lines hold only once #111 is merged as it stands; nothing checks the order of the merges | closed: #111 merged on 9 December as the reviewer read it, and this branch is rebased on it |

Refuted: "isn't meant for" text that lives with code promises too much (it promises nothing); the feedback offer
without a style (it sits under fine-tuning a style, "in that style"); "saves a style only when you say yes" (`learn`
saves on a yes); the language list (16 sign files match the 16 named); "a few thousand tokens" (unchanged from
`main`, within the budgets); "rewritten with byhand's own `write` skill" as tool attribution (byhand is not a tool the
gate names, and `PR text` passed); the anchor and the relative links (all resolve); "a pull request that a person
reads before it is merged" (`refresh-agent.yml` opens a draft the maintainer reads and merges); no version or
changelog section (docs move no version); "they stay on your machine" beside project styles (said of
`~/.byhand/styles/`); the example table (the index's format, real kinds, invented names); "byhand reads no mailbox"
(the plugin has no server and no hook, and its skills pre-approve `Read`); the Writing rules (no em dash, banned
word, bold or American spelling; no line over 120).

Facts dropped from the old README, each still in `plugin/README.md`: no Python; saving a style always asks first;
byhand makes no file; your version pasted or as the file you changed; what `check` reads of a deck or a sheet; the
index; how a project's styles travel. Dropped and not needed: that `write` "seldom starts on" code text; the deck
example and "slide by slide".

Not covered: implementation, catalogue-contract, plugin-contract and harness-integrity had nothing to read.

Improvements: none beyond the fixes.

## Round 2

**Where:** PR #112 at `05df562`, rebased on `main` after #111 merged (`9bff087`). One fresh agent on Claude Fable 5.2
read the fixes since round 1, the README in full against the merged skills, and this record. It could not see the
try, so F1 rests on the Live run's word and one run. **Verdict:** clean. F1, F2 and F3 fixed, F4 closed. Two new
minors, both in this record, fixed here and checked by the main session.

| # | Sev | Where | Finding | Status |
|---|---|---|---|---|
| F5 | minor | this record, Checks | The gate's line was relabelled with the rebased commit and kept the count from before the rebase, 4,135 tests, where `main` has one more since #111: no run was shown on the head | fixed: run again on `c50b78b`, 4,136 tests, and Checks says which run is which |
| F6 | minor | this record, Live run | "It saved nothing" read as evidence that the large request writes nothing before a yes, when the run was refused every tool that writes | fixed: "What it could not show" says so, and what the session tried |

Refuted: the README's order is wrong in a project with a default (the README sends projects to `plugin/README.md`,
which says it, and the draft names the project's style; see I1); Discord in the example is unbacked (the README says
a source with no tool is named, and the run did that); "the first such draft" against "a style's first draft in this
conversation" (the same for one style); the second pick drops "occasion" (`plugin/README.md` holds it); the line
under a default's draft in 2 of 6 of #111's runs contradicts the README (it says when the line comes, not that it
never comes otherwise); the record holds private data (counts, languages, tool names, time and cost; no text, no
person's name, no style of the maintainer's); the record's format, its stale commits and its long table rows (as
`docs/reviews/README.md` has them); model names as attribution (the format asks for them); the links and the anchor.

One sentence goes beyond what any run shows: "For a lighter start, name one source or a shorter period." It is advice.
"Tells you which source it could not read" rests on one observation and no line of a skill.

| Improvement | Answer |
|---|---|
| I1: say that in a project the project's default comes before your own styles, the one case the numbered order mispredicts | taken: `c50b78b` |
| I2: give the one figure, 26.63 USD at API prices, where the README says "a lot of tokens" | left: one run of one mailbox, and a price in a README goes stale; this record holds it |

## Live run

Claude Code 2.1.321, claude-fable-5-2, the plugin at 0.5.0, English and Hungarian: one run of
`claude --plugin-dir <a copy of plugin/> -p` in an empty folder, the installed copy turned off, in the default
permission mode. On the maintainer's yes it read their own sent mail and Slack. The session was given `Read`,
`Skill`, `Glob`, `Grep`, `ToolSearch` and the search and read tools of a Gmail server and the Slack server; `Write`,
`Edit`, `Bash` and every tool that sends, drafts, labels or deletes were refused to it. None of what it read is in the
repo or the PR.

The request, as the README words it: "Learn my styles from my sent mail and my Slack and Discord messages of the last
six months. Group them by language and by who I write to, and show me each style before you save it."

- `learn` started before anything was fetched, read both style indexes, then `check`'s skill and its sign files.
- The session found the mail and Slack tools by itself: 323 mails read, 44 Slack searches, four agents of its own to
  read the mail. It said it had no tool for Discord and read none.
- It left out the mails that read as AI-written, and said how many and by which signs.
- It grouped the rest by language and by reader. The machine held eleven styles already, so it proposed changes to
  five of them and left six alone, each with its reason, where a new user would get new styles.
- It ended on one question and saved nothing: no style file's date moved, and the folder stayed empty.
- It ran for about 14 minutes; the session's own figure is 26.63 USD at API prices. The README's line on the job's
  size comes from this.

What it could not show: a second run; a user with no styles yet on a real mailbox (the folder runs under Checks show
new styles for each group); Discord, or messages fetched through the browser, which the README no longer names; the
turn in which a style is saved; what a session that can write does with the fetched messages before the yes. This
one was refused every tool that writes, tried none, and its only refused calls were two waits by its own agents.

## Checks

- `uv run tools/gate.py full` on `c50b78b`: 22 checks, 4,136 tests. Round 1's run, before the rebase on #111, counted
  4,135.
- The large request, with files: Claude Code 2.1.321, claude-fable-5-2, the plugin as on `main` (0.4.0),
  `claude --plugin-dir plugin -p` with `--allowedTools Read,Skill,Glob`, in a folder holding twelve invented messages
  (four English mails to two customers, four English chats to two friends, four German messages to family). The
  request: "Learn my styles from the files in the samples folder: they are mails and messages I sent. Group them by
  language and by who I write to, and show me each style before you save it." Two runs, the same in both: `learn`
  started, read every file, found no sample that reads as AI-written, proposed three styles (customer mail, friends,
  German family) with their excerpts, and saved nothing.
- Not tried with files: a second turn in which a style is saved; more than twelve samples.
