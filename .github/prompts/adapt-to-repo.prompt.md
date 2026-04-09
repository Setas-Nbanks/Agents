---
description: "Analyze the current repository and adapt the agent system template to match the project's tech stack, structure, build commands, and conventions"
agent: improver
argument-hint: "Optional: specific areas to focus on or integrations to configure (e.g., 'Jira project KEY', 'monorepo', 'Python backend')"
---

# Adapt Agent System to This Repository

Analyze the current repository and customize all `.github/` agent configuration files to match the project's actual tech stack, structure, conventions, and workflows.

**Additional context** (optional): ${input:context:Specific areas to focus on, integrations to configure, or project management tool details}

## Process

### 1. Analyze Repository

Spawn a research subagent to discover:

**Structure**:
- Root files: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `pom.xml`, `build.gradle`, `Makefile`, `Dockerfile`, `docker-compose*.yml`, etc.
- Source directories: `src/`, `lib/`, `app/`, `pkg/`, `cmd/`, etc.
- Test directories: `tests/`, `test/`, `__tests__/`, `spec/`, etc.
- Config files: `.env.example`, `tsconfig.json`, `vite.config.*`, `webpack.config.*`, `jest.config.*`, `vitest.config.*`, `.eslintrc*`, `prettier*`, etc.
- Documentation: `README.md`, `CONTRIBUTING.md`, `docs/`, `wiki/`, etc.
- CI/CD: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, etc.

**Tech Stack**:
- Languages (from file extensions and config files)
- Frameworks (from dependencies or imports)
- Database (from ORM config, migration folders, connection strings)
- Build tools and package managers
- Test frameworks and runners
- Deployment method (Docker, serverless, VM, etc.)

**Conventions**:
- Monorepo vs single-app (look for workspaces config, `packages/`, `apps/`)
- Existing coding standards (linter configs, `.editorconfig`)
- Git workflow (branch naming from CI config, PR templates)
- Existing `.github/` agent files (preserve any that already exist and are customized)

**Build & Test Commands**:
- Read `package.json` scripts, `Makefile` targets, `pyproject.toml` scripts, or equivalent
- Identify: install, build, test, lint, dev server, docker commands
- Determine if `docker compose` or local dev server is the primary dev workflow

### 2. Update copilot-instructions.md

Replace the `<!-- CUSTOMIZE -->` sections with actual project information:

- **Architecture Overview**: Real description of the application (e.g., "Next.js frontend with Express API and PostgreSQL" or "Python FastAPI service with Redis cache")
- **Development Workflows**: Actual build/test/dev commands
- **Add project-specific rules**: Any conventions discovered from linter configs, README, CONTRIBUTING.md

### 3. Update AGENTS.md

No changes needed unless the project has a specific flow that differs from the default.

### 4. Update Agent Files

**dev.md**:
- Fill in the `## Repository Map` section with actual source, test, and config directories
- If the project uses a specific test runner, note it
- If the project uses docker compose for development, note the service names

**cto.md**:
- If the user mentioned Jira/Confluence, add the Atlassian MCP section with the project key and space
- If the project uses GitHub Issues, note that instead
- Remove Atlassian references if not applicable

**qa.md**:
- If there's a running dev server URL (e.g., `localhost:3000`), note it
- If there's a specific QA doc, link it

### 5. Create Scoped Instructions

Based on detected frameworks and patterns, create `.github/instructions/` files. Only create these if the framework has project-specific conventions that differ from defaults:

Examples of useful scoped instructions:
- `api-routes.instructions.md` with `applyTo: "src/api/**"` — API design conventions
- `database.instructions.md` with `applyTo: "prisma/**"` or `applyTo: "**/migrations/**"` — migration safety rules
- `testing.instructions.md` with `applyTo: "tests/**"` — test patterns specific to this project
- `components.instructions.md` with `applyTo: "src/components/**"` — UI component conventions

Do NOT create instructions for things Copilot already knows (standard React, standard Express, etc.). Only add project-specific deviations.

### 6. Report

Present what was customized:

```
## Adaptation Summary

### Detected Stack
- Language: ...
- Framework: ...
- Database: ...
- Test Runner: ...
- Build: ...
- Dev Workflow: ...

### Files Updated
- `.github/copilot-instructions.md` — [what changed]
- `.github/agents/dev.md` — [what changed]
- ...

### Files Created
- `.github/instructions/...` — [what and why]

### Recommendations
- [Any suggested next steps, like creating project-specific prompts]
```
