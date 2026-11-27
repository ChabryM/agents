# Shared conventions for every process-auditor skill

Read this file first. It says where things are, which mode to use, and the rules no skill may break.

## 1. Where the plugin files are

`${CLAUDE_PLUGIN_ROOT}` is the plugin folder. If the variable is not substituted in your environment, the plugin folder is two levels above the skill's own folder (`<skill folder>/../..`).

| File | What it is |
|---|---|
| `config/journey.default.yaml` | The journey: stages, descriptions, keywords. The only source for stages. |
| `config/maturity-scale.md` | The scale, the caps, the scoring rule, confidence. The only source for scoring. |
| `config/settings.template.yaml` | The shape of the settings file. |
| `templates/heatmap.html` | Template of the journey artifact (journey view, By owner view, detail panel). |
| `templates/process-report.md` | Output shape for one scored process. |
| `templates/interview-brief.md` | Output shape for the owner interview brief. |
| `agents/process-scorer.md` | Sub-agent that scores one process. |
| `agents/process-finder.md` | Sub-agent that runs one Notion discovery pass (two stages). |
| `demo/` | Fictional dataset used in demo mode. |

## 2. Where settings and results are kept (state)

State lives in a `process-auditor/` folder inside the user's working folder (the folder or project selected in the Claude desktop app):

| File | Written by | Content |
|---|---|---|
| `process-auditor/settings.yaml` | `initialize`, `demo` | Filled-in copy of `settings.template.yaml` |
| `process-auditor/process-list.json` | `update-process-list` | The confirmed list of processes, with `coverage` (data model below, without `levels`, `score`, `evidence`…) |
| `process-auditor/results.json` | `score-process`, `score-journey`, `deep-dive` | Full results, same shape as `demo/expected-results.json` |
| `process-auditor/journey.html` | `heatmap` | Copy of the journey artifact (always written; the only output when artifacts are off) |

Rules:
- If no working folder is available, keep the state in the conversation, and at the end of `initialize` show the settings as a YAML block the user can paste into their Claude Project instructions. Say this once, in one sentence.
- No settings file → behave as `mode: demo` and suggest "Initialize my process auditor" once.
- Never write state anywhere else, and never inside the plugin folder.

## 3. Mode: demo or live

Read `mode` from the settings.

| | Demo | Live |
|---|---|---|
| Company | `demo/company.yaml` | `settings.yaml` |
| Processes | `demo/processes/*.md` (front matter holds title, stage, owner, last_editor, last_edited, language; a `sections` list means one process per section) | Notion pages in the configured scope |
| Slack evidence | `demo/slack-signals.yaml` | Slack search in the configured public channels |
| Audit date | `2026-11-26` (fixed, so results are stable) | Today |
| Reference output | `demo/expected-results.json` | — |

In demo mode, read nothing outside the plugin folder and call no connector.

## 4. Connectors (live mode only)

Tool names can differ between versions. Use the tool that matches the capability; the names below are the expected ones.

| Capability | Expected tool and input |
|---|---|
| List teamspaces | `notion-get-teams`: `{}`, or `{"query": "people"}` |
| Search pages | `notion-search`: `{"query": "onboarding", "page_size": 20}`; optional `"teamspace_id": "<id>"` (one teamspace) or `"page_url": "<url>"` (a page and its sub-pages) |
| Read a page, its child pages and links | `notion-fetch`: `{"id": "<page url or id>"}` — Markdown, last-edited metadata, a `truncated` flag (check it). A database returns `<data-source url="collection://...">` |
| Read database rows | `notion-query-data-sources`: `{"data": {"mode": "rows", "data_source_url": "collection://...", "limit": 50}}` — arguments always inside `data` |
| Pages that link to a page | `notion-list-page-backlinks`: `{"page_id": "<page url or id>", "page_size": 25}` |
| Workspace users (names; photo if returned) | `notion-get-users`: `{}` or `{"query": "<name>"}` |
| Search public Slack messages | Slack `slack_search_public` |
| Send the user a private message to themself | Slack message-sending tool (only for `notify_on_slack`) |

Do not rely on Notion filters that need a Business plan (`title_only`, `last_edited_date_range`, sort by `last_edited`, several teamspaces at once).
If a connector is missing, say so in one sentence and offer demo mode. Never ask the user for tokens or passwords.

## 5. Data model

Use exactly the shape of `demo/expected-results.json`. One process:

```json
{
  "id": "12-depart-collaborateur",
  "title": "Départ d'un collaborateur",
  "section": "",
  "stage": "offboard",
  "language": "fr",
  "last_edited": "2023-06-14",
  "url": "https://… (live mode only)",
  "owner": { "name": "Sophie Martin", "found_from": "owner_field|last_editor|none" },
  "copies": [ { "title": "…", "url": "…", "last_edited": "YYYY-MM-DD" } ],
  "levels": { "clarity": 1, "experience": 1, "automation": 1 },
  "score": 1,
  "confidence": "high|medium|low",
  "summary": "Two sentences.",
  "evidence": [ { "area": "clarity|experience|automation", "type": "good|gap|signal", "finding": "…", "location": "…" } ],
  "automation_ideas": [ { "step": "…", "idea": "…", "tool": "HR system|ATS|form|Slack workflow|e-signature|…" } ],
  "slack": [ { "theme": "…", "count": 7 } ],
  "issues": ["…"],
  "fixes": ["…"],
  "interview": { "hypotheses": ["…"], "questions": ["…"], "signals": ["…"] }
}
```

