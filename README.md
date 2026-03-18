# Claude Agency

A multi-project orchestration framework for coordinating autonomous AI agents across the software development lifecycle. Claude Agency defines specialized agent roles, standardized workflows, and quality gates to manage end-to-end feature development — from ideation through architecture, implementation, testing, and deployment.

## Overview

Claude Agency operates as a "virtual development team" where each agent has a defined role, clear ownership boundaries, and standardized communication protocols. An orchestrator coordinates work by delegating tasks to specialized subagents, enforcing quality reviews at every phase, and maintaining a complete audit trail of all decisions and changes.

### Key Principles

- **Delegation-first**: The orchestrator never implements directly — all work is delegated to specialized agents
- **Quality gates**: No phase proceeds without Judge approval (`APPROVED`, `NEEDS_REVISION`, `REJECTED`)
- **TDD**: Backend follows strict red-green-refactor cycles
- **Trunk-Based Development**: Small, non-breaking commits to main
- **Continuous improvement**: Retrospectives and feedback loops after every 3 completed features

## Architecture

```
claude-agency/
├── CLAUDE.base.md                 # Core orchestration rules & agent registry
├── AGENCY-STATUS.md               # Dashboard of all managed projects
├── .mcp.json                      # MCP server config (Context7 integration)
│
├── .claude/
│   ├── agents/                    # Agent role specifications (20+ agents)
│   └── skills/                    # Executable workflow skills
│
├── system/
│   ├── orchestration/
│   │   ├── workflows/             # Workflow definitions (8 workflows)
│   │   ├── pipelines/             # Testing & analysis pipelines
│   │   ├── continuous-improvement.md
│   │   └── workflow-skill-mapping.md
│   ├── templates/prompts/         # Agent prompt templates with variables
│   ├── formats/                   # Standardized document formats
│   ├── feedbacks/                 # Feedback lifecycle management
│   ├── shared/                    # Security & database checklists
│   ├── conventions/               # Code & review conventions
│   └── cross-project-analysis/    # Historical analysis reports
│
├── knowledge/
│   └── kanban/                    # Task tracking (backlog/todo/ongoing/done)
│
├── sessions/                      # Agent session logs (audit trail)
├── projects/                      # Working project directories (gitignored)
└── snapshots/                     # Local backups before system changes (gitignored)
```

## Agent System

### Agent Registry

| Agent | Purpose |
|-------|---------|
| **Ideator** | Refines ideas into user stories and personas (project-specific) |
| **Architect** | Designs API contracts, database schemas, and system architecture |
| **Backend Developer** | Implements APIs with TDD (Kotlin/Spring Boot) |
| **Frontend Developer** | Implements UI/UX (React Native/Expo or React/Vite) |
| **iOS UX Designer** | iOS UX/UI design, HIG compliance, accessibility |
| **Judge** | Reviews all work with verdicts: APPROVED, NEEDS_REVISION, REJECTED |
| **QA Tester** | Validates features and runs regression testing |
| **Infrastructure Engineer** | Docker, CI/CD, deployment, environment setup |
| **CI Agent** | Build/test verification after commits |
| **Documentation** | Cross-cutting docs, knowledge base, READMEs |
| **Retrospective** | Analyzes completed work for process improvements |
| **Agent Specificator** | Optimizes agent specs and prompt templates |

Agent specs live in `.claude/agents/` and prompt templates in `system/templates/prompts/`.

### Role Boundaries

Each agent has clear file ownership to prevent conflicts:

- **Backend Developer** owns: application config, database migrations, test containers
- **Frontend Developer** owns: package.json, tsconfig, styling config
- **Infrastructure Engineer** owns: Dockerfiles, docker-compose, environment variables
- **Orchestrator** edits only: kanban files, project status, issues dashboard

## Workflows

### Workflow Classification

| Type | Workflow | When to Use | Steps |
|------|----------|-------------|-------|
| Trivial | Quick Fix Flow | Config fixes, typos, dependency bumps | 3 |
| Standard | Standard Feature Flow | New features, endpoints, screens | 14 |
| Standard | Bug Fix Flow | Investigation + fix for reported bugs | Variable |
| Standard | UI Improvements Flow | Visual/UX enhancements | Variable |
| Standard | Feature Improvement Flow | Enhancements to existing features | Variable |
| Epic | Multiple Standard Flows | Multi-feature initiatives | Per sub-feature |

