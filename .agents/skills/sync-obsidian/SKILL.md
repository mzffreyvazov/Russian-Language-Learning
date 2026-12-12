---
name: sync-obsidian
description: Sync Russian course lesson notes (with inline vocabulary tables) to the user's personal Obsidian vault via the obsidian-vault MCP server and update Russian Language Learning - MOC. Use ONLY when the user explicitly asks to add, export, or sync notes to Obsidian — never run automatically.
---

# sync-obsidian

Export or update local Russian lesson notes (`Lessons/L###-*.md`) in the user's personal Obsidian vault via the `obsidian-vault` MCP server.

## Trigger rule (strict)

- **Run ONLY when the user explicitly asks** (e.g., "add L004 to Obsidian", "sync lessons to my vault").
- **Never** run automatically during `learn-lesson`, `end-session`, or "continue" session routing.

## Instructions for the agent

### 1. Pre-flight (mandatory)
1. Call `get_vault_skills` on `obsidian-vault_obsidian-vault` before any vault write. Follow the vault's `course-chapter-note` skill and template rules.
2. Read `5 - Templates/Course Chapter Note.md` and `6 - Full Notes/Russian Language Learning - MOC.md` via `read_note`.
3. Read `00-State.md` and `01-Roadmap.md` to confirm which lessons exist and which phase (`Familiarization` or `Loop`) each lesson belongs to.
4. Search the vault for `@LearningRussian.course` (`search_notes`) to see which lessons are already synced.

### 2. Determine scope
- If the user named specific lesson IDs (e.g., `L004`, `L004–L005`), sync only those.
- If the user asked to sync generally (e.g., "sync new lessons to Obsidian"), select all local `Lessons/L###-*.md` files not yet in the vault. If an already-synced local lesson has newer `## Additions` or `## Check` content not yet in the vault, mention it and ask before updating unless the user asked to refresh existing notes too.

### 3. Vault naming & frontmatter rules
- **Destination folder:** `6 - Full Notes/`
- **Note name:** `<ID> - <Sanitized Title> - @LearningRussian.course`
  - Example: `L004 - Core Words 1 - People, Places & Adjective Agreement - @LearningRussian.course`
  - Replace Windows-invalid characters (`\ / : * ? " < > |`) consistently in the filename, `chapter-title`, and MOC wikilink (e.g., `/` → `-`, `:` → ` -`) so all three match identically.
  - Always reuse `@LearningRussian.course`; never invent another course tag.
- **Frontmatter** (match `5 - Templates/Course Chapter Note.md`):
  ```yaml
  ---
  course: "[[Russian Language Learning - MOC]]"
  chapter-title: <ID> - <Sanitized Title> - @LearningRussian.course
  chapter-number: <integer from ID, e.g. 4 for L004>
  date-last-reviewed: <current local YYYY-MM-DD HH:mm>
  tags:
  topics:
    - "[[language-learning]]"
  status:
  ---
  ```
  - Leave `tags:` and `status:` empty unless the user specifies values.

### 4. Body conversion rules
- Keep the template's exact three H1 sections in order:
  1. `# Quotes & Highlightes` *(intentional template spelling — do not change)*
  2. `# Practical Takeaways` *(leave empty unless the user provides content)*
  3. `# Summary of The Chapter` *(leave empty unless the user provides content)*
- Place the full lesson content under `# Quotes & Highlightes`:
  - Drop the local `# L### — <Title>` H1 heading.
  - Demote all local headings by one level (`##` → `###`, `###` → `####`, `####` → `#####`) so the three template headings remain the only H1 headings.
  - Preserve explanations, examples, drills, additions, check results, and vocabulary tables faithfully — do not summarize or shorten.
  - **Vocabulary stays inside each lesson note** under `### New Vocabulary`. Do **not** create separate notes for vocabulary words.

### 5. Write notes safely
- **New lesson note:** write with `write_note` (`overwrite: false`).
- **Updating an existing lesson note:** read the existing vault note first. Preserve any user-written content under `# Practical Takeaways` and `# Summary of The Chapter` (use `patch_note_section` on `Quotes & Highlightes` with `mode: "replace"` or preserve those sections intact when updating `date-last-reviewed`). Never silently discard user notes.

### 6. Update `6 - Full Notes/Russian Language Learning - MOC.md`
- Keep the YAML frontmatter unchanged.
- Keep `# Other` and all archived old notes untouched.
- Under `# Lessons`, place each newly synced lesson as a numbered wikilink in its phase subsection (`## Familiarization` or `## Loop`):
  `N. [[<ID> - <Sanitized Title> - @LearningRussian.course]]`
  - Remove the placeholder line under `## Loop` when adding the first loop lesson.
  - Do not duplicate links for lessons already listed.
- Keep `# Vocabulary` noting that vocabulary tables live inside each lesson note.

### 7. Verify & report
1. Re-read `6 - Full Notes/Russian Language Learning - MOC.md` and run `get_backlinks` on it to confirm every synced note links cleanly and every MOC link matches the exact filename.
2. Report concisely which vault notes were created or updated and confirm the MOC update.
3. Do not modify `00-State.md`, `01-Roadmap.md`, or local lesson files as part of syncing.
