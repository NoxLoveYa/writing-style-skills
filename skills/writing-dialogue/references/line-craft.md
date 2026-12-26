# Line craft

Numbers with `(?)` are guesses. The project's text box, engine and existing lines decide.

## Variants

| Moment | Job | How many `(?)` |
|---|---|---|
| First meeting | what this person would say to a stranger who walks up | 1, never again |
| Repeat | shorter; shows that they remember | 2-3 |
| Idle | what they do when nobody asks | 3-5 |
| After success | thanks the way they would say it, and what it changes for them | 1, then a new repeat line |
| After failure | useful or human, never mocking the tenth time | 2-3 |
| Refusal | why not, and what would change it | 1-2 |
| Player did something else first | proof that the game noticed | 1 per big event |

Pick the most specific line that is true, and fall back to a general one. "You walked all the way here in this rain to bring me my ledger?" beats
"Oh, you found my ledger, thank you!", which beats "Hello again". Valve writers described such a rule system; a small game
can do it with a sorted list of conditions.

Big story lines are said once. Small ones may come back when the player has had time to forget them; in Hades that was after 20 to 30 attempts.

If a line may be cut off by a fight, put the news in its first words.

## Barks

A bark answers a question the player has right now: did they see me, is it over, can I go in there? Write that question above the set.

- What you would really shout to a colleague, usually under ten words `(?)`, information first. A set of nothing but fragments sounds fake.
- Several takes per trigger, more for the frequent ones: 3 for rare, 10 for constant `(?)`. Never the same twice in a row, and pauses in between.
- The funnier the line, the sooner it wears out, so most takes are plain.
- Keep the information the same in every take.

> **Trigger:** guard loses sight of the player. **Question:** am I safe?
>
> **Overdone:** Shadows. Always shadows. / Not the cellar. Never the cellar. / Gone. Good. I mean, gone.
>
> **A guard who hates cellars:** Ugh, I lost them. / Did anyone see where they went? / Forget it, they're gone. / They're probably down in the
> cellar, and I'm not going in there.

All four say "safe for now", and only one mentions the cellar.

## Subtext

Most people say what they mean most of the time. When someone would be embarrassed to say it, write down what they mean, then what they would
really say to get it. The player should still understand it the first time.

> **Means:** I'm lonely, stay.
>
> **Flat:** It gets so lonely in this lighthouse.
>
> **Lighthouse keeper:** You don't have to go yet, do you? I've just put the kettle on.

Also cut names in every line and facts that both know already.

## Tutorials, items, signs

**Tutorial:** the character gives the reason, the interface gives the button. Then a remapped key or a gamepad breaks nothing.

> **Flat:** Press E to pick up the rope!
>
> **Ferryman:** Can you grab that rope for me? We're starting to drift.
>
> **Prompt:** [E] Pick up rope

**Item:** what it is or does, then one thing you would notice if you held it.

> **Flat:** A rusty old sword. It has seen better days.
>
> **Item:** A rusty sword that still cuts rope. Someone has scratched six lines into the grip.

**Shop:** price and effect are read a hundred times, so keep them plain and in the same order.

**Signs and notes:** written by someone, for someone. "Please don't swim here, the ferry can't stop in time. - Harbour office"

## Length

- Look up the box: width, lines, font size, whether it scrolls.
- No box yet? Two lines of about 40 characters. Xbox recommends that for subtitles; it also works for speech bubbles `(?)`.
- That is a limit, not a target. When a sentence does not fit, say less, or let it run on into a second box and break it where a speaker would
  breathe. Do not chop it into fragments.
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
- Steam asks what guards text that a language model makes while the game runs.

## Format

Copy the form of the nearest existing file, with its escape signs, quotes and encoding. No form yet? Propose one:

```csv
key,speaker,trigger,en,note
ilse_first_01,ilse,first_meeting,"Hi, have a look around, everything's got a price on it.",
ilse_first_02,ilse,first_meeting,"And I've got the receipts, if that's what you're here for.",takes the player for a tax inspector; nervous
ilse_repeat_01,ilse,repeat_after_buying,"Oh, you're back! Did the last one work all right?",
```

Godot reads a CSV with the key first and one column per language. Any other column needs a name that starts with an underscore, such as `_note`.
Load the file once in the engine, or say that you did not.
