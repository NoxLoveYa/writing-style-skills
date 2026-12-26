---
name: writing-voice
description: "Load this, after `writing-direction`, when a text should sound like the user or another real person, when a draft does not sound like them, or to learn how they write. Which samples count, how to describe habits with frequencies, how to keep a private my-voice profile, how to write from it without caricature, and how to compare a draft with real samples."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# A person's voice

A voice is a set of habits you can count, and the strongest ones are what someone says first, how much they say, and how they join their
thoughts. Casing and abbreviations come last, and do not make a voice by themselves.

## Whose voice

Your user's own, or that of someone who agreed. Not to pass as somebody else. For "write it like that famous author", ask what they like in
it, use those habits, and sign it as nobody but the user.

By convention the profile is a private skill named `my-voice`: a `SKILL.md` with the habits and one `references/samples-<language>.md` per
language. **Try to load it first.** Never copy it, or lines from it, into a public repo, an issue or a search.

It does not exist? Use texts by them in the request or the project, else ask for five things they wrote themselves, else write plain and say so.

## Which samples count

- Written by them, without AI, and really sent. Not translated, not polished by a colleague, no templates or quoted text.
- **To people and to tools, in two piles.** Orders to an agent or a search box show vocabulary, typos and temper. They do not show how
  someone talks to people.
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
2. Ask what they would say first and where they would stop. Write that in one go, building the sentences the way the samples do.
3. Revise with the profile: order and sentences first, casing last.
4. Use each habit about as often as they do. Something seen once in 500 messages does not belong in every post.

Watch for:

- **Pasted lines.** Samples show how they build a sentence. Their sentences stay where they are.
- **Typos.** Would they fix it if they saw it? Then leave it out. All lower case, or no full stop at the end, is usually a choice.
- **Orders.** "no. redo it, shorter" was for a tool. Do not answer a player like that.
- **Borrowed feelings.** If they never write "thrilled", they are not thrilled now.

### Example, all invented

Odile makes a small ferry game. News first, thoughts joined with "so" and "but", lower case, fault admitted in brackets, "right, so" in 5 of 40
messages.

> **Generic:** We're excited to announce that our save system has been completely overhauled for a smoother experience!
>
> **Caricature:** right, so. saves. right. (my fault!!) (again) (sorry) so yeah. right.
>
> **Closer:** you can quit during a crossing now and everyone's still on board when you come back, I was only saving the boat before (my fault). old
> saves still load but the people you lost are gone, sorry

The opener is missing on purpose: 35 of the 40 messages do without it.

## Check

Put the draft beside three real samples and compare in this order, with numbers where you can: what comes first, how many things are said, how
the sentences are built and joined, words they never use, first and last words, punctuation and casing. Repair the largest difference, look
again. Twice is usually enough `(?)`.

Then hand it over as a draft. In a test with 50 authors, no method made a model's text pass for the author's own, so do not promise it. Ask:
"Which sentence would you never write?" What they change is the best sample there is. Offer to add the final version to the profile.

`human-writing`, if installed, runs last. Habits with a count in the profile win over its list.
