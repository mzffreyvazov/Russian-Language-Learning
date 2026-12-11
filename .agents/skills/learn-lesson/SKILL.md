---
name: learn-lesson
description: Generate, teach and check a Russian lesson from the roadmap. Use when the user wants to study the next lesson, resume a lesson that is generated or studied but not checked, continue learning, or get a grammar or topic lesson.
---

# learn-lesson

The lesson is one chat. Lesson ID = the user's choice, else the resume target from AGENTS.md §2, else the first `planned` roadmap entry. User wishes (optional): "more food examples", "keep it short".

## Stage 1: Prepare
1. Read `AGENTS.md`, `00-State.md`, the roadmap entry, earlier lessons it builds on, and `Mistakes.md` entries related to its topic. Read `docs/schemas.md` §3.3.
2. If the entry is `type: gate`, stop and run `gate-test` instead.
3. If too big for one sitting, propose a split instead of generating.
4. **Scope contract:** list the full inventory of any closed set in scope (e.g. sounds: all letters incl. ъ ь й ё, hard/soft pairs, vowel reduction, voicing/devoicing; grammar: the full pronoun set, case table, or conjugation paradigm). State what is deferred and to which future lesson. Present it to the user.

## Stage 2: Generate
Create the lesson content per schema 3.3:
- **Goal:** one or two sentences.
- **Closed sets complete, open sets sampled** (AGENTS.md §6). In familiarization, lighter = less depth/volume, never less closed-set coverage.
- **Full vocabulary capture:** scan every explanation, phonetic example, sentence, drill and check question. Every new word goes into `## New vocabulary` and the card file. Every letter, sound or ending used in words must be taught in this or an earlier lesson.
- **Explanation:** in the explanation language. Grammar: the rule, how it works, exceptions, difference from the user's known languages. Topic: vocabulary and phrases in useful groups.
- **Examples:** 6-10 sentences, mostly using words the user already has (`Vocab/anki-export.txt` if present). Mark stress on every word. Say what to listen for.
- **Drills:** 8-12 varied exercises, no answer key in the note.
- **New vocabulary:** exhaustive, with gender, genitive/plural where taught, aspect pairs for verbs, stress marks.
- Familiarization: light. Loop: link explanations to what the user is reading.

Then use skill `create-anki-cards` to produce the card file. Show the lesson in chat, then write without asking (AGENTS.md §4): the lesson note (`status: generated`), the card file, roadmap entry → `generated`, State if needed. Report in one line.

## Stage 3: Teach
Let the user work through it. Answer questions, give feedback on drills, explain mistakes briefly.
- **Safety net:** gap-closing follow-ups are folded into the note under `## Additions YYYY-MM-DD` (auto-write, tell the user what was added), flagging whether the gap was in a closed set.
- **Gap question** before the check: "Is there anything in this scope that feels missing or unexplained before we move to the check?" (for sounds: "…anything that would stop you reading or pronouncing words you'll meet next?").
- When the user says they finished, set `status: studied` (auto-write).

## Stage 4: Check
1. 6-10 fresh questions (not the drills), mixed types, covering the whole lesson.
2. Grade, give x/y, explain misses.
3. ≥ 80% → `solid`, else `shaky`. If shaky, say what to review and whether a remedial lesson is worth adding.
4. Note repeating errors as candidate mistake patterns (new or existing `Mistakes.md` entry).
5. **Confirm results:** show the score, proposed mastery and mistake-pattern changes (a short change list). After approval, write: `## Check YYYY-MM-DD` in the lesson, `mastery`, `status: checked`, `checked_on`; roadmap entry → Completed; State (grammar covered or other lessons, next lessons, mistakes, last session); `Mistakes.md`. Verify.
6. If 2 or fewer unchecked roadmap entries remain, run `extend-roadmap` next. In loop phase, follow with `generate-reading`.
