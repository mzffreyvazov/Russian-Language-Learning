# File schemas and naming

Reference for AGENTS.md and the skills. Read the relevant section before creating or editing a file.

## 1. IDs and file names

- Lessons `L001`, readings `R001`, tests `T001`, gates `G001`, mistake patterns `M001`. Zero-padded, never reused.
- `00-State.md` keeps the next free number of each type under **Counters**.
- Files: `Lessons/L003-dative-case.md`, `Reading/R002-at-the-market.md`, `Tests/T001-general.md`, `Tests/G001-familiarization.md`, `Logs/2026-11-03-1.md`, `Vocab/Anki_Imports/L003-dative-case-cards.txt`.
- Dates are `YYYY-MM-DD`.

## 2. Source of truth

1. Lesson/Reading/Test note frontmatter is the truth for that item.
2. `00-State.md` and `01-Roadmap.md` are summaries. If they disagree with a note, the note wins; propose a fix.
3. Anki is the truth for vocabulary progress (via `Vocab/anki-export.txt`).

## 3. Schemas

Every create or update must follow these exactly. After any write, re-read the file and check it against its schema. Section numbers below (3.1 etc.) are referenced by the skills.

### 3.1 `00-State.md`

```
---
schema_version: 1
initialized: true
language: <target language>
explanation_language: <language explanations are written in>
last_updated: YYYY-MM-DD
---
# State

## Phase
- phase: familiarization | loop
- level_estimate: <e.g. A0, A1, A2>
- reading_level: <integer, 0 if none yet>
- writing: locked | unlocked
- speaking: locked | unlocked
- gates_passed: <comma-separated gate IDs, or none>

## Grammar covered
- [solid|shaky|unrated] <Grammar point name> (L###)

## Other lessons completed
- L### <Lesson name>

## Next lessons
1. L### <Name> (<type>)

## Recurring mistakes
- M### <pattern> (count N)

## Last session
- date: YYYY-MM-DD
- summary: <3-6 lines>
- next: <one line: what to do next>

## Counters
- next_lesson: L###
- next_reading: R###
- next_test: T###
- next_gate: G###
- next_mistake: M###
```

Rules: one line per item, fixed syntax. Empty sections contain `- none`. "Next lessons" lists the first 5 unchecked roadmap entries (names only). "Recurring mistakes" lists at most 5, highest count first. A lesson of type `grammar` goes under "Grammar covered" once it is `checked`; other types go under "Other lessons completed".

### 3.2 `01-Roadmap.md`

```
---
schema_version: 1
last_updated: YYYY-MM-DD
---
# Roadmap

## Next lessons
### L### — <Name>
- type: grammar | topic | skill | gate
- status: planned | generated | studied
- description: <2-4 sentences: what it covers and why it is next>
- gate: <gate ID, only when type is gate>

## Completed
- L### <Name> (YYYY-MM-DD)

## Coarse map
- <topic name>  (names only, rough order, expected to change)
```

Rules: the detailed section holds at most 5 unchecked entries. The roadmap never holds full lesson content. When a lesson becomes `checked`, move it to **Completed**.

### 3.3 Lesson note

```
---
id: L###
title: <name>
type: grammar | topic | skill
status: generated | studied | checked
mastery: unrated | shaky | solid
created: YYYY-MM-DD
checked_on:
tags: [lesson]
---
# L### — <Name>
## Goal
## Explanation
## Examples
## Drills
## New vocabulary
(cards: Vocab/Anki_Imports/L###-<short-slug>-cards.txt)

## Additions YYYY-MM-DD
(follow-up explanations folding back gaps; flags if gap was in a closed set)

## Check YYYY-MM-DD
- score: x/y
- missed: <short list>
```

A new `## Check <date>` header is appended each time the user is checked on the lesson. Follow-up answers that close gaps are appended under `## Additions <date>`.

### 3.4 Reading note

```
---
id: R###
title: <name>
level: <integer>
created: YYYY-MM-DD
target_lessons: [L###]
source: ai-generated | external
status: generated | read | graded
comprehension:
new_words: []
unknown_words_reported: []
tags: [reading]
---
# R### — <Title>
## Text
## Glossary (new words)
## Questions
## Result
```

### 3.5 Test note (also used for gates)

```
---
id: T### | G###
kind: topic | general | gate
scope: [L###]
created: YYYY-MM-DD
status: generated | taken | graded
score:
result: pass | fail | n/a
tags: [test]
---
# T### — <Name>
## Questions
## Results
```

The answer key is **not** written into the note until after grading.

### 3.6 `Mistakes.md`

```
---
schema_version: 1
last_updated: YYYY-MM-DD
---
# Mistakes

### M### <pattern name>
- count: N
- last_seen: YYYY-MM-DD
- status: open | lesson-planned | resolved
- linked_lesson: L### | none
- example: <wrong> → <right>
- sources: <check L###, test T###, reading R###, writing>
```

A pattern is a repeated kind of error, not a single slip.

### 3.7 Session log

```
---
date: YYYY-MM-DD
session: N
---
# Session YYYY-MM-DD #N
- summary: <3-6 lines>
- done: <IDs touched>
- next: <one line>
```

### 3.8 `Vocab/anki-export.txt`

```
# exported: YYYY-MM-DD
## mature        (interval >= 21 days)
word, word, ...
## young         (interval < 21 days)
## learning
## new
## leeches       (lapses >= 4; overrides other buckets)
```

Buckets are exclusive. Before using it, check the export date; if it looks stale, ask the user to refresh it.
