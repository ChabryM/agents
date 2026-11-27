---
name: score-process
description: 'Scores ONE People / HR process from 1 to 5 (Ad hoc, Documented, Owned, Smooth, Loved) by rating clarity & ownership and employee/manager experience against the maturity scale, with evidence for every lost point and the 3 most important fixes. Use when the user names a single process, e.g. "score the onboarding process", "how mature is our offboarding?", "audit the training request process", or in French "note le process d''intégration", "évalue le process de départ".'
---

# Score one process

Goal: one process scored with the plugin's data model, explained with evidence, and saved in `results.json`.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md`, `${CLAUDE_PLUGIN_ROOT}/config/maturity-scale.md`, `${CLAUDE_PLUGIN_ROOT}/config/journey.default.yaml`, and the settings (none → demo mode).

## Method

1. **Find the process** the user means: in `process-auditor/process-list.json` if it exists, else by title in `demo/processes/` (demo) or with `notion-search` (live). If several match, ask which one with one clickable choice question (conventions §7).
2. **Read it in full**: demo, the markdown file with its front matter; live, `notion-fetch` with its properties. If it has a `section`, read only that section; if it has `copies`, compare them (see the scorer method).
3. **Collect Slack evidence**:
   - Demo: entries of `demo/slack-signals.yaml` whose `related_process` is this id.
   - Live, Slack connected: search the configured public channels over the last 90 days with the process's keywords (`slack_search_public`). Group what you find into 1–3 themes and count messages per theme. Keep only themes and counts.
   - Slack not connected: say so; experience is judged from the document only.
4. **Score** following the `process-scorer` method (`${CLAUDE_PLUGIN_ROOT}/agents/process-scorer.md`): rate the three checks, apply the caps, compute the score, set confidence, fill the data model.
5. **Save**: add or replace the process in `process-auditor/results.json` (create the wrapper if needed).
   Then **update the journey artifact** with the `heatmap` skill (same artifact, conventions §8).
6. **Show** the result with `${CLAUDE_PLUGIN_ROOT}/templates/process-report.md`. Always include the line "Average of clarity & ownership (X), experience (Y) and automation (Z)". Then "What could be automated" (the `automation_ideas`), the 3 most important fixes and the offer to prepare the owner meeting.

## Rules

- Every lost point has evidence with its location. Say what works too.
- Slack: counts and themes only, no names, no quotes, public channels only.
- Read-only on Notion and Slack.
- Report in the report language; quotes from the document stay in their original language.

## Final check
- [ ] Both checks rated, caps applied and named, score = average rounded half up.
- [ ] Score name matches the scale (1 Ad hoc … 5 Loved).
- [ ] Evidence with locations; at least one "good" point if anything works.
- [ ] 3 fixes; result saved.
