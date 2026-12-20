# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents that will build Mona's Project Pulse dashboard. All agent definitions live in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks the request into phases, delegates to the specialists with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. It does not implement anything itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repo and docs, then returns an implementation plan with ordered steps, file assignments, dependencies, edge cases, validation expectations, and open questions. It writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements code, fixes bugs, and writes logic within its assigned files. It also creates run support such as `.vscode/launch.json` (with `cwd` set to `${workspaceFolder}/app`, opening `index.html`). | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, and visual design. It builds a polished, responsive dashboard with project cards, status badges, and clear priority treatment, using CSS hooks like `.dashboard` and `.project-card`. | `.github/agents/designer.agent.md` |

## Workflow

1. The Orchestrator asks the Planner for a plan.
1. The Orchestrator splits the plan into phases and assigns file scopes to the Coder and Designer.
1. The Orchestrator verifies the integrated result and reports back.

All agents are told not to stage, commit, or push. I control git through Copilot CLI prompts.
