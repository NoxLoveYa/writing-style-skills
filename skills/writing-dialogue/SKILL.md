---
name: writing-dialogue
description: "Load this, after `writing-direction`, before you write or change any line a game character says or any text about an object in a game, even one line inside a coding task: NPC dialogue, barks, quest text, tutorial lines, shop and item text, signs. How to find the character in the project first, a character card, lines that sound spoken, habits that sound fake, variants, text box limits, localisation, ratings and filters, handing over in the project's own format."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# Dialogue for games

The character is talking to the player, so write what a person in that spot would say to them, out loud and in one go. Most lines are plain,
and an ordinary line that sounds spoken beats a clever one.

Leave `my-voice` closed: the character does not speak in the user's voice.

## Find the character first

Search the project for the name and the id: lore, quests, existing lines in every language file, the model and its animations, the place where
they stand, what the player has just done when they meet. List it with paths:

```text
Ilse, potion seller
  lines so far  locale/en.csv:212-219   chatty, asks how the last potion went
  place         scenes/market.tscn      stall beside the tax office
  just before   quests/q04.json         player brought back a ledger
```

Existing lines win over your idea; if they contradict each other, ask.

## Little there? A card

A few lines, with everything you made up marked. Show it before you write forty lines.

```text
Ilse
  wants          to sell the stall and leave before the audit   [invented]
  to the player  friendly, but suspects they are an inspector   [invented]
  brings up      whether the potion worked, how much to take    [invented]
  knows / not    every debt in the market / that q04 cleared hers
  speech         whole sentences, says a bit too much when nervous
  quirk, rare    offers to show her receipts                    [invented]
```

**What they bring up** and **how they treat the player** carry most of the character. **What they do not know** keeps them from explaining the
plot. One quirk is plenty, in perhaps one line out of five `(?)`.

## Write

- **Say the thing.** Asked where the mill is, they say where it is. Only someone with something to hide talks around it.
- **Let it run.** People join their thoughts with "so", "but" and "because", and give the reason along with the request.
- **One thing per line**, and then stop.
- **Notice the player:** what they carry, did or broke, when a person would mention it.
- The quest log or the button prompt gives the exact instruction, so the character does not have to.
- Plan first meeting, repeat, idle, success and failure from the start.

Variants, barks, subtext, lengths, translation, ratings and formats: `references/line-craft.md`.

## What sounds fake

Look for these in every draft:

- strings of fragments, two to four words each
- a punchline at the end of every line
- "X. Y. Not Z." patterns
- the same quirk in line after line
- a riddle where a person would simply say it
- clever wordplay in an ordinary moment

> **Overdone:** You again. With a bag. Inspectors have bags. / You paid. Inspectors never pay.
>
> **Ilse, first meeting:** Hi, have a look around, everything's got a price on it. And I've got the receipts, if that's what you're here for.
>
> **Back after buying:** Oh, you're back! Did the last one work all right?
>
> **Selling:** Thanks! Just take half of it at a time, the whole thing will knock you out.
>
> **Idle:** Take your time, I'm here until six anyway.

The receipts come up once. The rest is a seller who cares about her customers.

> **Flat:** Wolves are attacking my farm! Please kill 5 wolves.
>
> **Dorrit, farmer:** There's wolves at the north fence again and I can't leave my son on his own. Could you chase them off for me?
>
> **Quest log:** Drive off the wolves at the north fence (0/5)

> **Flat:** The mill is to the north.
>
> **Tobin, stable boy:** It's just up the road, you'll see it after the bridge. Say hi to my aunt if she's there!

## Check

- **Out loud:** would a real person say this to somebody?
- **Swap test, on the whole set:** read five or more lines together. If any other character could have all of them, add something only this
  one would bring up. A single line may fit anyone: "Yeah, it's 200 for that one" is right as it is.
- **In the box:** the longest line, in the real font, in the longest language you have.
- **True in the game:** nothing the character cannot know yet, no feature that does not exist.

## Hand over

In the format the project uses already: same file, same key pattern, speaker, language columns. Add new keys; do not rename old ones. Say what
is invented, which lines need a new trigger, and what you did not test in the game.

On Steam or itch.io, lines written with AI belong in the AI disclosure: tell the person.

`human-writing`, if installed, can run last. The character's habits win over its list.
