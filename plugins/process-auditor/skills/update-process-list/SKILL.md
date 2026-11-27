---
name: update-process-list
description: 'Finds every People / HR process documented in Notion (or in the demo dataset) wherever it lives - teamspaces, nested pages, wikis, databases, sections of long pages - sorts each one into a stage of the employee journey, merges duplicates, reports search coverage per stage, and lets the user exclude, move or add pages. Use when the user says "Update my processes list.", "map my processes", "list my HR processes along the employee journey", or in French "mets à jour la liste des process", "cartographie mes process RH".'
---

# Update the processes list

Goal: the journey with every process in its stage, saved as `process-auditor/process-list.json`, with coverage per stage, confirmed by the user, and shown in the journey artifact.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md` (state, data model, Notion tools, forms, journey artifact), `${CLAUDE_PLUGIN_ROOT}/config/journey.default.yaml` and the settings (`process-auditor/settings.yaml`; none → demo mode).
If a confirmed list already exists, start from it: keep confirmed pages, re-read only pages edited since, and look for what is new.

## Method — demo mode

1. Read the front matter of every file in `${CLAUDE_PLUGIN_ROOT}/demo/processes/`.
   - A file with a `sections` list holds several processes: one process per section, `id` and `stage` from the section, `section` = its heading, `title` = "Page title · Section", owner and last_edited from the section.
   - Other files: one process; `id` = file name without `.md`.
   - Owner rule: `owner` non-empty → `owner_field`; else `last_editor` → `last_editor`; else `none`.
2. **Merge duplicates**: `03-preparation-arrivee-2023.md` is an older copy of `03-preparation-arrivee.md` (same topic and stage, older edit). Keep 03 as the process and list the old one in `copies` (`title`, `url` empty, `last_edited`).
3. Coverage: take the `coverage` block of `${CLAUDE_PLUGIN_ROOT}/demo/expected-results.json`.
4. Audit date = 2026-11-26. Result: **12 processes**, Attract empty.

## Method — live mode

1. **Teamspaces first.** `notion-get-teams` `{}`. Note every teamspace the user can see. The configured scope is searched first, but the search never stops there.
2. **Four passes, one per stage pair** (`passes` in the journey file: Attract + Recruit, Pre-board + Onboard, Develop + Perform & reward, Engage & retain + Offboard & alumni).
   - If the `process-finder` agent can be used, start the 4 passes **in parallel**, giving each: plugin folder path, its two stage ids, audit date, teamspaces, scope, the previous confirmed list.
   - Otherwise run the 4 passes one after another yourself, following `${CLAUDE_PLUGIN_ROOT}/agents/process-finder.md`.
   - Each pass searches every keyword of its two stages (in the scope, then the whole workspace), walks child, linked and backlinked pages one or two levels deep, reads database rows, and splits pages that hold several processes into sections.
   - Limit: about 30 pages or databases read per pass (about 120 per update).
3. **Combine the passes.**
   - Route `other_stages` items to the right stage (fetch them if no pass did).
   - **Merge duplicates and versions**: same process found in several places (old and new version, copies, translations) → keep the most recently edited one, list the others in `copies` (`title`, `url`, `last_edited`).
   - **Keep only real processes**: steps, checklist, procedure, policy with a how-to.
   - Keep at most **25 processes**; if there are more, keep the clearest ones and say how many were left out.
   - If a pass failed, its two stages get coverage `low` with the error; the other passes still count.
4. Audit date = today.

## Both modes

1. **Show the list** in the chat, short:

```
Employee journey — 12 processes found (Halden Robotics)
Searched: 3 teamspaces · 96 searches · 41 pages · 2 databases

Attract — ⚠ nothing written (coverage: medium — nothing found on employer brand or job posts)
Recruit (coverage: high)
  · Processus de recrutement — owner Inès Haddad · edited Sep 2026 · FR
  · Interview scorecards — owner Inès Haddad · edited May 2026 · EN
Pre-board (coverage: high)
  · Préparation de l'arrivée (IT & admin) — no named owner (last edited by Sophie Martin) · edited Nov 2025 · FR · 1 older copy
…
```
   Then **Flags**: stages with nothing written; duplicates merged (with their copies); pages not edited for 12+ months (vs the audit date); pages with no named owner.
2. **Let the user correct the list** with a clickable form (conventions §7), at most 4 questions:
   - "Which pages are not processes?" — multi-select of the doubtful pages (or of all pages if none is doubtful, max 4 shown; "Other" lets them name another).
   - "Is this the right stage for <page>?" — one question per page whose stage is uncertain, options = the 2–3 likely stages.
   - "Did the search miss a page?" — options "No, the list is complete" / "Yes, I'll paste a Notion link". On a link: `notion-fetch` it, split it if needed, assign the stage (ask with a choice if unclear), add it.
   In demo mode, ask only the last question, and say nothing is missing in the fictional workspace if they answer yes.
3. **Save** `process-auditor/process-list.json`: the results-file wrapper with `coverage`, and `processes` holding `id, title, section, stage, language, last_edited, url (live), owner, copies` only. Mark it `"confirmed": true` once the user has answered. Do not overwrite scores in an existing `results.json`; drop results of removed processes.
4. **Update the journey artifact** with the `heatmap` skill: process titles in their stages, empty stages hatched, no scores yet (or the existing scores kept for unchanged pages).
5. End with the next step, exactly:
   > Next: "Score every process and show me the journey heatmap."
   When `initialize` or `demo` called this skill, skip that line: they go straight on to scoring.

## Rules

- Read-only: never create, move or edit a Notion page.
- Every stage of the journey file appears, even empty ones, with its coverage.
- Titles stay in their original language; everything else is in the report language.

## Final check
- [ ] Teamspaces listed; 4 passes run (or their failure reported); limits respected.
- [ ] Sections split, duplicates merged into `copies`, coverage per stage.
- [ ] User corrections applied; list saved; artifact updated, not recreated.
