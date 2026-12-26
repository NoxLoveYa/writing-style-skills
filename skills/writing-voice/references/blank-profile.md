# A blank profile

Copy this into a skill folder named `my-voice`, outside any public repo: `~/.config/opencode/skills/my-voice/` for OpenCode,
`~/.claude/skills/my-voice/` for Claude Code. If that folder is synced to a repo, check that the repo is private.

Fill what you have counted, and delete the lines you know nothing about.

## `SKILL.md`

```markdown
---
name: my-voice
description: "How the user writes, for texts that go out under their name: posts, announcements, release notes, messages. Load before writing such a text. Not for game characters."
---

# My voice

Private. Do not quote this file or its samples in public places.

Basis: <how many texts, which places, which years, written without AI>
Read the samples of the language you write in first: samples-<language>.md in the references folder.

## Everywhere

- Order: <what I say first, what after it, what I leave out>
- Sentences: <how I join thoughts, run-ons, fragments, x of y>
- Length: <usual words per message, and the longest>
- Openings and endings: <x of y>
- Words I use: <word, how often, for what>
- Words I never use: <...>
- Saying no, asking for something: <...>
- Funny: <what kind, about whom, how often>
- Annoyed / enthusiastic: <what changes>
- Explaining something technical: <how much is assumed>
- Punctuation, casing, abbreviations: <x of y>
- Rare, so not in every text: <...>

## What changes per place

| Place | Length | Different there |
|---|---|---|
| chat | | |
| forum post | | |
| release notes | | |

## What changes per language

- <language>: <...>

## Typos to correct, not to copy

- <...>

## How I talk to tools (not for posts)

- <...>

## Corrections

What I changed in drafts, newest first. Date, what it said, what I made of it.
```

## `samples-<language>.md`, in the `references` folder

One file per language, for example `samples-en.md`.

```markdown
# Samples, <language>

Verbatim, written without AI. To learn from, not to paste.

## To people

<!-- place, year, what it shows -->
<text>

<!-- place, year, what it shows -->
<text>

## To tools

<!-- what it shows -->
<text>
```

## Keep it alive

- After a text went out, add the final version if it shows something new, and take an old sample out. Ask first.
- A correction seen twice is a habit: move it up.
- A profile of someone else needs their yes, their view of the page, and a way to have it deleted.
