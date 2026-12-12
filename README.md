# Clueberry word lists

The modified dictionaries used by [Clueberry](https://clueberry.app), published
here because their licence asks for it.

Clueberry's Spanish and French word lists are derived from two dictionaries
released under the **Mozilla Public License 2.0**. Section 3.2 of that licence
says that if you distribute software built from MPL-covered files, you have to
let the people who receive it obtain the modified files too. The app is
distributed through Google Play, so this repository is how that is done.

The Gujarati lists are here for the same reason under a different licence. They
come from a dictionary released under the **GNU General Public License**, which
asks the same question in stronger terms: distribute the program and you owe
recipients the corresponding source of what you built from.

So the two halves of this repository are reusable under different terms. The
Spanish and French lists are under the MPL 2.0 (`LICENSE-MPL-2.0.txt`); the
Gujarati lists are under the GPL v3 or later (`LICENSE-GPL-3.0.txt`). Each
`NOTICE-*.txt` names the dictionary its list came from.

## What is in here

| File | What it is | Words |
| --- | --- | --- |
| `es/es-5.txt` | Spanish, five letters, one per line | 9,025 |
| `fr/fr-5.txt` | French, five letters, one per line | 7,044 |
| `gu/gu-3.txt` | Gujarati, three aksharas, folded to base letters | 11,303 |
| `gu/gu-5.txt` | Gujarati, five aksharas, folded to base letters | 22,619 |
| `gu/gu-3-as-written.txt` | The same, with the vowel signs still on | 52,774 |
| `gu/gu-5-as-written.txt` | The same, with the vowel signs still on | 36,217 |
| `NOTICE-es.txt`, `NOTICE-fr.txt`, `NOTICE-gu.txt` | The attribution each source requires | |
| `LICENSES.md` | Why each source was chosen, and which were rejected | |

These are the *guess* lists — the words the game will accept when a player
types them, not the puzzle answers.

For Spanish and French the answers are a separate, much smaller set written by
hand rather than derived from these dictionaries, so no part of the MPL reaches
them and publishing them would only spoil the game.

**Gujarati is the exception, and it is worth being plain about.** Its answers
*are* derived from the list below — a second filter that drops grammatically
inflected forms — so the GPL does reach them. That obligation is met by what is
already here: the answers are a subset of `gu/gu-3.txt` and `gu/gu-5.txt`, so
the corresponding source of every Gujarati answer in the game is in this
repository. Which words were picked out of it is a selection, and the game
keeps that to itself for the same reason it keeps the others.

## Where they come from

**Spanish** — [RLA-ES](https://github.com/sbosio/rla-es) v2.9 (`es.oxt`), by
Santiago Bosio and contributors. Offered under a free choice of GPL v3+,
LGPL v3+ or MPL 1.1 *or later*; taken here under MPL 2.0.

**French** — Dictionnaires orthographiques français "Classique" v7.7, by
Olivier R. ([grammalecte.net](https://grammalecte.net)), as redistributed in
[LibreOffice/dictionaries](https://github.com/LibreOffice/dictionaries). MPL
2.0.

Both are the generic, all-regions editions rather than a single country's, so
that a word used in one place is not rejected as a mistake in another.

**Gujarati** — [gu-wordlist](https://github.com/kartikm/gu-wordlist) by Kartik
Mistry and the Utkarsh Project, the list underneath `aspell-gu` and
`hunspell-gu`. 254,958 entries, offered as GPL-2+ and taken here under
version 3. Only `gu-wordlist.txt` was used: the `.dic` in the same repository
mixes in words from Gujarati Wikipedia under CC BY-SA, which would drag a
second licence and its attribution chain along with it.

## How they were modified

The originals are hunspell dictionaries, which are not word lists. They store a
stem plus flags naming the endings it can take — `parler` plus the rule that
makes `parlez` — so a program has to apply the rules to get words out. Clueberry
does that, then narrows the result to what a game board can show:

1. **Expanded** every stem against its affix rules, including prefixes, and a
   second suffix where a rule allows one.
2. **Dropped** anything the game cannot use: entries that are not all lowercase
   (which removes proper nouns), and anything containing an apostrophe or a
   hyphen, because removing the punctuation would invent a word that is not one
   — `d'abord` would become `dabord`.
3. **Folded** each word to plain A–Z: uppercase, accents removed, ligatures
   expanded. `école` becomes `ECOLE` and `cœur` becomes `COEUR`. This is what
   makes a word playable on a keyboard with 26 keys, and it is why `cœur` is
   not in the five-letter list — it is six letters once `œ` is written out.
4. **Kept** only the words that are exactly five letters after all of that.

Gujarati went through a different sieve, because the writing system asks a
different question. There are no affix rules to expand — the upstream list is
already every form a writer might type — and the unit that fills a tile is an
akshara, a consonant with whatever vowel sign rides on it, not a letter. So the
filter kept words written with nothing but the 43 keys the game's keyboard
offers and the marks those keys take, and counted base letters rather than
characters. A halant or a nukta puts a word out: those two marks are what would
take a tile from 43 states to several hundred.

**Why there are two Gujarati files per length.** Step 3 above folds a word to
what the player actually has to type, and for Gujarati that means dropping
every vowel sign: the game gives the signs away before the first guess, so the
dictionary only ever answers "are these base letters a word". That fold is
heavier than the Spanish one. Stripping an accent merges a handful of words;
stripping every matra merges 52,774 three-akshara words into 11,303 keyed
entries, so કાન, કોણ and કિન all become કન.

`gu-3.txt` and `gu-5.txt` are the folded lists, because those are what the
app carries and what it conveys to anyone who installs it — the same thing
`es-5.txt` and `fr-5.txt` are. The `-as-written` files beside them are the
step before, with the signs intact. Nothing in the app reads those, and they
are here because folding is lossy and the unfolded list is the one a person
would actually want to modify.

Step 3 merges words that differ only by accent, which in French is most of the
difference between a verb and its participle: `abîme` and `abîmé` are one entry,
`ABIME`. 8,116 French forms become 7,044 distinct words that way.

Expansion is worth the trouble: the Spanish stems alone would give 4,011
five-letter words, and expanding the rules gives 9,025.

## Rebuilding them

The code that does this is `packages/wordlists/src/hunspell.ts` in the
Clueberry repository, and for Gujarati `scripts/gu-slice.mjs`. Neither is
needed to use the lists — these are plain text files — but the steps above are
written out so the result can be checked against the originals by anyone who
wants to.

Spanish and French generated 26 November 2026. Gujarati added 12 December
2026, for app version 1.0.7.
