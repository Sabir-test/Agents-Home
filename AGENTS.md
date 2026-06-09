# Agents-Home

OpenCode project skills and configuration template. Clone into a new codebase to bootstrap agent setup.

## What's inside

- `.opencode/opencode.json` — plugin and MCP configuration
- `.opencode/oh-my-openagent.json` — agent behavior config
- `.opencode/skills/` — reusable project skills

## Available Skills

| Skill | Description |
|-------|-------------|
| `driver-fix` | Troubleshoot and fix driver issues on ASUS laptops and Windows systems |
| `hardware-docs` | Document hardware components, drivers, BIOS, and system configuration |
| `wsl-import-tar` | Import Linux distribution tar files into WSL2 (idempotent) |
| `wsl-setup` | Configure WSL/WSL2, Hyper-V, dual-boot, and virtualization |

## Usage

Clone into a new or existing project:

```bash
git clone https://github.com/Sabir-test/Agents-Home.git .agent-tpl
# or add as remote and merge
```

Then:

1. Customize this `AGENTS.md` for your project
2. Add project-specific skills under `.opencode/skills/<name>/SKILL.md`
3. Update `.opencode/opencode.json` with project-specific MCPs or plugins

## Adding a new skill

Create a skill directory with a `SKILL.md`:

```
.opencode/skills/<skill-name>/SKILL.md
```

The `SKILL.md` must have frontmatter:

```yaml
---
name: <skill-name>
description: What this skill does
license: MIT
compatibility: opencode
---
## What I do

- Task description
- Scope of work

## When to use me

Trigger conditions and usage guidance.
```

Skills are loaded automatically by OpenCode. No registration needed.
