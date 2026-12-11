---
name: gate-test
description: Run a gate test (familiarization, writing-unlock, speaking-unlock) for the Russian course, decide pass or fail, and update phase or flags. Use when the next roadmap entry is a type gate item, or to resume an ungraded gate.
---

# gate-test

Gate ID = the user's choice, else the next gate entry in the roadmap.

1. Read `AGENTS.md` (especially §5 gates), `00-State.md`, `01-Roadmap.md`, `Mistakes.md`, all lessons since the previous gate, `docs/schemas.md` §3.5, and `Vocab/anki-export.txt` if the gate involves vocabulary. If the export is stale, ask the user to refresh it.
2. Build the test from the gate's criteria. Use only content the user has actually studied. For `familiarization`, build all four parts (a-d), including Cyrillic reading fluency in (a).
3. Create `Tests/G###-<name>.md` (`kind: gate`) without an answer key. Administer in chat, part by part.
4. Grade each part against its threshold; report each part's score and pass/fail.
5. **Decision:**
   - Pass: propose State changes (add gate to `gates_passed`; `familiarization` → `phase: loop`; unlock gates → flag `unlocked`).
   - Fail: list weak areas, propose remedial lessons before a retry (and a new gate entry), set related lessons `shaky`. Do not advance the phase.
   - Second failure of the same gate: ask whether to proceed anyway or add lessons.
6. Add mistake patterns found, and card files for missed words (`create-anki-cards`).
7. The test note and card files are auto-written. The decision (State phase/flags, `gates_passed`, roadmap, mastery, mistakes) needs confirmation: show the change list, confirm, write, verify. After a pass, next is usually `extend-roadmap` or `learn-lesson`.
