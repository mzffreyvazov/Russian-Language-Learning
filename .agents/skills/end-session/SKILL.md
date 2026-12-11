---
name: end-session
description: Wrap up a Russian study session - write the session log and make sure State and notes have no pending updates. Use when the user says they are done, stopping, or leaving, or when a task ended without its updates being written.
---

# end-session

1. Read `AGENTS.md` and `00-State.md`. Review the conversation: what was done, which IDs were touched.
2. Find **pending updates**: lessons studied or checked but not recorded, mastery changes, noticed mistake patterns, promised Anki cards not written, stale roadmap statuses. Never guess scores; ask.
3. Write the summary: 3-6 lines of what was covered plus `next:` (one line; a lesson ID or "reading for L003"). The next chat will route from files, so make State accurate.
4. Auto-write the log `Logs/YYYY-MM-DD-N.md` (`docs/schemas.md` §3.7) and State `Last session`. Pending updates that are results, mastery, mistakes or roadmap changes need confirmation first (AGENTS.md §4). Verify.
5. Remind the user: say "continue" in a fresh chat; refresh `Vocab/anki-export.txt` before readings or gates.
