---
description: "Review and improve the agent system"
agent: improver
argument-hint: "Describe what just happened or what area to focus on, or leave blank for a general review"
---

# Improve Agents

Review the agent system and identify improvements.

**Focus area** (optional): ${input:context:Describe what just happened or what area to focus on, or leave blank for a general review}

## Process

1. **Load reference** — Read `.github/docs/agent-system-reference.md` for creation rules and platform feature checks
2. **Scan** — Spawn a research subagent to audit all files in `.github/agents/`, `.github/prompts/`, `.github/skills/`, `.github/instructions/`, `.github/docs/`. Return only gaps and issues found.
3. **Evaluate** each issue against core principles: minimal context, correct scoping, no duplication, order matters.
4. **Implement** changes directly
5. **Report** what was created, updated, or skipped
