---
name: generate-reading
description: Write a Russian reading passage matched to the user's real vocabulary and grammar, then grade comprehension. Use in the loop phase after lessons, when the user wants something to read, or to resume a reading that is generated or read but not graded.
---

# generate-reading

Options (optional): topic or style, length (default by level), target lessons (default: last 2-3 checked lessons).

1. Read `AGENTS.md`, `00-State.md`, the target lessons, `Vocab/anki-export.txt`, and `docs/schemas.md` §3.4. If the export is missing or stale, ask the user to refresh it first.
2. Ensure the passage fits AGENTS.md §5: ≥ 95% of words from known buckets (`mature`, `young`, `learning`), 3-5% new, grammar only from covered lessons, target lessons' grammar appearing several times. Reuse `leeches` and `young` words on purpose. About 80-250 words depending on `reading_level`.
3. Write the passage (stress marked on every word of 2+ syllables), a short glossary of new words, and 4-5 comprehension questions (gist, detail, at least one on a grammar point). Show in chat. Tell the user to listen to audio (text-to-speech or recording) alongside reading.
4. Create `Reading/R###-<slug>.md` (status `generated`) and a card file for new words (`create-anki-cards`), (auto-write, per AGENTS.md §4).
5. After the user reads, ask for (a) answers, (b) other unknown words hit, (c) a rough count of unknown words. Grade; record `comprehension` as a percentage.
6. Apply the reading-level rule. Add cards for newly reported unknown words. Add or update mistake patterns.
7. Confirm the results (comprehension, reading-level change, mistake patterns); then write the Reading note result, State and Mistakes, and verify. New-word card files are auto-written.
