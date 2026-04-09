# Copilot Agents Template

Drop-in autonomous agent system for VS Code Copilot. Provides a CTO → Dev → QA → Improver agent loop that plans, implements, validates, and self-improves.

## Quick Start

1. Copy the `.github/` folder into your repository root
2. Open VS Code with GitHub Copilot Chat installed
3. Run `/adapt-to-repo` in chat — the improver agent will scan your codebase and customize all files automatically
4. Start using `@cto` for orchestrated work, `@dev` for implementation, `@qa` for validation

## What's Included

```
.github/
├── copilot-instructions.md                  # Project-wide agent behavior
├── AGENTS.md                                # Agent roster and default flow
├── agents/
│   ├── cto.md                               # Orchestrator — plans, delegates, gates
│   ├── dev.md                               # Developer — implements and tests
│   ├── qa.md                                # Validator — browser and API checks
│   └── improver.md                          # Meta-agent — self-improves the system
├── instructions/
│   └── documentation-tracking.instructions.md
├── prompts/
│   ├── improve-agents.prompt.md             # /improve-agents — review and fix agent system
│   └── adapt-to-repo.prompt.md              # /adapt-to-repo — customize template for your project
└── docs/
    └── agent-system-reference.md            # Improver's detailed reference
```

## Agent Flow

```
User Request
    ↓
@cto (plan + delegate)
    ↓
@dev (implement + test)
    ↓
@qa (validate in browser/API)
    ↓
@cto (final gate → done)
    ↓
@improver (capture learnings, optional)
```

## Design Principles

- **Autonomous by default** — agents proceed without asking for permission when the path is clear
- **Self-improving** — the improver agent captures learnings and fixes gaps after every complex task
- **Minimal context** — each file contains only what's needed; less is more
- **Scoped precisely** — information lives in the tightest possible scope
- **QA is mandatory** — every code change goes through validation before completion

## Customization

### After `/adapt-to-repo`

The adapt prompt will:
- Detect your tech stack, build commands, test framework
- Map your repository structure into the dev agent
- Create scoped instructions for detected frameworks
- Update the CTO with your project management tooling

### Manual Tuning

| Want to... | Do this |
|-----------|---------|
| Add project-specific rules | Edit `copilot-instructions.md` |
| Change agent tools or behavior | Edit files in `agents/` |
| Add file-specific guidance | Create `instructions/*.instructions.md` |
| Add recurring workflows | Create `prompts/*.prompt.md` |
| Add cross-agent knowledge | Create `skills/<name>/SKILL.md` |
| Enforce policy deterministically | Create `hooks/*.json` |

### Integrations

The template includes optional Atlassian (Jira/Confluence) integration in the CTO agent. Remove the `## Atlassian MCP Usage` section and `'atlassian/*'` from CTO tools if not needed.

## Requirements

- VS Code with GitHub Copilot Chat extension
- Agent mode enabled in Copilot settings
