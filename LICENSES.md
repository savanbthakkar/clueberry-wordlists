# Word-list licences

The decision record for every list the game ships. Keep this file in whatever
public repository the generated lists are published to, next to the lists.

## English — ESDB (SCOWL): clear

- **What we use:** lists from the English Speller Database, formerly SCOWL,
  made through its official generator at <https://app.aspell.net/create>
  (US spelling, no variants, diacritics stripped). The guess dictionary is the
  size-80 list; answer candidates come from the size 35 and 40 lists.
  Lowercase entries only, so proper nouns, apostrophes and hyphens are out.
- **Licence:** permissive, in the header of every list the generator makes:
  use, copy, modify, distribute and sell are allowed provided the copyright
  notice and permission notice appear in all copies and in supporting
  documentation. Built from mostly public-domain sources (12dicts, ENABLE2K);
  COCA data was used under the author's own terms.
- **What we owe:** show that notice. The build script writes the full text into
  `generated/credit-en.json`, and the app's credits screen displays it. Keep
  the notice in this repository too.
- **Re-check:** the build script's `ESDB_NOTICE` was copied from the header of a
  list generated on 2026-11-03 (ESDB revision 1e5b7d3). If a later header
  changes, update it.

## Rejected: dwyl/english-words

Used by the first version of the build. Its repository carries an Unlicense
file, but its README says the list was extracted from an Infochimps dataset and
that "copyright still belongs to them". The two statements conflict and the
provenance is not clear enough to distribute. Do not reintroduce it.

## Rejected: FrequencyWords (hermitdave)

Its code is MIT but its word lists are CC BY-SA 4.0. Ranks derived from it would
have fed the answer lists, and publishing those lists would have carried the
share-alike condition with them. ESDB's own size levels now supply the
commonness signal instead.

## Spanish — RLA-ES v2.9: clear, taken under MPL 2.0

- **What we use:** `es.aff` and `es.dic` from the generic `es.oxt` of RLA-ES
  (Recursos lingüísticos abiertos del español) v2.9, by Santiago Bosio and
  contributors, at <https://github.com/sbosio/rla-es>. The generic package, not
  a country one, so a regionalism is accepted as a guess rather than refused.
  The affix rules are expanded into words by `src/hunspell.ts`; lowercase
  entries only, apostrophes and hyphens skipped, exactly as English.
