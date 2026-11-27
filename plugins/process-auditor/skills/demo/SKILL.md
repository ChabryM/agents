---
name: demo
description: 'Runs the People / HR process auditor end to end on a built-in fictional company (Halden Robotics, 152 people, 12 processes in 11 documents, anonymous Slack counts) without Notion or Slack - one journey artifact that fills in step by step: process list, scores, By owner view and owner interview briefs. Use when the user says "show me a demo", "try the process auditor with sample data", "demo mode", or in French "montre-moi une démo", "essaie avec des données d''exemple".'
---

# Demo mode

Goal: show the whole auditor working in about two minutes, on sample data only, in **one** journey artifact updated at each step.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md` (especially §8, the journey artifact) and `${CLAUDE_PLUGIN_ROOT}/demo/company.yaml`.

## Method

1. **Switch to demo.** If `process-auditor/settings.yaml` exists, set `mode: demo` and keep the other values. If it does not exist, create it from the template with `mode: demo`, `company_name: Halden Robotics`, `team_name: People team`, `report_language` = the language the user writes in (the demo company's default is `en`).
   If writing files is not possible, keep demo mode for this conversation only.
2. **Introduce the company in 2 lines**: "Halden Robotics (fictional): a 152-person deep-tech hardware scale-up in Paris, People team of 4. Its process documents are in French and English, spread across pages; Slack evidence is anonymous counts over 90 days."
3. **Create the journey artifact** with the `heatmap` skill: the 8 stages, empty, with company and team. This is the only artifact of the demo.
4. **Run, in order**, showing each result in short. Each step **updates the same artifact**; never create a second one.
   1. `update-process-list` (demo mode) → 12 processes. Point out in one line each: the "Manuel RH" page holds 2 processes (split into sections), the 2023 copy of "Préparation de l'arrivée" was merged into the current page, and the coverage per stage (Attract: nothing found).
   2. `score-journey` (demo mode, all stages: skip the stage question) → every process scored, calibrated against `demo/expected-results.json`, the artifact updated with scores and the By owner view, then the summary.
5. **Close** with one clickable choice question (conventions §7): "What next?" — options:
   - "Prepare my meeting about interview scorecards" (first),
   - "Show processes by owner",
   - "Score the offboarding process".
   And one line: "When you're ready for your own processes: 'Initialize my process auditor: set up my company, my team and the report language, and connect Notion and Slack.'"
   On "Show processes by owner": tell the user to open the **By owner** view in the artifact, and summarise it in 3 lines (weakest first).

## Expected story (check before showing)

- 12 processes from 11 documents: "Manuel RH · Fin de période d'essai" and "Manuel RH · Entretien professionnel" come from one page; the old copy of doc 03 is listed in its `copies` and named in its evidence.
- Each score is the average of clarity, experience and automation. 6 efficient, 6 need work. Attract is empty (coverage medium). Offboard & alumni is the weakest stage (score 1).
- Stage scores: Recruit 3, Pre-board 2, Onboard 3, Develop 3, Perform & reward 4, Engage & retain 4, Offboard & alumni 1.
- 2 fully manual processes (automation 1): Internal mobility and Départ d'un collaborateur. Internal mobility drops from 2 to 1 because of it. Every process has 1–3 automation ideas.
- The interview-scorecards finding is present: later interviewers, the hiring manager included, go in with no context because scorecards stay hidden until the debrief; the fix keeps scores hidden and adds a 3-line handoff note after each round.
- By owner: "No named owner" first (3 processes, average 1.3), then Sophie Martin (2.0), Inès Haddad (3.0), Claire Morel (4.0), Julien Petit (4.3); initials, no photos.

## Rules

- Read nothing outside the plugin folder. Call no Notion or Slack tool. Send no Slack message.
- Say clearly, once, that the company, people, documents and Slack counts are fictional.
- Reply in the user's language; process titles stay in their original language.
