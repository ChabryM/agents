---
name: heatmap
description: 'Creates or updates the one journey artifact of the People / HR process audit - an interactive employee-journey heatmap with 8 stage tiles coloured by score, a "By owner" view with one card per process owner, and a detail panel with evidence and the owner interview. Use when the user says "show me the journey heatmap", "show the process heatmap again", "show processes by owner", "visualise my process scores", or in French "montre-moi la heatmap du parcours", "affiche les process par responsable". Also used by every other process-auditor skill to update the artifact after its step.'
---

# Journey artifact

Goal: **one** self-contained HTML artifact for the whole audit, created once and updated after each step (conventions §8).

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md` (§2 state, §5 data model, §8 journey artifact) and the settings (none → demo mode).

## Method

1. **Pick the data**, most complete first:
   - `process-auditor/results.json` (scored), else
   - `process-auditor/process-list.json` (listed, not scored), else
   - just `company_name`, `team_name` and the stages (empty journey, right after `initialize` / `demo`).
2. **Build the data object** (same shape as `demo/expected-results.json`):
   - `stages`: **every** stage of `config/journey.default.yaml`, in order, with `id`, `name`, `description`, and a one-sentence `gap` for each listed stage with no process.
   - `coverage` when known; `scale_names` from `config/maturity-scale.md` (the 5 score names).
   - `processes` with their `section`, `copies`, scores and `interview` (including `interview.brief` when `deep-dive` wrote one).
   - `owners` (live mode only): photos as `data:` images, see step 3.
   - Text in the report language. If it is not English, also translate the template's fixed English labels (headline sentences, figure captions, view and tab names, buttons) and set `<html lang>`; keep the structure.
3. **Owners' photos (live mode only).** For each named owner, look them up with `notion-get-users` (`{"query": "<name>"}`). If the result includes a profile picture URL and a tool can download files (a shell or code tool), download it, shrink it to about 64 px, and put it in `owners["<name>"].photo` as `data:image/png;base64,…` or JPEG. Otherwise leave it out: the template draws initials in a coloured circle. Never ask the user for photos; never store them outside the artifact and the working folder. Demo mode: no photos, always initials.
4. Read `${CLAUDE_PLUGIN_ROOT}/templates/heatmap.html`. Do not redesign it: keep its colours, type and layout. Replace the placeholder `/*__RESULTS_JSON__*/{…}` (the whole default object on that line) with the data object as JSON. Escape `</` as `<\/` inside the JSON.
5. **Show it as the journey artifact**, identifier `process-auditor-journey` (`artifact_id` in the settings):
   - If that artifact already exists in this conversation or app, **update it** (same identifier, full new content). Do not create a second one.
   - Create it only if it cannot be found, and then say in one sentence: "I couldn't find the journey artifact, so I created a new one."
   - The file must stay self-contained: no external calls except Google Fonts, no network requests.
6. **Always also save** the same HTML as `process-auditor/journey.html` in the working folder. If artifacts are not available, this file is the output: give its path in one sentence ("Open it in your browser").
7. Under the artifact, one line that matches its state: empty → "Next: 'Update my processes list.'"; listed → "Next: 'Score every process and show me the journey heatmap.'"; scored → "Click a stage, or switch to By owner, then a process to see why it got its score and the owner interview."

## What the artifact shows

- **Header:** the finding as title once scored ("6 of 12 processes are efficient, 6 need work. Offboard & alumni is the weakest stage."), else the step reached; key figures.
- **Journey view:** 8 station tiles with stage score and colour, process titles with score chips (a dot before scoring). Empty stage: hatched grey, "No process found". Coverage per stage before scoring and in the stage panel.
- **By owner view:** one card per owner (photo or initials, number of processes, average score, processes with chips), plus a hatched "No named owner" card for processes with no owner on the page. Sorted by lowest average first.
- **Detail panel:** click a stage or an owner → their processes; click a process → copies merged, score box with "Average of clarity & ownership (X), experience (Y) and automation (Z)", summary, "Why this score" (with "What could be automated"), "Owner interview" (the full brief when `deep-dive` wrote one), "Copy the interview brief".

## Rules

- Never change scores while rendering. The numbers come from the saved files only.
- No employee names from Slack; owner names come from the process pages.

## Final check
- [ ] One artifact, identifier `process-auditor-journey`, updated rather than recreated.
- [ ] All stages present; headline counts match the data.
- [ ] By owner view sorted lowest first, "No named owner" card present when needed.
- [ ] `journey.html` saved.
