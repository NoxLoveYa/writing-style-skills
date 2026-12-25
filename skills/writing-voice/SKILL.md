---
name: writing-voice
description: "Learn and use a real person's writing voice: which samples count, how to describe habits with frequencies, how to keep a private my-voice profile, how to write from it without caricature, and how to compare a draft with real samples. Use when a text should sound like the user, or when a draft does not sound like them."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# A person's voice

Pointers, not rules. A voice is a set of habits you can count. "Direct and witty" fits half the internet. "Gives the verdict first in 14 of
40 messages" fits one person.

## Whose voice

Your user's own, or that of someone who agreed. Not to pass as somebody else. For "write it like that famous author", ask what they like in
it, use those habits, and sign it as nobody but the user.

By convention the profile is a private skill named `my-voice`: a `SKILL.md` with the habits and one `references/samples-<language>.md` per
language. **Try to load it first.** Never copy it, or lines from it, into a public repo, an issue or a search.

It does not exist? Use texts by them in the request or the project. Else ask for five things they wrote themselves. Else write plain and
say so. Offer to build a profile only when they will need it again.

## Which samples count

- Written by them, without AI, and really sent. Not translated, not polished by a colleague, no templates or quoted text.
- **To people and to tools, in two piles.** Orders to an agent or a search box show vocabulary, typos and temper. They do not show how
  someone greets, thanks or disagrees with a person.
- Several subjects. In one study, samples picked for the same subject as the new text made the author harder to recognise.
- The place and language you will write in. People change between a chat and a README, and again between two languages.
- Five are enough to start; 30 to 50 messages `(?)` give counts worth writing down.

Ask before you read private chats or mail, and leave other people's messages out.

## Build a profile

Count, then describe: `references/building-a-profile.md` has what to look at and a filled example. Copy the blank one from
`references/blank-profile.md`.

Keep **verbatim samples beside the description**. In another study, writing from a description alone did worse than writing with the samples in
every comparison; the description helped when revising.

## Write

1. Read three to five samples `(?)` of the same place and language. Then collect the facts of the new text.
2. Draft with the samples open. Revise with the profile.
3. Use each habit about as often as they do. Something seen once in 500 messages does not belong in every post.

Watch for:

- **Pasted lines.** Samples show how they build a sentence. Their sentences stay where they are.
- **Typos.** Would they fix it if they saw it? Then it is a typo: leave it out. All lower case, or no full stop at the end, is usually a choice.
- **Orders.** "no. redo it, shorter" was for a tool. Do not answer a player like that.
- **Borrowed feelings.** If they never write "thrilled", they are not thrilled now.
- **A new place.** No sample for it? Use the nearest one and say which.

### Example, all invented

Odile makes a small ferry game. Lower case, fault admitted in brackets, "right, so" in 5 of 40 messages.

> **Generic:** We're excited to announce that our save system has been completely overhauled for a smoother experience!
>
> **Caricature:** right, so. saves. right. (my fault!!) (again) (sorry) so yeah. right.
>
> **Closer:** saves are fixed in 0.4.2. if you quit during a crossing, the game forgot your passengers (I saved the boat and not the people in
> it). old saves load fine, the lost passengers are still lost

The last one uses two habits out of three. The opener is missing on purpose: 35 of the 40 messages do without it.

## Check

Put the draft beside three real samples and compare, with numbers where you can: length, first words, last words, punctuation, words they
never use, how much they explain. Name what differs, repair the largest thing, look again. Twice is usually enough `(?)`.

> "Your announcements run 30 to 60 words, this has 140. You never open with a greeting, this does. I cut both."

Then hand it over as a draft. In a test with 50 authors, no method made a model's text pass for the author's own, so do not promise it. Ask:
"Which sentence would you never write?"

What they change is the best sample there is. Offer to add the final version to the profile.

`human-writing`, if installed, runs last. Habits with a count in the profile win over its list.
