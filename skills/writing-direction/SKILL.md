---
name: writing-direction
description: "Start here when a text should sound like someone: a post, announcement, release note, README or store page in the user's own voice, or lines for a game character (NPC dialogue, barks, quests, tutorials, item text), or a request like 'write it like me' or 'make it less generic'. Helps find out who speaks, to whom and where it is read, gather the facts from the project, pick the voice, draft and check. Routes to voice profiles, posts and game dialogue."
metadata:
  writing-style-skills: true
---

# Writing direction

**Somebody is speaking.** Find out who before the first sentence. A text without a speaker comes out in the average voice of every text
you have read, and people notice.

**Nothing here is a rule.** Order of say: the person's words, their voice profile or the character's existing lines, the project's approved
texts, the skill page, then your own taste.

## A short way of working

1. **Read the request.** What is it for, and what happened that makes someone write it today?
2. **Name it in one line:** who speaks, to whom, where it is read, what the reader should do or feel.
   - "The developer, to other developers on a forum, about the crowd bug; they should want to answer the question at the end."
   - "Ilse, who sells potions beside the tax office, to a player she takes for an inspector; the player should laugh and still buy."
3. **Gather** before you write. Open the files, see below.
4. **Pick the voice**, see below.
5. **Load** one or two pages from the table. Rarely more.
6. **Draft.** When the tone is a guess, bring two openings that differ in idea and let the person choose. Then the rest.
7. **Check** against real lines by the same speaker, see the end.

A one-line fix needs steps 2 and 7.

## Find the page

| They say | Load |
|---|---|
| in my voice, like me, that does not sound like me, learn how I write | `writing-voice` |
| Reddit, Discord, X, devlog, announcement, launch post | `writing-posts`, plus `writing-voice` |
| changelog, release notes, README, store page, patch notes | `writing-posts` |
| NPC, dialogue, bark, quest, shopkeeper, villain, companion | `writing-dialogue` |
| tutorial line, item description, sign, loading tip | `writing-dialogue` |
| a trailer line or a post spoken by a character | `writing-dialogue` for the voice, `writing-posts` for the place |

Words that fit several texts:

- **"Make it human"**: whose human? Usually their own voice, sometimes only fewer AI habits.
- **"Professional"**: exact and calm, or formal? Most people mean the first.
- **"Funny"**: the speaker is joking, or the speaker is serious and the situation is funny?
- **"Short"**: fewer facts, or the same facts in fewer words?

If a wrong guess wastes real work, ask once, with two sample sentences. Otherwise choose, and say so in one line.

## What to gather

| For | Look at |
|---|---|
| a post or a note | changelog, commits since the last release, README, open issues, screenshots, the last three posts |
| a character | names, lore, quests, existing lines, model and animation, the place, what the player has just done |
| any text | who approved the texts that are already there, and in which language they were written |

**A fact is missing?** Leave it out and say what is missing: "I found no release date in the repo, so the post names none." Invented player
numbers, quotes, dates and feelings are worse than a gap. In fiction you may invent, as long as it is marked as new.

## Pick the voice

| Speaker | Voice |
|---|---|
| the user | their private `my-voice` skill if it exists, else samples: `writing-voice` |
| a project or a team | its approved texts; copy their habits, not their sentences |
| a character | the lines it already has, then a character card: `writing-dialogue` |
| nobody in particular | plain: say the thing, in the reader's words, and stop |

Two voices do not mix. A character never borrows the user's voice, and the user's post never sounds like the game's narrator, unless they
ask for it.

No profile and no samples? Write it plain and say in one line that it is not in their voice yet.

## Check

- Does the first sentence say something, or does it warm up? Cut the warm-up.
- Could a stranger with another project send this text unchanged? Then the facts are missing.
- Read it beside two or three real lines by the same speaker, and name what differs.
- Is every fact in the project or in the person's words?
- Say what you guessed. The speaker decides whether it sounds right, not you.

Last, if it is installed, run `human-writing` (https://github.com/NoxLoveYa/opencode-agents), which lists typical AI habits. The speaker's real
habits win over that list: if they do write in threes or end on exclamation marks, those stay.
