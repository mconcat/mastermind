---
name: add
description: Register a new project to monitor
argument-hint: "<name> <path>"
allowed-tools: ["Read", "Write", "Bash"]
---

# /mm:add - Add Project to Monitor

Register a new project directory for mastermind to track.

**Works from any directory** - reads vault location from global config.

## Prerequisites

This command requires mastermind to be initialized. If `~/.claude/mastermind.local.md` doesn't exist, prompt the user to run `/mm:init <vault-path>` first.

## Behavior

1. **Parse Arguments**
   - `<name>`: Short identifier for the project (e.g., "my-webapp")
   - `<path>`: Absolute path to the project directory

2. **Validate**
   - Check that path exists and is a directory
   - Check that project name isn't already registered
   - Warn if path doesn't appear to be a code project (no common project files)

3. **Update Configuration**
   - Read existing `config.yaml` (or create if doesn't exist)
   - Add new project entry
   - Write updated config

4. **Create Project Directory Structure**
   In the vault, create:
   ```
   projects/[name]/
   ├── spec.md        # Empty template
   ├── status.md      # Initial status
   └── sessions/      # Empty directory
   ```

5. **Confirm and Suggest Next Steps**
   - Confirm project added
   - Suggest running `/mm:plan [name]` to create spec
   - Suggest running `/mm:sync [name]` to pull existing session history

## Arguments

- `<name>`: Required. Short project identifier (kebab-case recommended)
- `<path>`: Required. Absolute path to project directory

## Examples

```
/mm:add my-webapp /home/user/projects/my-webapp
/mm:add rust-lib /home/user/code/rust-library
```

## config.yaml Format

```yaml
projects:
  my-webapp:
    path: /home/user/projects/my-webapp
    description: React web application  # optional, can add later
  rust-lib:
    path: /home/user/code/rust-library
```

## Initial spec.md Template

```markdown
# [Project Name] Specification

**Created**: [date]
**Last Updated**: [date]

## Purpose

[To be defined - run /mm:plan to fill this in]

## Scope

### In Scope
- [To be defined]

### Out of Scope
- [To be defined]

## Success Criteria

[To be defined]

## Current Phase

[To be defined]
```

## Initial status.md

```markdown
# [Project Name] Status

**Last Updated**: [date]
**Last Synced**: Never

## Current State

Project registered but not yet synced. Run `/mm:sync [name]` to pull session history.
```

## Error Handling

- If path doesn't exist: Error with message
- If name already exists: Error, suggest different name or update existing
- If path already registered under different name: Warn but allow (same project, different alias)
