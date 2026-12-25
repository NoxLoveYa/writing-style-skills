# Building a profile

Half an hour of reading and counting. The result is one page of habits and a file of samples per language.

## 1. Collect

Ask where they write without help: old forum posts, chat with friends or players, mails, commit messages, reviews. Note for each text the
place, the language, the year and whether a person or a tool was addressed. Take out what others wrote, and anything touched by AI.

Voices change. When old and new samples disagree, the last year or two wins `(?)`.

## 2. Count

Work on one pile at a time: one language, one kind of reader. Write "9 of 40", so that the next agent knows how sure it can be.

| Look at | Count or note |
|---|---|
| Length | words per message and per sentence: the usual range, the longest |
| Rhythm | fragments, one-line paragraphs, a short sentence after a long one |
| First words | greeting, verdict, question, the thing itself |
| Last words | thanks, a question, a joke, simply stopping |
| Casing | capitals at the start, in names, for shouting |
| Punctuation | full stop at the end, commas, brackets, ellipsis, exclamation marks, emoji and which |
| Small words | "so", "honestly", "kind of", "but"; these repeat whatever the subject is |
| Favourites | words and turns seen in several texts on different subjects |
| Absent | ordinary words they never use, such as "amazing" or "please note" |
| Direct | how they say no, how they ask for something, whether they give the reason first |
| Funny | understatement, exaggeration, at whose cost; how often |
| Annoyed | shorter, colder, more exact, capitals? |
| Enthusiastic | which words, which signs, or only more detail |
| Explaining | example first or principle first, comparisons, how much they assume |
| Never | what you expected and did not find |

Researchers who identify authors count such small, common words too, because they return in every text. The subject does not.

Simple counts can be scripted: sentence lengths, share of messages that end with a full stop, first two words of each message. Tone has to be
read.

## 3. Write habits down

| Vague | Can be used |
|---|---|
| friendly and casual | says "you", never "users"; no greeting in 38 of 40 |
| uses humour | one dry remark in about 1 of 6 posts, always about their own mistake |
| concise | posts of 30 to 60 words; one of 200 when explaining a bug |
| technical | names the function and the number, skips the theory; one comparison per explanation at most |

Under ten samples in a pile, write "seen, not counted". A habit seen once is a curiosity; leave it out, or put it under "rare".

## 4. Separate

- **Typos from style.** The same slip in one word, spelled right elsewhere, is a typo. The same choice every time is style.
- **Tools from people.** Give orders to tools their own short section, marked "not for posts".
- **Languages.** Someone can be formal in one and all jokes in the other. A word-for-word carry-over is a guess: mark it.
- **Places.** Note only what changes from one to the next.

## 5. Choose samples

Eight to fifteen per language `(?)`: short, complete, on different subjects, and of different moods, so that not all are announcements. One line above
each says where it was written and what it shows. Change names and private details of other people, or drop the sample.

## 6. Test it

Take a real text of theirs that is not among the samples. List its facts, write it new from the profile and the samples, then compare it with
the original. What differs is what the profile lacks. Let the person read the page: they know at once which habit is wrong.

## A filled example

Odile is invented, and so are the numbers.

```markdown
Basis: 40 chat messages to players, 6 forum posts, English, 2025-2026. Not used: 120 prompts to tools.

Length      chat 10 to 35 words; posts 60 to 180. Sentences often under 12 words, then one long one.
Openings    the thing itself in 29 of 40; "right, so" in 5; a greeting in 2.
Endings     simply stops. No sign-off in any. A question in 7.
Casing      lower case in chat, 37 of 40. Normal capitals in forum posts, 6 of 6.
Punctuation no full stop at the end in chat; brackets in 13 of 40, mostly for an admission; no emoji.
Words       "boat stuff" for physics, "a bit cursed" (4 times) for a strange bug. Never "exciting", "content", "community".
Direct      says no first, the reason after: "no controller support in this one, I'd do it badly".
Funny       dry, about their own code. About 1 in 6.
Annoyed     full stops appear.
Enthusiastic gives more numbers, no more exclamation marks.
Explains    what the player saw, then the cause, then the fix.
```

Two samples, as they would stand in the samples file:

```markdown
<!-- chat, to a player who reported a bug; shows: cause as a small story -->
found it. the bell counts as a passenger, so the ferry thinks it's full with 11. a bit cursed, sorry

<!-- chat, saying no; shows: refusal first, one reason -->
not adding a map. you're on a river, it goes two ways
```

What an agent should learn from them: short, a cause a player can picture, no apology longer than a word. What it should not do: put a bell
or "it goes two ways" into the next announcement.
