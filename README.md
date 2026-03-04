# Claude Code Orchestra

A multi-agent collaboration framework configuration for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), orchestrating **Claude (Opus 4.6)**, **Codex CLI (GPT-5.3)**, and **Gemini CLI (1M context)** for software development.

## Overview

Claude Code Orchestra configures three AI agents to work together, each leveraging their unique strengths:

| Agent | Model | Context | Role |
|-------|-------|---------|------|
| **Claude Code** (Lead) | Opus 4.6 | 200K | Orchestration, user interaction, task management, code edits |
| **Codex CLI** | GPT-5.3-Codex | — | Planning, architecture design, complex code, debugging |
| **Gemini CLI** | Gemini 3.1 Pro | 1M | Codebase analysis, external research, multimodal reading |

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Claude Code Lead (Opus 4.6 — 200K context)                    │
│  Role: Orchestration, user interaction, task management         │
│                                                                 │
│  ┌──────────────────────┐  ┌──────────────────────┐            │
│  │ Agent Teams (Opus)    │  │ Subagents (Opus)      │            │
│  │ (parallel + comms)    │  │ (isolated + results)  │            │
│  │                       │  │                       │            │
│  │ Researcher ←→ Archit. │  │ Code implementation   │            │
│  │ Implementer A/B/C     │  │ Codex consultation    │            │
│  │ Security/Quality Rev. │  │ Gemini consultation   │            │
│  └──────────────────────┘  └──────────────────────┘            │
│                                                                 │
│  External CLIs:                                                 │
│  ├── Codex CLI (gpt-5.3-codex) — planning, design, complex code│
│  └── Gemini CLI (1M context) — codebase analysis, research,    │
│       multimodal reading                                        │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [Codex CLI](https://github.com/openai/codex) by OpenAI
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) by Google
- Python 3.11+
- [uv](https://docs.astral.sh/uv/) package manager

## Quick Start

1. Click **"Use this template"** on GitHub to create your repository
2. Clone and set up:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
uv sync --all-extras
source .venv/bin/activate
```

3. Launch Claude Code in the project directory:

```bash
claude
```

4. Verify the setup:

```bash
poe all   # runs lint + typecheck + test
```

## Project Structure

```
.
├── .claude/                    # Claude Code configuration
│   ├── settings.json           # Hooks, permissions, environment
│   ├── rules/                  # Coding rules (always loaded)
│   │   ├── coding-principles.md
│   │   ├── dev-environment.md
│   │   ├── testing.md
│   │   ├── security.md
│   │   ├── language.md
│   │   ├── codex-delegation.md
│   │   └── gemini-delegation.md
│   ├── agents/                 # Subagent definitions
│   │   ├── general-purpose.md  # Code implementation + Codex delegation
│   │   ├── gemini-explore.md   # Gemini-powered analysis & research
│   │   └── codex-debugger.md   # Error analysis with Codex CLI
│   ├── skills/                 # On-demand workflows (14 skills)
│   │   ├── startproject/       # Project kickoff with Agent Teams
│   │   ├── team-implement/     # Parallel implementation
│   │   ├── team-review/        # Parallel code review
│   │   ├── plan/               # Implementation planning
│   │   ├── tdd/                # Test-Driven Development
│   │   ├── simplify/           # Code simplification
│   │   ├── checkpointing/      # Session recording
│   │   ├── codex-system/       # Codex CLI reference
│   │   ├── gemini-system/      # Gemini CLI reference
│   │   ├── design-tracker/     # Auto-track design decisions
│   │   ├── research-lib/       # Library research
│   │   ├── init/               # Project initialization
│   │   ├── update-design/      # Update design document
│   │   └── update-lib-docs/    # Update library documentation
│   ├── hooks/                  # Automation hooks (9 hooks)
│   │   ├── agent-router.py     # Route prompts to appropriate agent
│   │   ├── error-to-codex.py   # Detect errors → suggest codex-debugger
│   │   ├── lint-on-save.py     # Auto-lint Python files after edit
│   │   └── ...                 # See .claude/hooks/ for full list
│   └── docs/                   # Shared documentation
│       ├── DESIGN.md           # Architecture & design decisions
│       ├── research/           # Research findings
│       └── libraries/          # Library docs with constraints
├── .codex/                     # Codex CLI configuration
│   ├── config.toml             # Model: gpt-5.3-codex
│   ├── AGENTS.md               # System prompt
│   └── skills/                 # Codex-specific skills
├── .gemini/                    # Gemini CLI configuration
│   ├── settings.json           # Model: gemini-3.1-pro
│   ├── GEMINI.md               # System prompt
│   └── skills/                 # Gemini-specific skills
├── src/agent_orchestra/        # Application code (your code here)
│   └── __init__.py
├── CLAUDE.md                   # Project-specific context (edit this)
├── pyproject.toml              # uv / ruff / ty / pytest / poe config
├── uv.lock                     # Locked dependencies
└── LICENSE
```

## Multi-Agent Workflow

### Skill Pipeline

The core workflow uses three skills in sequence:

```
/startproject <feature>     → Planning (Gemini analysis + Agent Teams)
        │
/team-implement             → Parallel implementation (Agent Teams)
        │
/team-review                → Parallel code review (Agent Teams)
```

### Agent Routing

The `agent-router.py` hook automatically suggests the best agent:

| Trigger | Agent |
|---------|-------|
| File paths: `.pdf`, `.mp4`, `.mp3`, etc. | Gemini CLI |
| Keywords: "design", "plan", "debug", "analyze" | Codex CLI |
| Keywords: "research", "investigate", "survey" | Gemini CLI |

### Hook System

| Hook | Trigger | Action |
|------|---------|--------|
| `agent-router.py` | User prompt | Suggest appropriate agent |
| `error-to-codex.py` | Bash error | Suggest codex-debugger |
| `lint-on-save.py` | File edit/write | Auto-run ruff + ty |
| `post-test-analysis.py` | Test failure | Suggest Codex analysis |
| `post-implementation-review.py` | Large code change | Suggest review |
| `check-codex-before-write.py` | Edit/Write design files | Suggest Codex consultation |
| `check-codex-after-plan.py` | Planning task complete | Suggest Codex review |
| `suggest-gemini-research.py` | WebSearch/WebFetch | Suggest Gemini research |
| `log-cli-tools.py` | Bash/Task complete | Log CLI tool usage |

## Customization

After creating your repository from this template:

1. **`pyproject.toml`** — Update project name, description, and dependencies
2. **`CLAUDE.md`** — Add your project-specific context and instructions
3. **`.claude/rules/language.md`** — Change response language (default: Japanese)
4. **`.claude/rules/dev-environment.md`** — Match your toolchain
5. **`.claude/hooks/`** — Adjust trigger patterns or add new hooks
6. **`src/agent_orchestra/`** — Rename to your package name

### Adding a New Rule

Create `.claude/rules/your-rule.md`:

```markdown
# Your Rule Title

- Rule 1: Description
- Rule 2: Description
```

### Adding a New Skill

Create `.claude/skills/your-skill/SKILL.md`:

```markdown
---
name: your-skill
description: What this skill does
---

# Your Skill

Instructions for the skill workflow...
```

## Development

### Tech Stack

| Tool | Purpose |
|------|---------|
| **uv** | Package management |
| **ruff** | Linting & formatting |
| **ty** | Type checking (Rust-based) |
| **pytest** | Testing |
| **poe** | Task runner |

### Commands

```bash
uv run ruff check .              # Lint
uv run ruff format .             # Format
uv run ty check src/             # Type check
uv run pytest -v                 # Test
poe all                          # All checks
```

## License

[MIT](LICENSE)
