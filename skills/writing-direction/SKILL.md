---
name: writing-direction
description: "Load this before you write or rewrite any words a player or a reader will see, even a single line or a small part of a coding task: NPC dialogue, barks, quests, tutorial, item and sign text, a Discord message, Reddit or X post, announcement, devlog, release notes, README or store page. Also for 'write it like me', 'make it human' or 'it sounds like AI'. Start here: it finds who speaks, to whom and where it is read, gathers the facts, picks the voice, and names the one or two hidden skills to load next (`writing-dialogue`, `writing-posts`, `writing-voice`). Not for button labels, error messages, code comments or commit messages."
metadata:
  writing-style-skills: true
---

# Writing direction

**Say it the way the speaker would say it out loud to the person in front of them, in one go.** Start with the point and stop once it is made.

- **Smooth** means that the words connect, with "so", "but", "because" or by simply running on. It does not mean polished.
- **Short** means that fewer things are said. Chopped sentences only make it sound like a machine.

So find out who is speaking before the first sentence, or it comes out in the average voice of every text you have read.

Order of say: the person's words, their voice profile or the character's existing lines, the project's approved texts, the skill page, then your
own taste.

## A short way of working

1. **Read the request.** What is it for, and what happened that makes someone write it today?
2. **Name it in one line:** who speaks, to whom, where it is read, what the reader should do or feel.
   - "The developer, to other developers on a forum, about the crowd bug; they should want to answer the question at the end."
   - "Ilse, who sells potions beside the tax office, to a player she takes for an inspector; the player should notice that she is nervous."
3. **Gather** before you write, and open the files.
4. **Pick the voice.**
5. **Load** one or two pages from the table.
6. **Draft** by saying it. When the tone is a guess, bring two openings and let the person choose.
7. **Check**, see the end.

A one-line fix needs steps 2 and 7.

## Find the page

| They say | Load |
|---|---|
| in my voice, like me, that does not sound like me, learn how I write | `writing-voice` |
| a message to friends, Discord, Reddit, X, devlog, announcement | `writing-posts`, plus `writing-voice` |
| changelog, release notes, README, store page, patch notes | `writing-posts` |
| NPC, dialogue, bark, quest, shopkeeper, villain, companion | `writing-dialogue` |
| tutorial line, item description, sign, loading tip | `writing-dialogue` |
| a trailer line or a post spoken by a character | `writing-dialogue` for the voice, `writing-posts` for the place |

Words that fit several texts:

- **"Make it human"**: usually their own voice, sometimes only plainer and more spoken.
- **"More character"**: more of what this person would bring up, seldom more quirks.

If a wrong guess wastes real work, ask once, with two sample sentences. Otherwise choose, and say so in one line.

## What to gather

| For | Look at |
|---|---|
| a post or a note | changelog, commits since the last release, README, open issues, screenshots, the last three posts |
| a character | names, lore, quests, existing lines, model and animation, the place, what the player has just done |
| any text | who approved the texts that are already there, and in which language they were written |

**A fact is missing?** Leave it out and say what is missing: "I found no release date in the repo, so the post names none." Never
invent numbers, quotes, dates or feelings. In fiction you may invent, as long as it is marked as new.

## Pick the voice

| Speaker | Voice |
|---|---|
| the user | their private `my-voice` skill if it exists, else samples: `writing-voice` |
| a project or a team | its approved texts; copy their habits, not their sentences |
| a character | the lines it already has, then a character card: `writing-dialogue` |
| nobody in particular | plain: say the thing, in the reader's words, and stop |

A character never borrows the user's voice, and the user's post never sounds like the game's narrator, unless they ask for it.

No profile and no samples? Write it plain and say in one line that it is not in their voice yet.

## Check

- **Say it out loud in one breath**, a long text one paragraph at a time. If it sounds like a trailer, a riddle or a product page, write it again
  more plainly.
- Would the speaker bother to say each of these things to this reader? Cut the rest, and any warm-up.
- Read it beside two or three real lines by the same speaker, and name what differs.
- Is every fact in the project or in the person's words?
- Say what you guessed. The speaker decides whether it sounds right.

Last, if it is installed, run `human-writing` (https://github.com/NoxLoveYa/opencode-agents), which lists typical AI habits. The speaker's real
habits win over that list.
