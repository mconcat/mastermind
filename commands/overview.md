---
name: overview
description: Dashboard of all monitored projects
allowed-tools: ["Read", "Glob"]
---

# /mm:overview - Project Dashboard

Display a dashboard overview of all monitored projects.

**Works from any directory** - reads vault location from global config.

## Prerequisites

This command requires mastermind to be initialized. If `~/.claude/mastermind.local.md` doesn't exist, prompt the user to run `/mm:init <vault-path>` first.

## Behavior

1. **Read Configuration**
   - Load vault path from `~/.claude/mastermind.local.md`
   - Read `config.yaml` to get project list

2. **Gather Project Status**
   For each project:
   - Read `projects/[name]/status.md` for current state
   - Read `projects/[name]/spec.md` for current phase
   - Count recent session reports in `projects/[name]/sessions/`

3. **Present Dashboard**
   Display summary table with:
   - Project name
   - Current phase (from spec)
   - Last activity date
   - Recent session count
   - Status summary (active work, blockers)

## Output Format

Present as a readable summary:

```
## Mastermind Overview

### my-webapp
**Phase**: MVP Development
**Last Activity**: 2026-01-15
**Recent Sessions**: 3

Current focus: Implementing user authentication
Blockers: None

---

### rust-library
**Phase**: Optimization
**Last Activity**: 2026-01-14
**Recent Sessions**: 5

Current focus: SSA IR implementation
Blockers: Closure capture edge cases

---

## Cross-Project Notes
- 2 projects with recent activity
- 1 project has blockers
```

## When Projects Are Missing

If a project in config.yaml has no vault data yet:
- Show as "Not yet synced"
- Suggest running `/mm:sync`

## If No Projects Configured

If config.yaml doesn't exist or is empty:
- Explain that no projects are monitored yet
- Suggest running `/mm:add <name> <path>` to add projects
