# SDD Skill — Spec-Driven Development for AI Coding Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-2.0-blue)](https://agentskills.io)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-purple)](https://code.claude.com)
[![OpenCode](https://img.shields.io/badge/OpenCode-ready-green)](https://opencode.ai)

A compact, safety-gated workflow that turns unclear or risky coding requests into **controlled, verifiable changes**. Works with any agentskills.io-compatible AI coding agent: Claude Code, OpenCode, OpenAI Codex, Gemini CLI, and more.

## What It Does

SDD (Spec-Driven Development) adds a lightweight process layer to AI coding sessions:

- **Gate 0 — Intake**: Clarify goal, scope, and constraints before any code is written
- **Gate 1 — Evidence First**: Read only the minimum relevant files before editing
- **Gate 2 — SDD Delta Card**: Output a compact change plan before touching code
- **Gate 3 — Execute Smallest Safe Change**: Change only what's needed, nothing more
- **Gate 4 — Verify**: Run the narrowest reliable verification available
- **Gate 5 — Cross-Check + Report**: Validate intent, scope, regression, and safety

## Quick Install

### Claude Code

```bash
# Via Plugin Marketplace (recommended)
/plugin marketplace add blackkcold/sdd-skill
/plugin install sdd@blackkcold-sdd-skill

# Or manual install
mkdir -p ~/.claude/skills/sdd
# Copy sdd/SKILL.md to ~/.claude/skills/sdd/
```

### OpenCode

```bash
# Manual install
mkdir -p ~/.config/opencode/skills/sdd
# Copy sdd/SKILL.md to ~/.config/opencode/skills/sdd/
```

### Other Tools (Codex, Gemini CLI, etc.)

Copy the `sdd/` folder to the tool's skills directory per its documentation. All agentskills.io-compatible tools use the same SKILL.md format.

## Usage

Invoke SDD by mentioning any trigger phrase:

- "Use SDD for this feature"
- "Run SDD on this bug fix"
- "SDD delta card please"
- "安全审计" / "规格驱动" / "需求分析"

Or use the slash command: `/sdd`

### Modes

| Mode | When | What it does |
|---|---|---|
| `feature` | New capability | Define goal, scope, tasks, acceptance |
| `bugfix` | Bug/regression | Root cause → minimal fix → regression check |
| `demo` | Prototype hardening | Preserve behavior, fix only blockers |
| `refactor` | Structure improvement | Before/after equivalence checks |
| `audit` | Code/plan review | Read-only risk assessment |
| `resume` | Mid-session recovery | Build delta from current state |
| `full` | Large project/team | Six-phase gated with constitution |

## Repository Structure

```
sdd-skill/
├── sdd/
│   └── SKILL.md          # The skill itself
├── .claude-plugin/
│   └── plugin.json        # Claude Code Plugin Marketplace config
├── LICENSE                # MIT
└── README.md              # This file
```

## License

MIT — see [LICENSE](LICENSE).

## Contributing

PRs welcome! If you improve the SDD workflow, submit a PR to this repository or to [anthropics/skills](https://github.com/anthropics/skills).
