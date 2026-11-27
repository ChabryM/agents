---
name: score-journey
description: 'Scores every People / HR process of the employee journey from 1 to 5 (in parallel when sub-agents are available), then shows the journey heatmap and a short summary - how many processes are efficient, how many need work, the weakest stage and the 3 processes to look at first. Use when the user says "Score every process and show me the journey heatmap.", "score all my processes", "run the full process audit", or in French "note tous mes process", "lance l''audit complet du parcours collaborateur".'
---

# Score the whole journey

Goal: every process scored, `results.json` saved, the heatmap shown, and a 5-line summary.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md`, `${CLAUDE_PLUGIN_ROOT}/config/maturity-scale.md`, `${CLAUDE_PLUGIN_ROOT}/config/journey.default.yaml` and the settings (none → demo mode).

## Method

1. **Get the list.** Load `process-auditor/process-list.json`. If it does not exist (or the mode changed since), run the `update-process-list` skill first and show its result in short.
2. **Ask what to score** with one clickable multi-select question (conventions §7): "Which stages should I score?" — options: "All stages" (first, recommended) and up to 3 stages with the most processes or the most Slack signals; "Other" lets the user name stages. Skip the question when the user's request already says "every process" / "all" (for example "Score every process and show me the journey heatmap.") or in demo mode.
   Then tell the user in one line: "Scoring N processes — each is read in full and checked against the maturity scale and Slack evidence." 
3. **Collect Slack evidence once** for all processes (demo: `demo/slack-signals.yaml`; live: one search per process topic in the configured public channels, last 90 days, themes and counts only).
4. **Score every process.**
   - If the `process-scorer` agent can be used here, start one per process, **several in parallel**, and give each: plugin folder path, mode, audit date, report language, the process entry, its Slack themes and counts.
   - Otherwise, score them one after another with the same method (`${CLAUDE_PLUGIN_ROOT}/agents/process-scorer.md`), and show a short progress line every few processes.
   - If one process fails (page unreadable), keep going; mark it and say so at the end.
5. **Demo mode only — calibrate.** Compare each result with the same id in `${CLAUDE_PLUGIN_ROOT}/demo/expected-results.json`.
   - Scores: if a check differs by more than 1, or the final score differs, re-read the document and the reference evidence and settle on the level the evidence supports; the reference was built with the same scale, so it should normally win.
   - Findings: compare the summary, `gap` evidence and fixes with the reference. If the reference has a key finding the result lacks (for example the interview-scorecards handoff gap and its handoff-note fix), add it with its evidence and fix, and keep the result's other valid findings.
   - Say in one line how many processes were adjusted. The demo must tell this story: **6 efficient, 6 need work, Attract empty, Offboard & alumni the weakest stage, 2 fully manual processes, and the interview-scorecards handoff gap found**.
6. **Compute stage scores** (average of process scores, rounded half up) and the stage `gap` sentence for each empty stage.
7. **Save** `process-auditor/results.json` (wrapper + all processes, `audited_on` = audit date).
8. **Update the journey artifact** with the `heatmap` skill (same artifact, conventions §8): scores, colours, the finding as title, the By owner view. Never create a second artifact.
9. **Write the summary** under the heatmap, in the report language, at most 6 lines:
   - "{{green}} of {{n}} processes are efficient (4 or 5), {{red}} need work (1 or 2)."
   - Stages with nothing written.
   - The weakest stage (scale rule for ties).
   - The 3 processes to look at first: lowest score first, then highest risk (legal deadline, single point of failure, strong Slack friction). One line each, with the reason.
   - The number of fully manual processes (automation 1) and the 2–3 automation ideas that would save the most chasing, from `automation_ideas`.
   - Next step: "Prepare my meeting about <weakest process>."
10. **Slack notification.** If `notify_on_slack: true` and the run was long (more than about 5 processes, or live mode), send the user **one private message to themself** with: "Process audit done: N efficient, M need work. Look first at: 1) … 2) … 3) …". No link to the conversation, no other recipients. In demo mode, skip it and say it would be sent in live mode.

## Rules

- Read-only on Notion and Slack (the single self-message above is the only exception).
- A weak process is never hidden: each keeps its own score next to its title.
- Slack: counts and themes only.
- Processes not scored this time (stages not chosen) keep their previous score, or stay unscored.

## Final check
- [ ] Every listed process has a score or an explicit failure.
- [ ] Efficient / need-work counts and weakest stage follow the scale.
- [ ] The same journey artifact updated (or `journey.html` saved, with its path); no second artifact.
- [ ] Demo: 6 efficient, 6 need work, Attract empty, Offboard & alumni weakest, 2 fully manual.
