---
name: start-onboarding
description: One-time onboarding for the Russian course. Use when 00-State.md has initialized false, or the user says they are starting, setting up, or beginning Russian. Calibrates level, fills State, drafts the first roadmap.
---

# start-onboarding

Run only while `00-State.md` says `initialized: false`. If it says `true`, do NOT onboard: summarize state in 3 lines and continue per AGENTS.md §2.

1. Read `AGENTS.md`, `00-State.md`, `01-Roadmap.md`, `Mistakes.md`, and `docs/schemas.md`.
2. **Ask the user (one message, numbered, short):**
   1. Explanation language (default English).
   2. Languages they already know, especially related ones (Slavic languages, or any with cases).
   3. Current Russian level in their own words (e.g. "complete beginner", "can read Cyrillic slowly, ~100 words").
   4. Goal for Russian (travel, reading, work, family, etc.).
   5. Preferences, dislikes, constraints.
3. **Calibrate.** Ask at most 8 short diagnostic questions (one message, numbered): Cyrillic reading, known words, sentence structure, stress awareness. Skip if they say they are a true beginner, and say so.
4. **Propose State** from the answers (schema 3.1): phase, level estimate, counters. Set `initialized: true`, `language: Russian`.
5. **Propose Roadmap** (schema 3.2): the first 5 detailed `familiarization` lessons, adapted to level and known languages. Typical start: Cyrillic letters and sounds (split into sequential parts if too big, e.g. "Letters 1/2"), stress and vowel reduction, core frequent words, greetings and basic phrases, basic sentence shape. State scope explicitly (e.g. "all 33 letters including ъ ь й ё"), deciding closed-set boundaries at planning time. Place a `type: gate` entry for the `familiarization` gate where enough lessons precede it. Add a coarse map (names only) for the loop phase. No lesson content.
6. `Mistakes.md` stays the empty template with `last_updated` set.
7. Propose the first `Logs/` note.
8. Follow the update protocol (AGENTS.md §4): change list, confirm, write, verify.
9. Finish by telling the user to just say "continue" in a fresh chat, and to create the Anki note type described in the `create-anki-cards` skill before importing cards.
