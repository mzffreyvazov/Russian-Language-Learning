---
name: create-test
description: Create, administer and grade a midterm-style Russian review test (not a lesson check, not a gate). Use when the user wants a review, a quiz on past lessons, or to resume a test that is generated or taken but not graded.
---

# create-test

Options (optional): scope (`general` = everything since the last test, a list of lesson IDs, or a topic), length (default 20), question types to include or avoid.

1. Read `AGENTS.md`, `00-State.md`, the lessons in scope, `Mistakes.md`, `Vocab/anki-export.txt` if present, and `docs/schemas.md` §3.5.
2. Weight content toward `shaky` lessons, open mistake patterns, lessons not tested recently, and leech words. Don't only test what is easy.
3. Mix of types (user may edit): multiple choice, fill in the blank, translate into Russian, translate into the explanation language, error correction, reorder words, short reading with questions, matching, stress placement, case-ending choice.
4. Create `Tests/T###-<name>.md` with questions only (`kind: topic` or `general`). Keep the answer key in the conversation, not in the note.
5. User answers in chat; grade afterwards. (If resuming in a fresh chat, re-derive the key from the questions and say so.)
6. After grading: write results into the note including correct answers for misses; per lesson below 80% propose `mastery: shaky`; add or update mistake patterns; card file for missed words (`create-anki-cards`).
7. Test note and card file are auto-written. Confirm the results (scores, mastery changes, mistake patterns) before writing those, then verify.
