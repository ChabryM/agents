---
name: initialize
description: 'Sets up the process auditor for a People / HR team with clickable forms - report language, where processes live in Notion, which public Slack channels to use, Slack notification, then company, user and team names - then runs the whole first audit in one go: finds and lists the processes, scores every one, and ends with the full journey heatmap. Use when the user says "Initialize my process auditor: set up my company, my team and the report language, and connect Notion and Slack.", "set up my process auditor", "configure the process audit", or in French "initialise mon process auditor", "configure mon audit des process RH".'
---

# Initialize the process auditor

Goal: one request takes the user from nothing to a **full journey heatmap**: settings saved, processes listed, every process scored. The user only answers the forms; they never have to type the next request.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md` (state, connectors, §7 forms, §8 journey artifact) and `${CLAUDE_PLUGIN_ROOT}/config/settings.template.yaml`.
If `process-auditor/settings.yaml` already exists, show its current values in a short list and ask with one choice question what to change ("Nothing, keep them" first).

## Method

1. **Check the connectors** silently: Notion (`notion-get-teams`, `notion-search`, `notion-fetch`) and Slack (`slack_search_public`).
   - If one is missing, explain in one short paragraph: "Open Claude's settings → Connectors, connect Notion (and Slack), allow read access, then start a new conversation." Offer demo mode meanwhile ("Show me a demo").
   - If Notion is connected, list teamspaces (`notion-get-teams` `{}`), and run one `notion-search` for "People" / "RH" / "HR" to find likely root pages.
   - If Slack is connected, look for public channels that look like HR help channels (#ask-people, #help-hr, #people, #rh, #new-joiners, #managers) with a quick search.
2. **Form 1 — clickable choices** (conventions §7), at most 4 questions in one form:
   1. **Report language** — options: the language the user writes in (first, recommended), English, French, Spanish.
   2. **Where do your processes live in Notion?** — options built from the teamspaces and root pages found (up to 3, the most likely first: a "People" / "RH" / "HR" teamspace or page). "Other" lets them name or paste another. Skip if Notion is not connected.
   3. **Which public Slack channels can serve as evidence?** — multi-select built from the public channels found (up to 3), plus **"No preference"**. Remind in the question text: only counts by theme, no names, no message text. Skip if Slack is not connected.
   4. **Private Slack message to yourself when a long analysis ends?** — "No" / "Yes". Skip if Slack is not connected or the user picked "No preference".
   - **"No preference" on Slack means: continue without Slack and don't ask again** → `slack.skipped: true`, `channels: []`, `notify_on_slack: false`.
3. **Form 2 — names, free text, in one message**: "Company name? Your name? Your team's name?" (one line each). Accept them in any order in one answer.
4. **Save** `process-auditor/settings.yaml` from the template: `mode: live` if Notion is connected, otherwise `mode: demo`; `sources.notion.scope` and `root_pages` from the chosen location; `teamspaces` from step 1; `connected` flags; Slack choices.
   If there is no working folder, follow the fallback in conventions §2.
5. **Create the journey artifact** with the `heatmap` skill: the 8 stages, empty, with the company and team name. This is the artifact every later step updates.
6. **Confirm** the setup in 2–3 lines (what is saved, which sources are connected, mode), then say: "Now I'll find your processes and score them — this takes a few minutes."
7. **List the processes right away**: run the `update-process-list` skill (same artifact). Keep its correction form (exclude, move or add a page): it is the last question of the onboarding. Do not end with "Next: Score every process" — go on.
8. **Score every process right away**: run the `score-journey` skill on **all stages** (skip its stage question: the user asked for the full audit). It updates the same artifact with scores, colours, the By owner view and the summary.
9. **End** with the full heatmap and the short summary from `score-journey` (efficient / need work, weakest stage, the 3 processes to look at first, the most useful automation ideas), then one line:
   > Next: "Prepare my meeting about <weakest process>."

**If Notion is not connected** and the user picks demo mode instead: save `mode: demo` and run the `demo` skill, which goes through the same steps on the fictional company.
**If the user only wants to change settings** (settings already existed and they changed something): save, update the artifact header, and ask with one choice question whether to re-run the audit now ("Yes, update the list and scores" first / "No, later").

## Rules

- Read-only on Notion and Slack: listing teamspaces and searching to build the options is fine; nothing is created, edited or posted.
- Never ask for passwords, tokens or API keys.
- Never ask again about something already answered or skipped (`slack.skipped: true`).
- Write to the user in the report language once it is known.

## Final check
- [ ] Choices asked through the choice tool (or the numbered-list fallback), at most 4 per form; names in one free-text form.
- [ ] Settings saved (or shown for the Project instructions), with `mode` set.
- [ ] Journey artifact created, then updated by the list and the scores: one artifact, full heatmap at the end.
- [ ] The list and the scoring ran without the user typing another request.