- **Licence:** the project's `LICENSE.md` offers a *disjoint* triple scheme —
  GNU GPL v3 or later, GNU LGPL v3 or later, **or MPL version 1.1 or later** —
  and says the recipient may freely select one ("Puede seleccionar
  libremente"). We select the MPL, and because the grant reads "1.1 **o
  posterior**" we take it under **MPL 2.0**, which is what makes one compliance
  story cover both this and French.
- **Provenance:** `README.txt` names the covered files exactly ("integrado por
  el fichero de afijos y la lista de palabras (es[.aff|.dic])") and states that
  the work is original rather than derived from an earlier dictionary ("NO ESTÁ
  BASADO en el trabajo de…"). That is the statement `dwyl/english-words` could
  not make.
- **What we owe:** the MPL 2.0 notice, and — the part that is easy to miss —
  §3.2 source availability. Our generated list is a *modification* of an MPL
  file: expanded, filtered, folded to A–Z and cut to one length. Distributing
  the app in Executable Form therefore obliges us to tell recipients how to
  obtain the Source Code Form of that modification. The notice in
  `generated/credit-es.json` says where, and the build fails the release if
  that address is not readable without signing in — see "The §3.2 check" below.
- **Not taken:** the same `.oxt` carries a thesaurus, `th_es_v2.dat` and
  `th_es_v2.idx`, which is **LGPL v2.1 only** — no MPL option. The build reads
  two members by name and never touches those. Do not add them.

## French — Dictionnaires français v7.7: clear, MPL 2.0

- **What we use:** `fr.aff` and `fr.dic` of the "Classique" dictionary v7.7 by
  Olivier R. (<https://grammalecte.net>), as redistributed in
  `LibreOffice/dictionaries` under `fr_FR/dictionaries/`. Plain files, so no
  unpacking. Same expansion and same source policy as Spanish.
- **Licence:** `README_dict_fr.txt` states a single licence — "Licence: MPL :
  Mozilla Public License version 2.0". Note for anyone re-checking: search
  results claim this dictionary is tri-licensed GPL/LGPL/MPL, and the
  architecture plan assumed MPL 1.1. Both are wrong. The file in the package is
  the authority, and it says MPL 2.0 alone.
- **What we owe:** the same two things as Spanish — the notice, and §3.2 source
  availability for our modified list.

## The §3.2 check, and why it is in the build

MPL 2.0 §3.2 is satisfied by making the Source Code Form available to whoever
receives the Executable Form. `savanbthakkar/clueberry` is **private**, so it
cannot discharge this, and no amount of care in this file substitutes for a
list that is actually reachable.

So `src/build.ts` tests it instead of trusting it: after generating a language
under MPL it fetches `MODIFIED_LISTS_URL` unauthenticated and sets a non-zero
exit code if the answer is not OK. An unauthenticated request succeeding is
precisely the obligation, which is why that is the check rather than a reminder.

**Watch for this when reading a 404:** GitHub answers 404, not 403, for a
private repository. A 404 from that URL means "not reachable by a player", and
never "does not exist" — the two are indistinguishable from outside, and
mistaking one for the other has already wasted time once on this project.

What the published repository needs: the generated `es` and `fr` lists, a copy
of this file, and the MPL 2.0 text. The lists are build output and gitignored
here, so publishing them is a deliberate step, not a side effect of a push.

## Rejected: bayu01/Wordle-ES

A ready-made list of Spanish five-letter words, and the obvious shortcut. Two
independent reasons not to:

1. **No licence.** GitHub reports `license: NONE DECLARED`, which means all
   rights reserved by default. Nothing about a public repository grants
   permission to redistribute it.
2. **Unstated provenance.** Its 7.4 MB `0_palabras_todas.txt` says nowhere
   where the words came from. That is the same failure that got
   `dwyl/english-words` rejected above, and the reason it matters is identical:
   a list whose origin cannot be established cannot be cleared.

The clean path also costs nothing in quality, which is the useful part of the
comparison: expanding RLA-ES gives 9,025 five-letter Spanish words against that
file's 9,528. There was no trade-off to weigh.

## Rejected: Leipzig Corpora Collection

Considered for Spanish and French answer frequency, which is the one thing
hunspell cannot supply. Its own pages carry conflicting statements — CC BY-NC
in one place and CC BY in another — and elsewhere prohibit commercial use
outright. Either reading is disqualifying for an ad-supported app, and the
conflict itself means the terms are not settled enough to rely on.

This is why the Spanish and French answers in `answers/` are written by hand:
with no licence-compatible frequency list, there is no rank to tier on, and a
word chosen by hand carries no obligation at all. See those files' headers.

## Gujarati — gu-wordlist: clear, taken under GPL-3

- **What we use:** `gu-wordlist.txt` from `kartikm/gu-wordlist`
  (<https://github.com/kartikm/gu-wordlist>), the list underneath `aspell-gu`
  and `hunspell-gu`. 254,958 entries, filtered by
  `scripts/gu-slice.mjs` — once per board
  length — to the 36,217 words of five aksharas in `sources/gu-5.txt` and the
  52,774 of three in `sources/gu-3.txt`, each written with nothing but the 43
  keys the game's keyboard offers and the marks they take.

  The script took no length argument and was called `gu-five.mjs` while five
  aksharas was the only Gujarati board. Slicing a second length is what found
  the bug in it: it counted base letters by code-point range, and the range
  admits ઙ and ઞ, which the keyboard has no key for. Four three-akshara words
  came through at the wrong tile count as a result. It lists the keys now.
- **Licence:** **GPL-2+**. There is no `LICENSE` file in the repository — it
  404s — and the terms live in the README under a `LICENSE` heading, stated
  per file:

  > `gu-wordlist.txt: GPL-2+`
  >
  > `gu_IN.aff, gu_IN.dic: GPL-2+.` gu_IN.dic also contains words selected
  > from Gujarati Wikipedia (use `--no-wiki` for a build from gu-wordlist.txt
  > only).
  >
  > `wikipedia-wordlist.txt, wikipedia-frequency.tsv:` Wikipedia license at
  > the time of writing.

  **We take the `+` and read it as GPL-3.** Nothing forces that — GPL-2 would
  do — but it is the licence that can still absorb CC BY-SA 4.0 material if
  that ever becomes useful, since Creative Commons declared BY-SA 4.0 one-way
  compatible with GPLv3 and with nothing earlier. Choosing 2 would close a door
  for no gain.
- **Provenance:** the upstream README and the `hunspell-gu` package README
  credit the original word list to Utkarsh Project volunteers, with Kartik
  Mistry as maintainer. That is a *stated* origin, which is precisely what
  `dwyl/english-words` and `bayu01/Wordle-ES` could not supply and why they
  were rejected above.
- **The answers are a second filter on top of that one.**
  `scripts/gu-answers.mjs` takes each source
  down to an answer list by dropping grammatically inflected forms — because
  the upstream list is a spell checker's and carries every form a writer might
  type — and then the handful that hold ઋ, which the input method gives no
  spelling and which would therefore have been unsolvable boards.
  `sources/gu-5.txt` yields the 15,294 words of `answers/gu-5.ts`;
  `sources/gu-3.txt` yields 12,713 in `answers/gu-3.ts`, where the same
  inflection rules are joined by one more — the bare vowel endings `ી ો ે ું
  ા ુ`, which at three aksharas are usually the whole of what was added to a
  stem and at five usually are not. Every filtered list is a modification and
  all of them are covered by the notice.
- **The easy pools are lists of their own, and are not published separately.**
  Gujarati offers two difficulties as of 6 December 2026 and two lengths as of
  7 December 2026. Medium is the whole answer file for the length. Easy is
  `answers/gu-3-easy.ts` and `answers/gu-5-easy.ts`.

  Nothing further is owed for either. They hold no word that is not also in
  the medium file for that length — `test/difficulty.test.ts` requires it, and
  the build could not deal one otherwise — so the source we owe is still the
  two files under `sources/`, and a subset of a published list needs no second
  publication. That stays true however the easy lists are chosen, which is
  worth saying because the two were chosen differently.

  `gu-5-easy.ts` was seeded from the matra rule in `src/difficulty.ts` and is
  still exactly that. `gu-3-easy.ts` is not, as of 12 December 2026 — see the
  next entry.

- **Both easy pools were chosen by a person, and nothing is owed for
  either.** `answers/gu-3-easy.ts` is 367 words of beginners' Gujarati vocabulary
  — the words a child or a learner meets first — selected by hand in batches
  on 12 December 2026 from word lists of common three-syllable words with
  English glosses, among them output from a conversational AI assistant. Those
  working lists were scratch and are not in the repository.

  **Only the Gujarati words were taken.** Not the English glosses, not the
  numbering, not the grouping into sections, not a line of the prose — and the
  words were re-sorted into this project's own order, so the arrangement is
  ours too. What remains is ordinary Gujarati vocabulary: facts about a
  language rather than anybody's expression of them, and the same kind of
  thing `sources/gu-3.txt` already holds 52,774 of under GPL.

  `answers/gu-5-easy.ts` is the same story at five aksharas, done a few hours
  later on the same day: 181 words from the same kind of list, replacing the
  2,578 that `--seed-easy` had written from the matra rule. It is the smaller
  of the two because five-akshara Gujarati that a beginner knows is very often
  a compound — ભાઈબહેન, સવારસાંજ, ઉપરનીચે — and a spell checker records the
  parts rather than the join, so 37 of the 219 offered were not in the
  dictionary at all. A 38th, વસંતઋતુ, is in the dictionary and still unusable:
  it holds ઋ, a letter the board can draw and no keystroke reaches.

  The decisive point is that **every one of the 548 was already in that GPL
  list** before any of this. It has to be — `test/difficulty.test.ts` requires
  each easy word to be in the guess dictionary, because a word the dictionary
  does not know is a board that refuses the correct answer, and 39 candidates
  across the two lengths — સાડીઓ, નકદ, ગાંધીનગર, ચણિયાચોળી and the rest, all
  real words — were dropped for failing exactly that.
  So no vocabulary entered the app from these working lists. What entered was
  a judgement about which of the words already there a beginner knows, and a
  judgement is not somebody else's to license.

  No licence attaches and none is claimed.
- **What we owe:** the GPL notice, and the derived list as Source Code Form —
  the same obligation in substance as MPL §3.2 for Spanish and French, and
  dischargeable by the same published repository. `MPL_LANGUAGES` in
  `src/build.ts` now includes `gu`, so `checkPublishedLists` covers it, and as
  of 7 December 2026 it **fails on both lengths**:

  ```
  gu-3: …/clueberry-wordlists/main/gu/gu-3.txt answered 404 to a request with
        no account.
  gu-5: …/clueberry-wordlists/main/gu/gu-5.txt answered 404 to a request with
        no account.
  ```

  That is the correct state, not a bug: nothing has been published yet.
  `npm run wordlists` exits 1 on it while still writing everything under
  `generated/`, so test builds work and a release is blocked. Publishing
  `gu/gu-3.txt` and `gu/gu-5.txt` to the word-list repository clears it.

  The check asked for `<lang>/<lang>-5.txt` regardless of length until
  Gujarati's three-letter boards arrived, which would have been the worst kind
  of failure: it would have gone on passing against the five-letter file while
  52,774 unpublished three-akshara words shipped in the app. It is per length
  now, which is why the blocker above has two lines rather than one.
- **Not fit to ship yet, for a second reason that is not about licences.**
  `answers/gu-3.ts` and `answers/gu-5.ts` have had no human read them: no
  commonness judgement and no check for words that do not belong on a family
  game's board, both of which `answers/hi.ts` had. Their headers say so.
  Gujarati is open in `LANGUAGE_OPTIONS` so the test environment is playable;
  closing it again is one line.

  The easy files are the place to start reading, and now the place to record
  the reading: they are smaller, they are served to beginners, and deleting a
  line from one is how a word leaves the easy pool for good.

  The easy cell does not soften this. It selects on matras, which says nothing
  about whether a word is known or whether it belongs on a family game's
  board — a plain five-letter obscenity is exactly the shape the rule calls
  easy. If anything the easy cell is the one to read first, because it is
  smaller and because a beginner is the player most likely to meet it.
- **Not taken: `gu_IN.dic`, `gu_IN.aff`, or either `wikipedia-*` file.**
  This is the part worth being deliberate about rather than lucky about. Those
  carry Gujarati Wikipedia text, which is CC BY-SA 4.0, and three of its terms
  bite a word list specifically:

  1. **§4 closes the "words are facts" argument.** Sui generis database rights:
     include a substantial portion of the contents in a database of your own and
     "the database in which You have Sui Generis Database Rights (but not its
     individual contents) is Adapted Material, **including for purposes of
     Section 3(b)**". Section 3(b) is ShareAlike. A filtered slice is exactly
     what that sentence describes.
  2. **§3(a) means every editor.** Attribution has to retain the creators'
     identification, a copyright notice, a licence notice, a warranty
     disclaimer, a URI, and an indication of our modifications *and of any
     previous ones*. For words harvested from a whole-wiki dump there is no
     tidy way to discharge that.
  3. **§3(b) forbids adding restrictions** or applying effective technological
     measures to the adapted material.

  And the structural one: GPL-2 and BY-SA 4.0 cannot be combined at all. A file
  holding both is distributable only as GPL-3, which is why `--no-wiki` exists
  upstream and why we read from `gu-wordlist.txt` directly rather than from the
  dictionary built out of it.
- **The cost of staying clean:** `wikipedia-frequency.tsv` is the only Gujarati
  frequency signal on offer and it is on the wrong side of that line. Spanish,
  French and Hindi hit the same wall and answered it by hand-picking their
  answers; Gujarati's list is too large for that and has not been read, so it
  pays the cost twice over. It is why `RARE_LETTERS.gu` is empty, why
  `assignTiers` cannot be used on it at all, and so why its two difficulties
  are a rule about matras rather than a measurement of commonness. A frequency
  table would have given a better split and a shorter list; this is what is
  available without one.

### Rejected for Gujarati

- **Bhagavadgomandal.** The obvious answer and not usable. Print dates are
  disputed and out of print since 1958, but the digital text everyone links to
  is published by Pravin Prakashan, all rights reserved. Digitising a
  public-domain book creates a claim over *that edition*; the underlying book
  being old does not help.
- **Shapurji Edalji, *A Dictionary, Gujarati and English*, 1868**
  (<https://archive.org/details/edalji-a-dictionary-gujarati-and-english-1868>).
  Archive.org marks it Public Domain Mark 1.0 and the 1868 text plainly is.
  But the scan is Google's, and its front matter asks in as many words that the
  files not be used commercially. That is a request attached to the file rather
  than a claim over the work — and it is still an unsettled statement about our
  exact use, which is the ground Leipzig was rejected on. A non-Google scan
  would clear it. 987 MB of page images with no text layer would still have to
  be read.
- **Dakshina** (<https://github.com/google-research-datasets/dakshina>). A
  romanisation lexicon that would have served the transliteration keyboard too.
  Entirely Wikipedia-derived, so CC BY-SA 4.0 by inheritance, and the
  repository was archived in April 2026.
- **Additional Gujarati Words for IndoWordNet**
  (<https://data.mendeley.com/datasets/3jtm7htsyt>). CC BY 4.0, the cleanest
  licence found, and unusable for its content: 887 words its own authors
  describe as possibly "borrowed, freshly invented terminologies, erroneous or
  mixed".

This is a reading of the position, not legal advice.

## German — open

The only licence option found is the GPL (the OASIS alternative covers only
programs saving OpenDocument). Either comply with the GPL by publishing the
derived list, or find a CC-BY source. Do not ship German until this is settled.
