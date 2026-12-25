# Line craft

Numbers with `(?)` are guesses. The project's text box, engine and existing lines decide.

## Variants

| Moment | Job | How many `(?)` |
|---|---|---|
| First meeting | who they are, what they want from the player | 1, never again |
| Repeat | shorter; shows that they remember | 2-3 |
| Idle | what they do when nobody asks | 3-5 |
| After success | what changed for them, not "thank you, hero" | 1, then a new repeat line |
| After failure | useful or human, never mocking the tenth time | 2-3 |
| Refusal | why not, and what would change it | 1-2 |
| Player did something else first | proof that the game noticed | 1 per big event |

Pick the most specific line that is true, and fall back to a general one. "You came in the rain, with my ledger" beats "you came with my ledger",
which beats "you came". Valve writers described such a rule system, and small games can do it with a sorted list of conditions.

Big story lines are said once. Small ones may come back when the player has had time to forget them; in Hades that was after 20 to 30 attempts.

If a line may be cut off by a fight, put the news in its first words.

## Barks

A bark answers a question the player has right now: did they see me, is it over, can I go in there? Write that question above the set.

- 2 to 6 words `(?)`, information first. The player hears it while doing something else.
- Several takes per trigger, more for the frequent ones: 3 for rare, 10 for constant `(?)`. Never the same twice in a row, and pauses in between.
- The funnier the line, the sooner it wears out. Give jokes to rare triggers, plain words to constant ones.
- Keep the information the same in every take, and change the thought behind it.

> **Trigger:** guard loses sight of the player. **Question:** am I safe?
>
> **Flat:** Where did he go? / He's gone! / I lost him!
>
> **A guard who hates cellars:** Lost him. / Not going down there. / I'll check the lit side. / Cat. Big cat. / Gone. Good. I mean, gone.

All five say "safe for now", and the last two are for the rare slot.

## Subtext

Write down what the character means, then a line about something in the room.

> **Means:** I'm lonely, stay.
>
> **Flat:** It gets so lonely in this lighthouse.
>
> **Keeper:** I made tea for two. Habit. It's still hot.

Have them state the feeling itself only at the rare moment when they break.

Also worth a look: names in every line, both people answering exactly what was asked, facts that both know already, a character who describes the way
they talk.

## Tutorials, items, signs

**Tutorial:** the character gives the reason, the interface gives the button. Then a remapped key or a gamepad breaks nothing.

> **Flat:** Press E to pick up the rope!
>
> **Ferryman:** Rope's by your foot. Grab it before the boat remembers it floats.
>
> **Prompt:** [E] Pick up rope

**Item:** what it does, then one detail that raises a question. Two sentences are enough.

> **Flat:** A rusty old sword. It has seen better days.
>
> **Item:** Rusty sword. Someone cut tally marks into the grip and stopped at six.

**Shop:** price and effect are read a hundred times, so keep them plain and in the same order. Character goes into the greeting.

**Signs and notes:** written by someone, for someone. "NO SWIMMING. We mean it this time. - Harbour office"

## Length

- Look up the box: width, lines, font size, whether it scrolls. Count the longest existing line and stay under it.
- No box yet? Two lines of about 40 characters. That is what Xbox recommends for subtitles, and it also works for speech bubbles `(?)`.
- One thought per box. Break where a speaker would breathe, before the surprise and not after it.
- Voiced lines: about 2 to 3 words a second in English `(?)`.

## Translation

- Room to grow: short English strings get much longer. IBM's averages, quoted by the W3C: up to 10 characters become two to three times as long;
  over 70 characters, about 1.3 times.
- **Whole sentences.** Do not glue "You found" + item + "in the" + place. Other languages change order, endings and gender.
- Named variables: `{player} brought back the {item}`. Translators can move them. Plurals need the engine's plural form, not an added "s".
- Do not guess the player's gender. "You" and the name go far; many languages need a second version.
- A note for the translator: who speaks to whom, tone, limit, whether it is a joke. A pun needs permission to be replaced.
- Keys stay the same when a text changes a little. When the meaning changes, use a new key, or old translations will lie.

## Rating and filters

- Find the target rating before you write. PEGI allows no bad language at 3 and mild swearing at 12; strong language belongs at 16. Violence,
  alcohol, gambling and sexual hints count as well.
- Roblox allows no swearing, also not misspelled on purpose, and no pointing to other sites.
- On Roblox, text you do not write yourself has to pass its filter: names typed by players, random words, text from the web, stored text.
  If a line contains `{pet_name}`, filter the name, and check that the line still works when it comes back as `####`.
- Text made by a language model while the game runs is a different risk from lines that somebody has read. Steam asks what guards it.

## Format

Read the nearest existing file and copy its form: CSV, JSON, a dialogue plugin's own format, a Luau table, gettext. Keep the escape signs, the quotes
around commas and the encoding. No form yet? Propose one:

```csv
key,speaker,trigger,en,note
ilse_first_01,ilse,first_meeting,"Everything on this shelf is legal.",takes the player for a tax inspector
ilse_first_02,ilse,first_meeting,"The shelf below is also legal.",
ilse_first_03,ilse,first_meeting,"Don't look at the shelf below.",pause before it; the joke needs it
ilse_repeat_01,ilse,repeat,"You again. With a bag. Inspectors have bags.",
```

Godot reads a CSV with the key first and one column per language. Any other column needs a name that starts with an underscore, such as `_note`.
Load the file once in the engine before you hand over forty lines, or say that you did not.