### Standard Feature Flow

```
Ideator → Judge → Architect → Judge → Infrastructure (if needed) → Judge
  → Backend Dev ──┐
                  ├── (parallel) → Judge → QA → E2E Testing → Final Judge
  → Frontend Dev ─┘
```

Each arrow represents a handoff with a structured handoff document. The Judge reviews after every phase and can issue:

- **APPROVED** — proceed to next phase
- **NEEDS_REVISION** — fix and resubmit (max 3 attempts)
- **REJECTED** — reset or start fresh
- **ROLLBACK_TO_PHASE_{N}** — return to an earlier phase

### Supporting Workflows

- **Revision Flow**: Handles NEEDS_REVISION verdicts with structured retry logic
- **Parallel Work Protocol**: Backend and frontend develop concurrently after architecture approval
- **Architecture Amendment**: When implementation reveals a design flaw
- **Phase Rollback**: When a fundamental issue requires returning to an earlier phase

## Quality & Testing

### Performance Standards

- API response times: < 200ms for standard CRUD operations
- Database queries: No N+1 patterns; use JOINs or batch fetches
- Pagination: Required for all unbounded list endpoints
- Indexes: Required on all columns used in WHERE, ORDER BY, or JOIN
- Frontend: 60fps animations, no unnecessary re-renders, lazy loading for lists

### Testing Pipelines

| Pipeline | Purpose |
|----------|---------|
| iOS Testing Pipeline | Native iOS E2E testing |
| React Playwright E2E Pipeline | Web E2E testing with Playwright |
| Prompt Analysis Pipeline | Analyzes prompt quality and effectiveness |
| Agent Analysis Pipeline | Evaluates agent spec quality |
| Workflow Analysis Pipeline | Reviews workflow efficiency |

Visual QA is a mandatory gate in both E2E pipelines — features must pass screenshot-based validation.

## Session Logging & Audit Trail

Every agent session creates a mandatory log file:

```
sessions/
  YYYY-MM-DD/
    YYYY-MM-DDThh-mm-ss_<agent-name>_<short-task-slug>.md
```

Session logs capture: task description, decisions made, files changed, documentation consulted, issues encountered, and handoff information. This provides a complete audit trail and enables context recovery.

## Continuous Improvement

After every 3 completed features:

1. **Retrospective Agent** analyzes session logs and Judge reviews
2. **Proposals** generated for system improvements
3. **Feedback items** created in `system/feedbacks/feedback-ideas/`
4. **User approves** items for implementation
5. **Snapshot** taken before changes (rollback safety)
6. **Implementation** by appropriate agents
7. **Judge verification** of changes

## Kanban Board

Task tracking lives in `knowledge/kanban/`:

| File | Purpose |
|------|---------|
| `backlog.md` | Future work ideas, not yet refined |
| `todo.md` | Prioritized and ready for implementation |
| `ongoing.md` | Currently in progress |
| `done.md` | Completed tasks |

## Active Projects

| Project | Status | Tech Stack |
|---------|--------|------------|
| Flashcards App | Active | Kotlin Spring Boot + React Native/Expo + PostgreSQL |
| AI Fitness Coach | Planned | TBD |
| Time Tracking App | Planned | TBD |

## Configuration

### MCP Integration

Claude Agency uses [Context7](https://context7.com) via MCP for real-time documentation lookup. All implementing agents must consult current docs before writing code (max 3 lookups per task).

Configuration in `.mcp.json`:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

### Key Configuration Files

| File | Purpose |
|------|---------|
| `CLAUDE.base.md` | Core orchestration rules (26 rules), agent registry, workflows |
| `AGENCY-STATUS.md` | Project status dashboard |
| `.mcp.json` | MCP server configuration |
| `system/orchestration/workflows/README.md` | Workflow classification guide |
| `system/templates/prompts/README.md` | Template variable reference |
| `system/formats/session-log.md` | Session log format specification |

## Adding a New Project

1. Create a project directory under `projects/<project-name>/`
2. Add a `CLAUDE.md` in the project root that inherits from `CLAUDE.base.md`
3. Create a project-specific ideator agent and prompt template
4. Register the project in `AGENCY-STATUS.md`
5. Initialize the kanban board in `knowledge/kanban/`

## License

Private repository. All rights reserved.
