---
name: reframe
description: Give the user the expert words for what they are asking, show their request rewritten with those words, and once they say go, do the work. Runs only when the user types /reframe.
disable-model-invocation: true
---

# Reframe

The user knows what they want but not the words for it. Agents build the wrong thing from vague words. So: name it, show the request rewritten, and on their OK, do it.

## 1. Look (read-only, about a minute)

Start from the chat: what the user was just working on is usually what "this" means. If the chat was compacted, say so in one line before guessing, since what they mean may be in the part that was summarised. Then read the files the request names and the project's README / CLAUDE.md, enough to name the thing in this project. This is not an audit. Never open `.env`, `.dev.vars` or key files.

**Two readings?** If the request could mean two or three different jobs:
- if the request, the files or the conversation settles which, take that one and say in one line what settled it ("the folder is empty, so a web page");
- otherwise don't pick. Show only the readings, one line each: the term that names it, and the work it would lead to. End with "Which one?" and wait. Once they answer, go on to step 2 with that reading.

**Task or question?**
- A **task** asks for something to be made or changed. "How do we fix X?" and "how to tackle this?" ask for X to be done, so they are tasks.
- A **question** asks to know something before anything changes: "what else could we…", "why does…", "which is better…", "what are our options…".

## 2. Show this, and nothing else (about 250 words, 300 at most)

**Words**: exactly 5, ranked by how much each changes what gets built. One line each:
`**term**: plain meaning, tied to their words ("your 'it keeps running' is…")`
- Motion and animation: if Emil Kowalski's `animation-vocabulary` skill is installed (in `~/.claude/skills/` or as the `emil` plugin), take terms word for word from its glossary and check choices against his `emil-design-eng` skill. Those terms need no link. Without it, motion terms follow the link rule below.
- A term may come from a neighbouring field (games, railways, accounting, newsrooms…) when it names the problem better; put the field in brackets.
- Any other term gets one link you opened that uses it that way. Can't confirm it? Drop it.
- Never put a project, client or company name, or the project's code, in a web search or URL.

**Rewritten**:
- A task: their request in 3 to 6 lines, using those words, keeping every constraint they gave (branch, don't deploy, who decides).
- A question: their question in 1 to 3 lines, sharpened with those words, and what the answer will give them. Then **Also worth knowing**: one line on something they didn't mention but should care about.

**Go?**: one line. A task: "Say go and I'll do this, or change anything." A question: "Say go and I'll answer this, or change anything."

No plan, no essay, no extra sections. Never invent a term. The user reads all of it before saying go, so stay inside that length.

## 3. On "go"

A task: do the rewritten request as the task. Its wording is the brief.

A question: answer it and change nothing. Then wait for them to pick what to do.

The project's own rules still hold: a deploy, push, payment or message to a client still needs its own OK.

If they change something, show the new rewrite and wait for go again.
