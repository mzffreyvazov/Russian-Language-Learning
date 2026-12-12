---
name: create-anki-cards
description: Produce Anki import files (tab-separated, note type Language Vocab, deck Russian) for new Russian vocabulary. Used by lessons, readings, tests and gates for every new word, or standalone when the user asks for cards.
---

# create-anki-cards

Shared card spec. Other skills call this; it can also run standalone for a source ID (e.g. L004) or a word list.

## One-time Anki setup (user)

Create a note type named **`Language Vocab`** with these fields, in this order:

1. `Front`
2. `Meaning`
3. `Pronunciation`
4. `Note`

Card templates render `Front` on the front side, and `Meaning`, `Pronunciation`, and `Note` on the back side. Target decks (`Russian Language Learning::<file-name-without-ext>`) are created automatically on import.

## Instructions for the agent

1. Read `AGENTS.md`. If `Vocab/anki-export.txt` exists, read it so you do not create cards for words the user already has.
2. Build the list of words to add. Include EVERY new word or expression from the source:
   - **Full Vocabulary Capture:** Every single new word that appears anywhere in the source (explanations, phonetic examples, sample sentences, drills, checks, or vocabulary lists) that the user does not already have in their known vocabulary / `Vocab/anki-export.txt` MUST be turned into a card. Never omit, sample, or orphan new words.
   - **`Front`:** The target-language word or phrase.
     - **Stress:** ALWAYS mark stress with an acute accent on every word of 2+ syllables in `Front` (e.g. `молоко́`). Words with ё already show stress.
     - **Nouns:** nominative singular, genitive singular, nominative plural, and gender (e.g. `стол, стола́, столы́ (m)`). Mark irregular/missing plurals in `Note`.
     - **Verbs:** the aspect pair, imperfective / perfective (e.g. `де́лать / сде́лать`); if only one aspect is known so far, give it and say so in `Note`.
     - **Adjectives:** masculine nominative singular (e.g. `но́вый`).
     - Useful chunks and fixed expressions are allowed.
   - **`Meaning`:** Clear and concise English translation.
   - **`Pronunciation`:** Latin transliteration with the stressed syllable in CAPS, written as actually pronounced, i.e. with vowel reduction (e.g. `malaKO` for молоко́, `STOL`). Can be left empty if obvious.
   - **`Note`:** Part of speech, explicit breakdown of every form shown in `Front`, and short grammar/phonetic/usage hints. **Separate each section with `<br>`** (never `|` on one long line, and never literal newlines) so it renders cleanly across multiple lines in Anki (`#html:true`):
     - For nouns with 3 forms: `Noun (m, inanimate)<br>Forms: nom.sg стол, gen.sg стола́, nom.pl столы́<br><extra hints>` (omit the final `<br><extra hints>` if there are no extra hints).
     - For uncountable nouns (2 forms): `Noun (m, inanimate)<br>Forms: nom.sg лук, gen.sg лу́ка (uncountable, no plural)<br><extra hints>`
     - For plural-only nouns (2 forms): `Noun (plural only, animate)<br>Forms: nom.pl лю́ди, gen.pl люде́й (no singular)<br><extra hints>`
     - For verbs: `Verb<br>Forms: impf де́лать, pf сде́лать<br><extra hints>` (or note if only one aspect is taught so far).
     - For other parts of speech: `<POS><br><extra hints>`.
     - If there are multiple distinct hints (e.g., a phonetic rule and a usage contrast), put each on its own `<br>`-separated line.
3. Write one file per source: `Vocab/Anki_Imports/<source-id>-<short-slug>-cards.txt` (e.g. `Vocab/Anki_Imports/L004-core-words-1-cards.txt`), using a short, hyphenated lowercase slug of the lesson/reading/test name.
4. Format: UTF-8, **tab-separated**, one note per line, no tabs or literal line breaks inside fields (use `<br>` for line breaks inside `Note` since `#html:true` is enabled). Start with these header lines:

```
#separator:tab
#html:true
#notetype:Language Vocab
#deck:Russian Language Learning::<source-id>-<short-slug>-cards
#tags column:5
```

   Then the data lines: `Front<TAB>Meaning<TAB>Pronunciation<TAB>Note<TAB>Tags`
5. Tags: space-separated, always include the source ID (e.g. `L004`), a lesson/source name tag combining ID and short slug (e.g. `L004-core-words-1`, no spaces so Anki keeps it as one filterable tag), and the phase (`familiarization` or `loop`).
6. Examples:

   Russian:
   ```
   стол, стола́, столы́ (m)	table	STOL	Noun (m, inanimate)<br>Forms: nom.sg стол, gen.sg стола́, nom.pl столы́	L004 L004-core-words-1 familiarization
   ```

7. Write the file (auto-write, AGENTS.md §4) and report the clickable file link and card count in chat. **Do NOT dump the raw TSV content into the chat window** (user preference: they import directly via File → Import in Anki from File Explorer). Remind the user only if needed that re-importing does not duplicate notes because `Front` is the duplicate key.