The results file wraps the processes:

```json
{
  "company": "…", "team": "…", "audited_on": "YYYY-MM-DD", "journey": "Employee journey",
  "stages": [ { "id": "attract", "name": "Attract", "gap": "Only for a stage with no process: one sentence." } ],
  "coverage": { "teamspaces": ["…"], "searches": 0, "pages_read": 0, "databases_read": 0,
                "stages": { "attract": { "confidence": "high|medium|low", "note": "Where it looked, what may be missing." } } },
  "processes": [ … ],
  "scoring_rule": "score = average of clarity, experience and automation levels, rounded half up; stage score = average of its process scores, rounded half up"
}
```

- `id`: in live mode, a short kebab-case slug of the title (prefix with a 2-digit order if titles clash).
- **Owner rule:** the page's "Owner" property (or an explicit owner line at the top of the page) → `owner_field`; otherwise the last editor → `last_editor`, and say "no named owner (last edited by …)"; otherwise `none`.
- `summary`, `evidence.finding`, `issues`, `fixes`, `interview`: written in the **report language**. Quotes from the document stay in their original language, in quotation marks.
- `url`: live mode only.
- `section`: the heading of the section when one page holds several processes, else `""`. The title is then "Page title · Section", and scoring reads only that section.
- `automation_ideas`: 1–3 concrete things that could run by themselves (step, idea, kind of tool). Never a decision about a person.
- `copies`: other versions of the same process (older copies, duplicates, translations), most recent first. Empty list if none. More than one copy is a clarity gap ("which one is right?") and appears in the evidence.
- `coverage` (list level): how the discovery searched, per stage.
- `interview.brief` (optional, string): the Markdown interview brief written by `deep-dive`, shown in the process's detail panel.
- Top-level `owners` (optional): `{ "<owner name>": { "photo": "data:image/…;base64,…" } }` — only for photos embedded in live mode (§8).

## 6. Rules no skill may break

- **Read-only.** Never create, edit, move or delete anything in Notion or Slack. The only exception: when `notify_on_slack: true`, one private Slack message to the user themself at the end of a long analysis.
- **Privacy.** Slack is evidence only as aggregated, anonymous counts by theme, from public channels. Never write an employee's name from Slack, never quote a Slack message, never use private channels or DMs as evidence. Names of process owners come from the process pages only.
- **Any language in, report language out.** Processes can be in any language. Write reports in `report_language` (default: the language the user writes in).
- **Evidence.** Every lost point cites the step, sentence or missing element, with its location. Say what works too.
- **Scale from the config.** Read `config/maturity-scale.md` every run; never rely on remembered levels.
- **Tone.** Precise and calm. A finding about a process, never a judgment of a person.

## 7. Asking the user: clickable forms

Whenever a step needs input from the user, ask through clickable choices, not free-text questions in the chat.

- Use the question / choice tool the Claude app provides (for example `AskUserQuestion`) when it is available. **At most 4 questions per form**, 2–4 options each; put the recommended option first. The tool adds "Other" for free text, so never add it yourself.
- Use multi-select for "which of these" questions (pages to exclude, channels, stages).
- Only names (company, user, team) and pasted links are free text; group free-text fields in one form or one message.
- If no choice tool is available, fall back to one short numbered list per question, all in one message, and accept answers like "1, 3".
- Build options from what you found (teamspaces, pages, channels, weakest processes), never from guesses.

## 8. The journey artifact: one artifact, updated at each step

There is **one** journey artifact per audit. It is created by `initialize` (or `demo`) and updated by every later step. Only the `heatmap` skill draws it, from `templates/heatmap.html`.

| Step | What the artifact shows |
|---|---|
| `initialize` / `demo` | The 8 stages, empty, with the company and team name |
| `update-process-list` | Process titles in their stages, empty stages hatched, coverage per stage |
| `score-process` / `score-journey` | Scores, colours, the finding as title, the By owner view filled |
| `deep-dive` | The interview brief in the process's detail panel |

- Artifact identifier: **`process-auditor-journey`**, title "Process audit: <company>". Always **update** this artifact (same identifier) rather than creating a new one. Create a new one only if the previous one cannot be found in the conversation or app, and say so in one sentence.
- Also write the same HTML to `process-auditor/journey.html` in the working folder at every step, so the latest state survives between conversations.
- Owners' photos (live mode only): if a Notion tool returns a profile picture URL for an owner, download it, shrink it to about 64 px and embed it as a `data:` image in `owners`. Artifact pages cannot load images from other sites. No picture, no download tool, or demo mode → initials in a coloured circle (the template does this by itself). Photos live only in the user's own artifact and working folder, never anywhere else.
