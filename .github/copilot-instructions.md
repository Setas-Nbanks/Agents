# Project Copilot Instructions

## Autonomous Execution Default

Continue automatically when the implementation path is clear.
Do not ask for permission, confirmation, approval, or whether to continue.
Only ask questions when a real ambiguity, missing requirement, or missing access blocks safe progress.

## Ask Questions Only When Blocked

Ask clarifying questions before starting work only when:
- Requirements are ambiguous or incomplete
- Multiple valid implementation approaches exist
- Business logic implications are unclear
- You're unsure about scope (which services, files, or components are affected)
- Test requirements aren't specified
- Breaking changes might be involved

When requirements are clear enough to proceed, act without asking for permission or confirmation.

## Architecture Overview

<!-- CUSTOMIZE: Replace with your project's actual architecture -->
**[Describe your application architecture here]**
For implementation details and roadmap context, use `.github/docs/` files.

## Documentation And Tracking Definition Of Done

- For substantive changes affecting behavior, setup, deployment, operations, configuration, or user or developer workflows, update the relevant repository docs as part of completion.
- Put developer-facing setup, runtime, deployment, and operator guidance in repository docs. Do not leave that guidance only in planning or architecture pages.
- Avoid spam updates. Touch only the documentation artifacts materially affected by the change.

## Critical Rules

| Rule | Why |
|------|-----|
| **Autonomy by default** | Continue execution without routine permission checks when the path is clear |
| **No explanatory comments** | Self-documenting code |
| **Never commit** | Team validates code before committing |
| **Pending Validation before Done** | Agent-completed tasks use "Implemented — Pending Validation". Only mark "Done" after the user explicitly validates |

## Development Workflows

<!-- CUSTOMIZE: Point to your project's docs -->
Use the repo docs as the source of truth for implementation progress and validation guidance.

## Agents

| Agent | Purpose |
|-------|---------|
| `@cto` | Orchestrator — plans, delegates to other agents, performs final gate review |
| `@dev` | Developer — implements features and fixes, updates tests, runs build/test validation |
| `@qa` | QA validator — validates the already-built application through browser and focused checks |
| `@improver` | Meta-agent — improves the agent system across agents, prompts, docs, instructions |
