---
name: deep-dive
description: 'Digs into one weak People / HR process and prepares the meeting with its owner - what the process should do, the gaps with evidence, hypotheses to test, 6-10 open questions easiest first, signs that would confirm or disprove each hypothesis, and fixes to discuss. Use when the user says "dig into the offboarding process", "prepare my meeting with its owner", "Prepare my meeting about interview scorecards", "interview brief for the trial period process", or in French "prépare mon entretien avec la responsable du process", "creuse le process de départ".'
---

# Deep dive and owner interview brief

Goal: a document the user can take into a conversation with the process owner. A conversation, not a verdict.

## Before starting

Read `${CLAUDE_PLUGIN_ROOT}/references/conventions.md`, `${CLAUDE_PLUGIN_ROOT}/config/maturity-scale.md`, `${CLAUDE_PLUGIN_ROOT}/templates/interview-brief.md` and the settings (none → demo mode).

## Method

1. **Find the process** (by title or topic; "its owner" = the process discussed last).
   If the user did not name one, or it is unclear, ask with one clickable choice question (conventions §7): "Which process do you want to prepare?" — options = the weakest scored processes (lowest score first, up to 4, each label "Title (score)"). "Other" lets them name another.
2. **Load its result** from `process-auditor/results.json`. If it is not scored yet, score it first with the `score-process` method.
3. **Re-read the process in full** (demo: `demo/processes/<id>.md`; live: `notion-fetch`), plus its Slack evidence (demo: `demo/slack-signals.yaml`; live: public channels, 90 days, counts and themes only). Look for what the score summary did not cover: handoffs between people, steps that wait on someone, deadlines that matter (legal, payroll, start dates), what happens when the owner is away.
4. **Write the brief** with `templates/interview-brief.md`, in the report language:
   1. What the process is supposed to do — one paragraph, from its trigger to its end point.
   2. The gaps, each with its evidence and location; then 1–2 things that already work.
   3. **Hypotheses to test with the owner**, phrased as questions to check ("We think step 4 waits on IT — true?"). 2–4 of them.
   4. **6–10 open questions, easiest first.** The first one asks why the process is the way it is.
   5. Signs that would **confirm or disprove** each hypothesis (a table: hypothesis, confirms, disproves).
   6. Proposed fixes, to discuss, not to impose — each with what it would change for employees or managers.
5. **Save** the brief as Markdown in the process's `interview.brief` in `process-auditor/results.json`, and **update the journey artifact** with the `heatmap` skill: the brief appears in that process's detail panel (same artifact, conventions §8).
6. Offer to adjust the tone or shorten it to one page.

## Rules

- Tone: curious and respectful. Assume there was a good reason for the current design (for example, hiding interview scorecards avoids bias); look for a fix that keeps that benefit.
- Judge the process, never the person.
- Slack: counts and themes only, no names, no quotes.
- Legal topics: say what may have changed and suggest checking with a legal adviser; no legal advice.
- Read-only on Notion and Slack.

## Final check
- [ ] All 6 sections present.
- [ ] 6–10 questions, the first asks "why".
- [ ] Each hypothesis has a confirm and a disprove sign.
- [ ] Every gap has evidence with a location.
- [ ] Brief saved and shown in the journey artifact's detail panel.
