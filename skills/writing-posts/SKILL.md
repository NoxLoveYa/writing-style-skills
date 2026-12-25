---
name: writing-posts
description: "Posts and public project texts for Reddit, Discord, X, GitHub release notes and READMEs, and store or game pages on Steam, Roblox and itch.io: facts first, the opening, length, formatting that renders, what reads as an advert, community rules on self-promotion and AI text. Use when a person or project tells people about something they made."
metadata:
  opencode/autoinvoke: false
  writing-style-skills: true
---

# Posts and project texts

Pointers, not rules. The reader was doing something else and owes you nothing. Give them one thing worth the stop.

A post under someone's name uses their voice: load `writing-voice`. A README or a store page follows the project's approved texts.

## Facts first

Read before you write: the changelog, commits since the last release, README, closed issues, screenshots, the last three posts. Then list what
you may say, each with its source:

```text
passengers no longer lost when quitting mid-crossing   CHANGELOG.md, 0.4.2
old saves load                                         commit 3f1c, tests/save_test
crowd holds at 30 passengers                           asked: not in the repo, the person said it
```

Write from that list. A commit says what changed in the code; the reader wants to know what changed for them. No date, number or promise that is
not on the list. If the best fact is missing ("how long did the bug last?"), ask for it.

## One post, one thing

Pick what you would tell a friend first. The rest goes into the release notes.

- **Open on the odd thing**, the result or the question. The first line has to work alone, in a list of other first lines.
- Say what it is early. Regulars know your project; the person who shares the post does not.
- Show it: a clip or a picture of the thing you talk about, not the logo.
- End on a real question, a link or nothing.

## What reads as an advert

- feelings about yourself first: "excited to announce", "proud to share"
- adjectives where a fact would fit: stunning, immersive, seamless, unique
- three benefits in a row, an emoji per line, a row of hashtags
- a question nobody asks: "Tired of boring ferry games?"
- hidden interest. "I found this cool game" by its developer is a lie, and readers check.
- the same text in five places

### Example, all invented

> **Before:** 🚀 Excited to share my ferry game! Stunning visuals, engaging gameplay and passengers with real personality. Wishlist now!
>
> **After**, a forum title: Passengers in my ferry game kept stepping into the river. They were being polite.
>
> Everyone makes room for the person behind them. With twelve people on a small deck, the last one makes room into the water.
>
> Now each passenger reserves a spot before anyone moves, and it holds with 30. It checks every spot every time though, which feels silly. How
> would you do it?

The second says what the game is, shows a problem other developers know, and asks something the writer wants to know. The link can wait for
the place the rules give it.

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

`references/places.md`: Reddit, Discord, X, release notes, README, Steam, Roblox and itch.io, each with what readers expect, length, opening,
formatting and what puts them off.

One piece of news in several places becomes several texts. The developers' forum gets the cause, the players' chat gets the effect, X gets the
clip.

## Check

- Cut the first sentence. Better? Leave it out.
- Take away the name of the project. Could it be about any other? Then add a fact.
- Look at the text as the place renders it, on a phone.
- Every number and claim is on the list.
- Compare with real posts by the same person: `writing-voice`.
- Ask: "Would you answer this if a stranger had posted it?"

`human-writing`, if installed, runs last. The person's counted habits win over its list.
