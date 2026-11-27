# Agents for Claude

A curated collection of AI agents for Claude.
Each agent is a skill: a documented method, deliverable templates and test cases that Claude follows to produce consistent, professional results.

**Pick what you need:** every agent is packaged as its own plugin, so you install only the agents that are useful to you.

## Agents

| Agent | What it does | Version |
|---|---|---|
| [process-auditor](plugins/process-auditor) | Audits People processes along the employee journey, scores each one from 1 to 5 with evidence, shows a journey heatmap and prepares the talk with the owner of a weak process. | 1.0.0 |

## Install

**1. Add the marketplace (once)**

- **Claude app (web or desktop):** Customize → Plugins → Add → Add marketplace → enter `ChabryM/agents`.
- **Claude Code:** `/plugin marketplace add ChabryM/agents`

**2. Install the agents you want**

- **Claude app:** open the marketplace and select **Add** on each agent you want.
- **Claude Code:** `/plugin install <agent-name>@chabrym-agents`

Turn on automatic sync for the marketplace to receive new versions.

## Design principles

- **One agent, one job.** Each agent has a precise scope and a description that tells Claude when to use it.
- **Independent.** Each agent is its own plugin with its own version: updating one never changes the others.
- **Tested.** Every agent ships with test cases (`evals/evals.json`).
- **Adaptable.** Company-specific context lives in separate reference files, so the method can be reused as is.
- **Text only.** No scripts run on your machine unless documented.

## Repository structure

```
.claude-plugin/marketplace.json        ← catalog: one entry per agent
plugins/
└── <agent-name>/
    ├── .claude-plugin/plugin.json     ← agent identity and version
    └── skills/<agent-name>/
        ├── SKILL.md                   ← agent instructions
        ├── references/                ← templates and context
        └── evals/evals.json           ← test cases
```

A plugin can also hold several skills, agents, config and templates, like `process-auditor`.

## Custom agents

I design and adapt agents to a team's own context and workflows.
Contact: [github.com/ChabryM](https://github.com/ChabryM)
