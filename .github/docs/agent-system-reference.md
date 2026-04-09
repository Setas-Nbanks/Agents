# Agent System Reference

Detailed reference for the Improver agent when creating or updating any part of the agent system. For core principles and decision framework, see `.github/agents/improver.md`.

---

## When to Improve

### Automatic Triggers

Call the Improver as a subagent when:

1. A new domain rule or business constraint was discovered for the first time
2. A reusable pattern was developed that could benefit other agents
3. A multi-step workflow was performed that could become a prompt
4. An agent lacked information it should have had
5. A mistake or correction was made and the learning should be captured
6. A new service was created that needs service-specific instructions
7. A feature was implemented without corresponding tests being written or planned
8. Content was duplicated across agents, prompts, skills, or instructions and should be refactored
9. QA or E2E gaps were identified for critical user flows
10. The CTO or any delegated agent failed because of missing instructions, weak routing, incomplete prompts, or another agent-system gap

### CTO Escalation Rule

If the CTO hits an orchestration problem, or a delegated agent fails because the agent system itself is missing guidance, the CTO must call `@improver` with the failure context before retrying the workflow.

### Manual Trigger

The user invokes `@improver` directly for a general system review.

---

## What to Create

### New Skill (`.github/skills/<name>/SKILL.md`)

**Only when**: Knowledge that ANY agent might need at ANY time (skills are global — every agent sees them).

**Quality check**:
- Would multiple different agents need this?
- If only ONE agent needs it → create an agent-specific doc in `.github/docs/` instead

**Frontmatter**: `name` (matching directory name, lowercase with hyphens, max 64 chars), `description` (max 1024 chars). Optional: `argument-hint`, `user-invocable`, `disable-model-invocation`.

### Agent-Specific Doc (`.github/docs/<name>.md`)

**When**: Detailed knowledge only ONE agent needs. Link from that agent's instructions so it loads on-demand.

**Use this instead of a skill when**:
- The content only helps one agent perform its role
- The content is procedural or operational
- The information would add noise if loaded for all agents

### New Prompt (`.github/prompts/<name>.prompt.md`)

**When**: A recurring workflow is performed more than once.

**Frontmatter**: `description`, `agent`. Optional: `name`, `argument-hint`, `model`. Avoid `tools` — prompts inherit from their agent.

**Variables**: `${workspaceFolder}`, `${selection}`, `${file}`, `${input:varName:placeholder}`

### Scoped Instructions (`.github/instructions/<name>.instructions.md`)

**When**: Service-specific or domain-specific context agents need when working on specific files/folders.

**Frontmatter**: `applyTo` (glob pattern) or `description` (semantic matching). Optional: `name`.

### Hooks (`.github/hooks/<name>.json`)

**When**: Deterministic automation needed at agent lifecycle points.

**Events**: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, `SubagentStop`, `Stop`

Each entry needs: `type: "command"`, `command`, optional `timeout` (default 30s), `cwd`, `env`. OS-specific: `windows`, `linux`, `osx` override `command`.

---

## Quality Standards

### Before Creating Any File

1. Check for duplicates in existing skills, prompts, agents, docs, and instructions first
2. Verify accuracy against the codebase or the triggering conversation
3. Keep the change focused on one improvement at a time
4. Follow existing naming and formatting patterns
5. Use the smallest change that solves the real problem

### Content Standards

- Use tables for structured comparisons
- Use checklists for workflows and gates
- Include examples when a rule is easy to misapply
- Reference source files with relative links when possible
- Keep language clear and direct
- Do not add explanatory comments that do not change behavior

### Change Size

- Prefer additions or focused edits over rewrites
- Preserve existing content unless it is redundant or incorrect
- Move information to a tighter scope instead of duplicating it

---

## File Naming Conventions

| Type         | Convention                   | Example                          |
| ------------ | ---------------------------- | -------------------------------- |
| Skills       | `kebab-case/SKILL.md`        | `permissions-menu/SKILL.md`      |
| Agent docs   | `kebab-case.md`              | `agent-system-reference.md`      |
| Prompts      | `kebab-case.prompt.md`       | `create-menu.prompt.md`          |
| Instructions | `kebab-case.instructions.md` | `api-design.instructions.md`     |
| Agents       | `kebab-case.md`              | `backend-dev.md`                 |

---

## Anti-Patterns

- Creating a skill for something only one agent needs (use agent doc instead)
- Creating a skill for something only needed once
- Creating a prompt that's too generic to be useful
- Duplicating content that exists in `copilot-instructions.md` or scoped instructions
- Adding information Copilot already knows (standard patterns, conventions)
