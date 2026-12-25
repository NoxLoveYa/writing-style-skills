---
name: writing-dialogue
description: "Lines for game characters: NPC dialogue, barks, quest text, tutorial lines, shop and item text. Finding the character in the project first, a short character card, one job per line, variants, subtext, the swap test, text box limits, localisation, age rating and platform filters, and handing over in the project's own format. Use when a character in a game says something or an object is described."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# Dialogue for games

Pointers, not rules. A line belongs to one character, in one place, at one moment. The player came to play, so it is short.

The character does not speak in the user's voice. Leave `my-voice` closed unless they ask for a character based on themselves.

## Find the character first

Search the project for the name and the id. Look at names, lore, quests, existing lines in every language file, the model and its animations,
the place where they stand, and what the player has just done when they meet. List what you found, with paths:

```text
Ilse, potion seller
  role          data/npcs/ilse.json:3
  lines so far  locale/en.csv:212-219   short; never says please
  looks         models/ilse.glb         apron, ink on two fingers
  place         scenes/market.tscn      stall beside the tax office
  just before   quests/q04.json         player brought back a ledger
  not found     why she stays in this town
```

The ink and the tax office are already half a character. Existing lines win over your idea; if they contradict each other, ask.

## Little there? A card

Five lines, with everything you made up marked. Show it before you write forty lines.

```text
Ilse
  wants          to sell the stall and leave before the audit   [invented]
  to the player  takes them for an inspector, so too helpful    [invented]
  knows / not    every debt in the market / that q04 cleared hers
  speech         3 to 8 words; "legal", "receipt"; never "sorry", never a greeting
  contradiction  cheats on tax, never on a dose                 [invented]
```

**Want** drives the lines: an antagonist wants something that is in the player's way, and has reasons. **What they do not know** keeps them from
explaining the plot. Two habits of speech are plenty; a dialect in every word is tiring and hard to translate.

## Write

- **One job per line:** tell, ask, warn, tempt, refuse, react. Two jobs, two lines.
- **Say less than they mean.** People talk about the shelf when they are afraid of the audit.
- **Answer past the question.** Somebody with a plan of their own rarely replies word for word.
- **The instruction stays plain.** If the character is oblique, the quest log or the button prompt says exactly what to do.
- **Notice the player:** what they carry, did or broke. It is worth more than lore.
- Plan first meeting, repeat, idle, success and failure from the start.

Variants, barks, lengths, translation, ratings and formats: `references/line-craft.md`.

### Examples, all invented

> **Flat:** Welcome, traveler! I sell the finest potions in all the land.
>
> **Ilse, first meeting:** Everything on this shelf is legal. The shelf below is also legal. Don't look at the shelf below.
>
> **Repeat:** You again. With a bag. Inspectors have bags.
>
> **After a purchase:** You paid. Inspectors never pay.

> **Flat:** Wolves are attacking my farm! Please kill 5 wolves.
>
> **Dorrit, fence mender:** Five, at the north fence. My son counted. He counts when he's scared.
>
> **Quest log:** Drive off the wolves at the north fence (0/5)

Dorrit never says that she is worried. The log does the explaining, so she does not have to.

## Check

- **Swap test:** give the line to another character in the same scene. Still fits? It is not finished.
- **Read-aloud test:** ask the person to say it. Where they stumble, the sentence is too long.
- **Cover the name.** Can you tell who speaks from three lines?
- **In the box:** the longest line, in the real font, in the longest language you have.
- **The tenth time:** would you still want to hear it?
- **True in the game:** nothing the character cannot know yet, no feature that does not exist.

Give two or three candidates for the lines players will hear most, with different ideas in them. The person picks.

## Hand over

In the format the project uses already: same file, same key pattern, speaker, language columns. Add new keys; do not rename old ones. Say what
is invented, which lines need a trigger that does not exist yet, and what you did not test in the game.

If the game goes to Steam or itch.io, tell the person that lines written with AI belong in the AI disclosure there.

`human-writing`, if installed, can run last. The character's habits win over its list.
