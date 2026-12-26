# writing-style-skills

Agent skills about **writing in somebody's voice**: finding out who speaks, collecting the facts, writing like that person or that game
character, and noticing when a draft does not sound like them. The idea behind all of it: say it the way that person would say it out loud, in one
go, and stop.

They are for posts, announcements, release notes, READMEs and store pages, and for NPC lines, barks, quests and item text. They are the
sibling of [audio-style-skills](https://github.com/NoxLoveYa/audio-style-skills) for sound and
[art-style-skills](https://github.com/NoxLoveYa/art-style-skills) for the look. Each works without the others.

**Pointers, not rules.** The person's own words come first, always. Their real habits win over every list of good style.

**An agent cannot tell whether a text sounds like you.** It can count, compare and name what differs. You read it and decide, and nothing is
posted without your word.

## Skills

`writing-direction` is the entry: it asks who speaks, to whom and where, sends the agent to the project for facts, and points to the one or two
others it needs.

| Skill | Holds |
|---|---|
| `writing-direction` | saying it out loud, naming the speaker and the reader in one line, what to gather, picking the voice, missing facts, the check |
| `writing-voice` | which samples count, order and sentence building before casing, habits with frequencies, writing without caricature, comparing a draft with samples; a blank profile |
| `writing-posts` | facts first, a message to friends or a public post, what reads as an advert, community rules; Reddit, Discord, X, GitHub, Steam, Roblox, itch.io |
| `writing-dialogue` | finding the character in the project, the character card, lines that sound spoken, habits that sound fake, variants, barks, subtext, translation, ratings, formats |

All people, games and characters in the examples are invented.

## Install

```powershell
git clone https://github.com/NoxLoveYa/writing-style-skills.git
cd writing-style-skills
./install.ps1                              # copy into ~/.config/opencode/skills (OpenCode)
./install.ps1 -Target ~/.claude/skills     # or Claude Code
./install.ps1 -Link                        # links instead of copies: a git pull updates them
./install.ps1 -Check                       # only check the files
./install.ps1 -Uninstall                   # remove them again
```

Copying the folders inside `skills/` by hand works just as well. The installer never replaces a skill of the same name that is not from
this repo.

### Make sure it loads

In OpenCode only `writing-direction` shows in the skill list. It names the other three, which stay hidden (`opencode/autoinvoke: false`)
and cost no context until one is loaded. Tools that do not know this key list them all.

So everything depends on `writing-direction` being loaded, and an agent that is busy with code may not notice that a shopkeeper's line is
a writing task. Its description says so, and a rule in your global `AGENTS.md` (OpenCode) or `CLAUDE.md` (Claude Code) says it again in
every session:

```markdown
- Before you write or rewrite words that a player or a reader will see (NPC dialogue, quest, tutorial, item and sign text, posts, messages,
  announcements, release notes, READMEs, store pages), load the `writing-direction` skill, then only the skills it names. This also holds for a
  single line, or when the text is a small part of a coding task. It is not needed for button labels, error messages, code comments or commit
  messages.
```

## Your own voice: `my-voice`

The skills look for a private skill named `my-voice` and work without it. To make one:

1. Collect texts you wrote yourself, without AI, and really sent: to people first, in each language you write in. Five are a start.
2. Tell your agent: "Build my voice profile from these with writing-voice." It counts your habits and fills the blank page in
   `skills/writing-voice/references/blank-profile.md`.
3. Read the result and correct it. You will see at once which habit is wrong.
4. Keep it as `my-voice/SKILL.md`, with one samples file per language in `my-voice/references/`, in your skills folder. Not in this repo and
   not in any public one.

`.gitignore` here leaves out `my-voice/` and `*.private.md`, in case a copy ends up in this folder. The installer does not touch your
profile. What your agent reads goes to the company that runs its model, so leave out samples you would not send there.

A profile is of yourself, or of someone who agreed. It is not for passing as somebody else.

## The last step

[human-writing](https://github.com/NoxLoveYa/opencode-agents), a separate skill in French, lists typical habits of AI text. If it is installed,
the agent runs it last. It takes tics out and does not know who is speaking, so habits that are really yours stay.

## Numbers and sources

Numbers marked `(?)`, "about" and "usually" are habits of the trade or guesses, for orientation only. The others come from the pages in
`SOURCES.md`. Platform limits and rules were read on 26 December 2026 and change; read them again before you post or ship.

## Changing or adding something

- A `SKILL.md` has at most 5 KB, a reference page at most 8 KB. Name every reference page in its own `SKILL.md`.
- New place to post: a section in `skills/writing-posts/references/places.md` with what readers expect, length, opening, what renders, what puts
  them off. Add the words people use for it to the table in `writing-direction`.
- Examples are invented. Read each "after" out loud: it has to sound like a person saying it to someone.
- Leave "must" and "never" to consent, privacy and the rules of a platform.
- Say when a number is a guess. Open the page behind a fact and add it to `SOURCES.md`.
- Run `./install.ps1 -Check`.

## Built with and thanks to

`install.ps1` is adapted from audio-style-skills, by the same author. Apart from that, no text or code was copied from any of these.

| Project | What we took from it | Its licence |
|---|---|---|
| [audio-style-skills](https://github.com/NoxLoveYa/audio-style-skills) | the shape of the pages, the installer | MIT |
| [art-style-skills](https://github.com/NoxLoveYa/art-style-skills) | the philosophy: pointers, name it in one line, check the match | MIT |
| [human-writing](https://github.com/NoxLoveYa/opencode-agents) | optional last step; the list our own texts were read against | same author |

The game writers and researchers we learned from are in `SOURCES.md`.

Text and code: MIT, see `LICENSE`.
