# Process Auditor

**Audit your People team's processes along the employee journey: one score from 1 to 5 per process, a journey heatmap, and a ready-to-use guide for the conversation with the owner of each weak process.**

Here, a process is **efficient** when every step has one named owner, a clear trigger and a clear end, nobody — employee or manager — has to wait, chase, guess or ask twice, and the routine parts run by themselves. That is a score of 4 or 5. **"100% efficient"** means every process of the journey scores 4 or 5.

## What it does

You talk to it in plain language; there are no commands to learn.

| You say | It does |
|---|---|
| "Initialize my process auditor: set up my company, my team and the report language, and connect Notion and Slack." | Checks the Notion and Slack connectors, then asks with clickable choices: report language, where your processes live, which public channels to use, notifications. Then one short form for company, your name and team. **Then it runs the whole first audit on its own**: finds your processes (you confirm the list with a few clicks), scores every one, and ends with the full journey heatmap. |
| "Update my processes list." (later, to refresh) | Finds every process wherever it lives in Notion (teamspaces, sub-pages, wikis, databases, sections of long pages), sorts each into one of the 8 journey stages, merges duplicates and old versions, and reports how well each stage was searched. You confirm the list with a few clicks. |
| "Score every process and show me the journey heatmap." (later, to re-score) | Reads each process in full, gives it one score from 1 to 5 with the evidence behind every lost point and what could be automated, and updates the journey artifact. |
| "Prepare my meeting about interview scorecards." | Writes an interview brief for the process owner: gaps with evidence, hypotheses to test, 6–10 questions, signs to look for, fixes to discuss. The brief also appears in the artifact. |

### One journey artifact, updated at each step

The audit lives in a single interactive page in your conversation. It starts as an empty journey at setup, then fills in: process titles after the list update, scores and colours after scoring, the interview brief after a deep dive. Two views:

- **Journey:** the 8 stages, each coloured by its average score, with every process and its own score.
- **By owner:** one card per process owner, with their photo from Notion (or initials), their processes and average score, weakest first, plus a "No named owner" card that makes ownership gaps visible.

A copy is saved as `process-auditor/journey.html` in your working folder.

Other things you can ask: "Score the onboarding process", "Show me the journey heatmap", "Show me a demo". It works in French too: « initialise mon process auditor », « mets à jour la liste des process », « note tous mes process ».

### The score

Each process gets three checks, rated 1–5 — **clarity & ownership** (is it written, owned, up to date?), **experience** (do people wait, chase or ask twice?) and **automation** (do reminders, paperwork and statuses run by themselves, or does everything depend on someone remembering?). The score is their average, rounded half up:

| Score | Name | What it looks like |
|---|---|---|
| 1 | Ad hoc | Nothing written, or it depends on one person. |
| 2 | Documented | Written, but owner, trigger or end point is missing. People wait and chase. |
| 3 | Owned | One owner, clear start and end. Some friction at handoffs. |
| 4 | Smooth | Up to date; nobody waits, chases or asks twice. |
| 5 | Loved | Measured, reviewed regularly, improved from feedback. |

Caps keep it honest: no owner, or no trigger or end point → clarity at most 2; not edited for 12+ months → flagged, clarity at most 3; strong Slack friction → experience at most 2.

**What could be automated:** every process also gets 1–3 concrete automation ideas — the step, what would run by itself, and with which kind of tool (HR system, ATS, form, Slack workflow, e-signature). The auditor automates reminders, paperwork and status, never a decision about a person.

### The journey

Attract · Recruit · Pre-board · Onboard · Develop · Perform & reward · Engage & retain · Offboard & alumni.

## Install

1. In the Claude desktop app (Pro plan or above), open **Customize → Plugins → Add → Add marketplace**, and enter `ChabryM/agents`.
2. Install **process-auditor** from that marketplace.
3. Open **Settings → Connectors** and connect **Notion** (where your processes live) and, optionally, **Slack** (evidence from public channels). Read access is enough.
4. Choose a working folder (or a Project) for your conversations: the auditor keeps its settings and results there (see below).
5. Start a new conversation and paste: "Initialize my process auditor: set up my company, my team and the report language, and connect Notion and Slack."

In Claude Code, install it in one step:

```
/plugin install process-auditor --marketplace ChabryM/agents
```

## Try it in 2 minutes

Type **"Show me a demo"**. The auditor runs end to end on a fictional company, Halden Robotics (152 people, 12 processes spread across 11 Notion-style pages in French and English, anonymous Slack counts). No connector needed, nothing is read outside the plugin.

You'll see the journey artifact fill in step by step: the processes list (including a page that holds two processes and an old copy that gets merged), every score ("6 of 12 processes are efficient, 6 need work. Offboard & alumni is the weakest stage."), the automation ideas, and the By owner view. Then ask "Prepare my meeting about interview scorecards."

## Privacy & safety

- **Read-only.** It never creates, edits or deletes anything in Notion or Slack. The only exception, if you turn it on: one private Slack message to yourself when a long analysis ends.
- **Slack is aggregated and anonymous.** Only counts by theme, from public channels. No employee names, no message text, no private channels or DMs.
- **Nothing leaves your Claude.** The auditor uses your own connectors; settings and results are saved as files in your working folder.
- **Processes in any language.** Reports are written in the language you choose at setup.

## Where settings and results are kept

In a `process-auditor/` folder inside your working folder:

| File | Content |
|---|---|
| `settings.yaml` | Company, team, report language, Notion scope, Slack channels, mode |
| `process-list.json` | The confirmed list of processes, their stage, copies and search coverage. The next update starts from it. |
| `results.json` | Scores, evidence, fixes and interview material |
| `journey.html` | The latest journey artifact |

If no working folder is available, the auditor shows your settings as a block to paste into your Claude Project instructions.

## Change the scale or the journey

Everything easy to change lives in plain files, not inside the skills:

- `config/maturity-scale.md` — the levels, the caps, the scoring rule, confidence. The single source of truth for scoring.
- `config/journey.default.yaml` — the 8 stages, their descriptions and the FR + EN keywords used to classify pages. Keep the stage `id`s stable.
- `config/settings.template.yaml` — the settings the setup fills in.

## How it is built

```
process-auditor/
├── .claude-plugin/plugin.json
├── config/        journey, maturity scale, settings template
├── references/    shared conventions (paths, state, data model, rules)
├── skills/        initialize, update-process-list, score-process, score-journey, heatmap, deep-dive, demo
├── agents/        process-finder (one Notion search pass; four run in parallel), process-scorer (scores one process; several run in parallel)
├── templates/     heatmap.html, process-report.md, interview-brief.md
├── demo/          fictional dataset and its reference results
└── evals/         test cases
```

## Status

- **Demo mode:** ready.
- **Live mode (Notion + Slack):** **beta.** Please report anything that does not work.
- **Owners' photos:** shown when the Notion connector returns a profile picture; otherwise, and always in the demo, initials are shown.
- **Search limits:** about 30 pages or databases read per stage pair (about 120 per update), and at most 25 processes in the list.

## Roadmap

- Edit or swap the journey from the conversation (candidate journey, manager journey).
- Write back to Notion: a results database, improved process drafts as **new** pages, interview briefs.
- Interview debrief: paste the notes from the owner meeting to update the score and the fixes.
- Track progress: re-score and compare before / after.

## Web demo

Web demo: _link to come_
