# Sources

Facts, limits and numbers come from the pages below, opened on 26 December 2026; the wording is ours. Everything not listed is common craft
knowledge or a guess, and numbers of that kind carry `(?)`, "about" or "usually". No texts or code from these sources are in this repo, except
`install.ps1`, which is adapted from audio-style-skills (same author, MIT). All examples are invented.

## Tools we point to

Optional, not included, installed by you.

| Project | Used for |
|---|---|
| human-writing: https://github.com/NoxLoveYa/opencode-agents | taking AI habits out of a finished text |

## Voice

| Used in | Source | What for |
|---|---|---|
| `writing-voice` | Wang and others, Catch Me If You Can? Not Yet, EMNLP 2025 Findings: https://arxiv.org/abs/2509.14543 and https://arxiv.org/html/2509.14543v1 | five samples as a base; going from 2 to 10 changed little; samples on one subject lowered recognition of the author on all four sets of texts; blogs and forums are harder to imitate than news and mail |
| `writing-voice` | Explicit Style Extraction for Personalized Long-Form Text Generation, 2026, abstract only: https://arxiv.org/abs/2611.27211 | writing from the profile alone was worse in all 27 comparisons; the profile helps as guidance for revising |
| `writing-voice` | PersonalBench, 2026, abstract only: https://arxiv.org/abs/2608.19746 | 50 authors; no method crossed the line between model text and human text |
| `writing-voice` | Wikipedia, Stylometry: https://en.wikipedia.org/wiki/Stylometry (CC BY-SA 4.0) | common small words as a mark of an author |
| `writing-voice` | yourtone.app, How to find your writing voice: https://yourtone.app/blog/how-to-find-your-writing-voice | counting words per sentence, looking for small words that repeat |

## Dialogue

| Used in | Source | What for |
|---|---|---|
| `writing-dialogue` | The Narrative Department, on barks: https://www.thenarrativedept.com/blog/barks | a bark as the answer to a question the player has |
| `writing-dialogue` | Sarah Beaulieu, writing barks for video games: https://sarah-beaulieu.com/en/writing-barks-for-video-games | inform first, 2 to 10 takes per trigger, repetition annoys |
| `writing-dialogue` | Emily Short on Elan Ruskin's GDC 2012 talk: https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/ | the most specific matching line wins, general ones as fallback, lines that can be interrupted. The talk itself was not opened |
| `writing-dialogue` | Greg Kasavin on Hades, GeekDad 2019: https://geekdad.com/2019/10/narrative-and-early-access-supergiants-greg-kasavin-discusses-hades-development | big moments once, small lines again after 20 to 30 runs, antagonists who want something opposed to you |
| `writing-dialogue` | Guy Hasson, 10 dialogue don'ts, Game Developer 2011: https://gamedeveloper.com/design/story-design-tips-10-dialogue-don-ts | names in every line, direct answers, stated subtext, characters who describe their own speech |
| `writing-dialogue` | 8 key principles of writing effective game dialogue, Game Developer: https://gamedeveloper.com/game-platforms/8-key-principles-of-writing-effective-game-dialogue | barks need a purpose, an implied meaning and variety |
| `writing-dialogue` | 6 tips for funny game dialogue, Game Developer: https://gamedeveloper.com/design/6-tips-for-writing-video-game-dialogue-that-s-actually-funny | comedy out of what a character wants, brevity |
| `writing-dialogue` | Blurb, distinct voices and traits: https://app.blurbbio.com/writing-practice/character/distinct-voices-and-traits | the swap test for characters; we use it on single lines |

## Text boxes, translation, ratings

| Used in | Source | What for |
|---|---|---|
| `writing-dialogue` | Xbox Accessibility Guideline 104: https://docs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-104-subtitles-captions | 40 characters a line, two lines, breaks at sensible points. Meant for subtitles |
| `writing-dialogue` | W3C, text size in translation: https://www.w3.org/International/articles/article-text-size | how much text grows; the figures are IBM's, for English into European languages |
| `writing-dialogue` | Godot: https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html and https://docs.godotengine.org/en/stable/tutorials/i18n/localization_using_spreadsheets.html | named placeholders, the form of the CSV |
| `writing-dialogue` | PEGI: https://pegi.info/what-do-the-labels-mean | bad language by age |
| `writing-dialogue` | Roblox, text filtering: https://create.roblox.com/docs/ui/text-filtering.md | which text has to be filtered |
| `writing-dialogue`, `writing-posts` | Roblox Community Standards: https://about.roblox.com/community-standards | swearing, links to other sites |
| `writing-dialogue`, `writing-posts` | Steam, content survey: https://partner.steamgames.com/doc/gettingstarted/contentsurvey | AI content that players consume, made before or during play |
| `writing-dialogue`, `writing-posts` | itch.io, quality guidelines: https://itch.io/docs/creators/quality-guidelines | the AI disclosure |

## Places

| Used in | Source | What for |
|---|---|---|
| `writing-posts` | Reddit, spam: https://support.reddithelp.com/hc/en-us/articles/360043504051-Spam and for moderators: https://support.reddithelp.com/hc/en-us/articles/28012014962580-How-do-I-keep-spam-out-of-my-community | mass posting, AI tools, promotion, the one-tenth measure |
| `writing-posts` | Reddit, formatting guide: https://support.reddithelp.com/hc/en-us/articles/360043033952-Formatting-Guide | what renders |
| `writing-posts` | A third party's summary of r/IndieGameDevs: https://agentagency.si/subreddits/r/indiegamedevs | one example of a community that removes noticeable AI text. The community's own page was not readable for us |
| `writing-posts` | Discord, Markdown: https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline and messages: https://docs.discord.com/developers/resources/message | what renders; 2000 characters |
| `writing-posts` | X, counting characters: https://docs.x.com/fundamentals/counting-characters and types of posts: https://help.x.com/en/using-x/types-of-posts | 280, links as 23, emoji as 2; 25,000 for paying accounts |
| `writing-posts` | GitHub, READMEs: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes and formatting: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax | what a README tells, line breaks |
| `writing-posts` | Keep a Changelog 1.1.0: https://keepachangelog.com/en/1.1.0/ | order and groups, why commit logs are no changelog |
| `writing-posts` | Steam, descriptions: https://partner.steamgames.com/doc/store/page/description | short description, about this game |
| `writing-posts` | Steam, events: https://partner.steamgames.com/doc/marketing/event_tools and patch notes: https://partner.steamgames.com/doc/marketing/event_tools/type_patchnotes | categories, formatting, who reads patch notes |
| `writing-posts` | Roblox, descriptions: https://create.roblox.com/docs/production/publishing/descriptions.md and events: https://create.roblox.com/docs/en-us/production/promotion/experience-events.md | 1000 and 160 characters, hashtags; 60 characters every three days |

## Not confirmed

Left out of the pages, or marked there:

- The rules of any single subreddit. Reddit's community pages did not open for us, which is one more reason to read them yourself on the day.
- How long a post should be to get answers, on any platform. The ranges are ours.
- How many samples make a good profile. The studies tested how well models imitate, with a few texts per author; 30 to 50 for counting is
  our guess.
- How many takes a bark needs, and how many words a second an actor speaks.
- That a text checked this way sounds like the person. Only the person can say so, and these skills have not been tried on a real profile yet.
- Jon Ingold's talk "Sparkling Dialogue" was recommended in several places. We did not watch it and took nothing from it.
