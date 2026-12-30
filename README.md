# SDD Skill — Spec-Driven Development for AI Coding Agents

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-2.0-blue)](https://agentskills.io)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-purple)](https://code.claude.com)
[![OpenCode](https://img.shields.io/badge/OpenCode-ready-green)](https://opencode.ai)

A compact, safety-gated workflow that turns unclear or risky coding requests into **controlled, verifiable changes**. The skill format is compatible with agentskills.io-compatible hosts such as Claude Code, OpenCode, OpenAI Codex, and Gemini CLI, subject to the [current license](LICENSE). Compatibility does not grant rights to Anthropic or any other excluded party.

**规范驱动开发（Spec-Driven Development / SDD）**：用于 AI 编程助手的轻量工作流。先澄清目标与约束、收集证据，再做最小安全变更、运行验证并报告结果。适合需求分析、缺陷修复、重构和只读安全审计。

Use the [standard skill file: `sdd/SKILL.md`](sdd/SKILL.md) to inspect the workflow. For a compatible coding-agent harness, install the complete `sdd/` skill folder according to that harness's documented discovery path; do not run a release or modify a project merely to discover the skill.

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

Format-compatibility information for independent third-party users only, subject to Section 2 of [the license](LICENSE); this does not grant Anthropic rights to retain, train on, evaluate or otherwise use project material.

```bash
# Via Plugin Marketplace (recommended)
/plugin marketplace add blackkcold/sdd-skill
/plugin install sdd@blackkcold-sdd-skill

# Or manual install
mkdir -p ~/.claude/skills/sdd
# Copy sdd/SKILL.md and sdd/LICENSE to ~/.claude/skills/sdd/
```

### OpenCode

```bash
# Manual install
mkdir -p ~/.config/opencode/skills/sdd
# Copy sdd/SKILL.md and sdd/LICENSE to ~/.config/opencode/skills/sdd/
```

### Other Tools (Codex, Gemini CLI, etc.)

Copy the `sdd/` folder to the tool's skills directory per its documentation. Keep the included LICENSE with the skill folder. Compatible hosts use the same SKILL.md format.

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
│   ├── SKILL.md          # The skill itself
│   └── LICENSE           # Keep with the skill
├── .claude-plugin/
│   └── plugin.json        # Claude Code Plugin Marketplace config
├── LICENSE                # MITNC-1.0
└── README.md              # This file
```

## License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE). This is a source-available license, not an OSI-approved open-source license. It applies to project-owned material in the current source; earlier valid grants for previously received versions and third-party terms remain unchanged. Tool compatibility does not grant permission to excluded parties.

## Contributing

PRs welcome in this repository. Contributions must comply with the current license; do not transfer project material to excluded parties.
