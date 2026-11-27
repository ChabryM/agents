# Maturity scale — single source of truth

Every skill and agent reads this file at run time. Never hard-code the levels elsewhere.
Edit this file to change the scale, the caps or the scoring rule. Caps (section b) apply to clarity and experience; automation has no cap.

## a) Three checks, each rated 1–5

These are the inputs to the score. Rate each one on its own, from the evidence.

| Level | Name | Clarity & ownership | Experience (employees & managers) | Automation |
|---|---|---|---|---|
| 1 | Ad hoc | Nothing written; depends on one person's memory | People don't know what happens or when | Fully manual: every step depends on someone remembering to do it |
| 2 | Documented | Written, but owner, trigger or end point is missing or unclear | Frequent waiting, chasing, repeated questions | Templates or documents exist, but people start, send and chase everything by hand |
| 3 | Owned | One named owner, clear trigger and end point, followed in practice | Works, with some friction at handoffs | Main steps run in a tool (ATS, HR system, form), with manual handoffs or data typed twice |
| 4 | Smooth | Up to date (edited in the last 12 months), no gaps between tools | No waiting, no chasing, nobody asks twice | Triggers, reminders and status updates are automatic; people only decide |
| 5 | Loved | Reviewed regularly with data | Feedback loop in place; improved from feedback | Automated end to end, and the data it produces is collected and used to improve it |

### How to rate (guidance)

**Clarity & ownership** — what the document says.
- Look for: a named owner, a trigger (what starts it), an end point (what "done" means), ordered steps, who does each step, deadlines, where things are stored, the date of the last edit.
- A list of topics with no order, no owner and no end ("à penser", "things to remember") is level 1.
- "See with <person>" / "ask <person>" as the main instruction means the process lives in one person's head: level 1.
- Owner, trigger and end point are written, but a key handoff between steps or people is missing, or a core element is left to each team with no shared base: level 2.
- Owner, trigger, end point, steps with owners and deadlines: level 3. Add "edited in the last 12 months" and no gap between steps or tools: level 4.
- A process that is itself reviewed on a schedule, using data (rates, delays, survey results): level 5.
- Content that is clearly wrong today (for example legal rules that have changed) is a gap: rate at most 2.
- Information held back on purpose (to avoid bias, for confidentiality) with **nothing handed over in its place** is a handoff gap: the next person works without context. Name the benefit the rule protects, and look for a fix that keeps it (for example a short handoff note that shares what was covered, not the scores).
- Several copies of the same process (an old version still open, duplicates, translations that differ) are a clarity gap: "which one is right?". Name the copies in the evidence. It is a gap, not a cap.
- When a process is one section of a longer page, rate only that section; the rest of the page is not evidence.

**Experience (employees & managers)** — what living the process feels like.
- Use the document (deadlines promised to people, reminders, status visible, things left "recommended" or "if possible") and the Slack evidence when connected.
- A step that depends on someone remembering, with nothing to remind them, before a deadline that matters: level 1–2.
- Promised response times, automatic reminders, visible status: level 3–4.
- Measured satisfaction or completion and changes made from people's feedback: level 4–5. Level 5 needs a feedback loop that has actually changed the process.
- Without Slack evidence, judge from the document only and lower the confidence.

**Automation** — how much of the process runs by itself.
- Look for: tools named (ATS, HR system, payroll, form, survey tool, e-signature), automatic reminders or notifications, statuses people can see, data that flows from one tool to another, dates computed by a system.
- Steps that say "think of", "remember to", "inform", "ask", "see with" with no tool behind them are manual.
- Rate what the document says is in place today, not what could be done.
- Not having automation is a lost point like any other: give evidence (`area: automation`) with its location.
- **What could be automated:** for every process, list 1–3 concrete ideas in `automation_ideas` — the step, what would run by itself, and with which kind of tool (HR system, ATS, form, Slack workflow, e-signature, calendar). Prefer the tools the document already mentions. Never suggest automating a decision about a person (hiring, ending a trial period, pay): automate the reminder, the paperwork and the status around it.

## b) Caps

Apply after rating. A cap only lowers a level, never raises it. Say in the evidence which cap applied.

- **No identifiable owner** (no "Owner" property or owner line in the page) → clarity ≤ 2.
- **No trigger or no end point** → clarity ≤ 2.
- **Not edited for more than 12 months** (compared with the audit date) → flag "possibly outdated"; clarity ≤ 3.
- **Strong Slack friction on the process's topic** → experience ≤ 2.
  - Strong friction = 8 or more messages in 90 days on the process's topic, all themes added up.
  - 3 to 7 messages = moderate friction: mention it as a signal; it usually keeps experience at 3 or below, but it is not a hard cap.
  - 0 to 2 messages = no friction signal. Few messages after a fix is a good sign; say so.

## c) One score per process

This is what the user sees everywhere.

- `score = average(clarity, experience, automation)`, rounded half up (4, 3 and 4 → 4; 2, 1 and 1 → 1; 2, 2 and 1 → 2).
- Score names: **1 Ad hoc, 2 Documented, 3 Owned, 4 Smooth, 5 Loved.**
- **Stage score** = average of its processes' scores, rounded half up. Each process keeps its own score next to its title, so a weak process is never hidden behind a good one.
- A stage with no process has no score: it is shown as a gap ("No process found"), never as 1.
- **"100% efficient"** = every process of the journey scores 4 or 5. **"Efficient"** = score 4 or 5. **"Need work"** = score 1 or 2. A score of 3 is neither.
- **Weakest stage** = the scored stage with the lowest stage score. On a tie, pick the one with the lowest single process score, then the later stage in the journey.
- When showing a process, also show the three inputs in one line, so the score can be explained:
  "Average of clarity & ownership (4), experience (3) and automation (4)".

## d) Confidence

- **high** — the full page was read and there is direct evidence for all three checks.
- **medium** — one check rests on thin evidence: a very short page, an owner inferred from the last editor with nothing else to go on, or no Slack connected so experience is judged from the document only.
- **low** — the page could only be partly read, or it is unclear whether it is a process or which stage it belongs to.

## e) Evidence rule

- Every lost point needs evidence: the step, sentence or missing element that justifies it, with its location in the document (section heading, step number, "header", "page properties", "whole page").
- Say what works too (`type: good`).
- Short quotes from the process document are fine, in their original language. Slack evidence is counts and themes only (`type: signal`).
