# Instructions for Claude

This is a **public showcase** repository of AI agents (Claude skills), visible to potential clients and recruiters.
Agents are developed and tested in a separate private workshop repository; only finished, tested agents are released here.

## Language
Write **everything in this repository in English**: agent names, descriptions, SKILL.md content, READMEs, comments, commit messages.

## Hard rules
- Never write a company name (current or past employer, client) in files, folder names, agent names or commit messages, unless the maintainer explicitly asks for it.
- Never commit client data, real transcripts, personal data or credentials. Examples must be fictional.
- Do not draft or experiment here: work-in-progress belongs in the private workshop.
- Ask before any `git push`, and before deleting files.

## Structure: one agent = one plugin
```
.claude-plugin/marketplace.json        ← one entry per agent
plugins/<agent-name>/
├── .claude-plugin/plugin.json         ← agent name, version, description
└── skills/<agent-name>/
    ├── SKILL.md
    ├── references/
    └── evals/evals.json
```
Users add the marketplace once and install only the agents they want: `/plugin install <agent-name>@chabrym-agents`.

## Release checklist
- [ ] English only, no company names, no client data.
- [ ] `SKILL.md` named exactly, under 500 lines, `name` in kebab-case without "claude" or "anthropic", `description` states what and when.
- [ ] `evals/evals.json` present.
- [ ] Agent entry added to `.claude-plugin/marketplace.json`; manifests validated (`claude plugin validate .`).
- [ ] README agents table and CHANGELOG updated.
- [ ] One clean commit per release, e.g. `release: <agent-name> v1.0.0`.

## Commits
Keep history clean and readable: Conventional Commits (`release:`, `fix:`, `docs:`), one commit per release or fix.
