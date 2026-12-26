---
name: writing-posts
description: "Load this, after `writing-direction`, before you write any text that tells people about something: a message to friends, a Discord, Reddit or X post, an announcement, GitHub release notes, a README, a store or game page on Steam, Roblox or itch.io. Facts first, message or public post, length, formatting that renders, what reads as an advert, community rules on self-promotion and AI text."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# Posts and project texts

A post under someone's name uses their voice: load `writing-voice`. A README or a store page follows the project's approved texts.

## Facts first

Read the changelog, commits since the last release, README, closed issues, screenshots, the last three posts. Then list what you may say, each
with its source:

```text
passengers no longer lost when quitting mid-crossing   CHANGELOG.md, 0.4.2
crowd holds at 30 passengers                           asked: not in the repo, the person said it
```

Most of the list stays unsaid. Tell the reader what changed for them, not in the code. No date, number or promise that is not on the list. If the
best fact is missing, ask for it.

## Friends or the public

**A message to friends** is what you would say in a call: the news, and perhaps one thing about it. Leave out the feature list, the install notes,
the warnings, and the link unless it is the point. They ask if they want more.

**A public post** is for people who do not know you. Say early what the thing is, and show it. It is still one person talking about one
thing; the rest goes into the release notes. End on a question you really have, a link or nothing.

Lower case and slang on top of a brochure is still a brochure. When a draft says what it is, lists what it does, warns and links, fix that
before the wording: write what the person would say first, and see whether anything else is needed.

### Examples, all invented

> **Brochure in lower case:** new version of my ferry game is out lol. it has working saves, a new river and a smarter crowd. old saves still load,
> but lost passengers stay lost. grab it here: [link]
>
> **Overdone:** saves? fixed. passengers? alive. me? asleep.
>
> **To friends:** ok I finally fixed the saves, you can quit halfway across and everyone's still on the boat when you come back

> **Before:** 🚀 Excited to share my ferry game! Stunning visuals, engaging gameplay and passengers with real personality. Wishlist now!
>
> **After**, a forum title: The passengers in my ferry game kept walking into the river because they were making room for each other
>
> Everyone steps aside for whoever is behind them, so with twelve people on a small deck the last one ends up in the water.
>
> I got it working by having each passenger reserve a spot before anyone moves, and it holds with 30 now. But it checks every spot every single
> time, which feels like a waste. How would you do it?

## What reads as an advert

- feelings about yourself first: "excited to announce", "proud to share"
- adjectives where a fact would fit: stunning, immersive, seamless, unique
- three benefits in a row, an emoji per line, a row of hashtags
- a question nobody asks: "Tired of boring ferry games?"
- hidden interest. "I found this cool game" by its developer is a lie, and readers check.

## The rules of the place

Open them on the day you write, in the sidebar, the pinned post or the channel description:

- **Self-promotion:** allowed, on one day, in one thread, only for active members, or not at all?
- **AI-written text:** some communities remove it. Tell the person before you draft. Where it is not allowed, help with facts, an outline and
  questions, and let them write. Do not suggest ways to hide it.
- **Tags, flair, title form, links.**

If you could not open the rules, say so. Do not report them from memory.

**You do not post.** Hand over the final text with its place, title, picture and link. Send it only when the person says so, for this text and
this place. The same goes for replies, edits and scheduled posts.

## The place

`references/places.md`: what readers expect, length and formatting on Reddit, Discord, X, GitHub, Steam, Roblox and itch.io. One piece of news in
several places becomes several texts.

## Check

- Say it out loud. If it sounds like a product page, start again from the news.
- Take out every sentence that nobody would miss.
- Look at the text as the place renders it, on a phone.
- Every number and claim is on the list.
- Compare with real posts by the same person: `writing-voice`.

`human-writing`, if installed, runs last. The person's counted habits win over its list.
