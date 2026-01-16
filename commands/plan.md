---
name: plan
description: Create or update a project specification
argument-hint: "[project]"
allowed-tools: ["Read", "Write", "AskUserQuestion", "Glob"]
---

# /mm:plan - Project Specification

Interactively create or update a project specification using the spec-writer skill.

**Works from any directory** - reads vault location from global config.

## Prerequisites

This command requires mastermind to be initialized. If `~/.claude/mastermind.local.md` doesn't exist, prompt the user to run `/mm:init <vault-path>` first.

## Behavior

1. **Determine Project**
   - If project argument provided, use that
   - Otherwise, ask which project to plan

2. **Load Existing Spec**
   - Read `projects/[name]/spec.md` if it exists
   - Identify which properties are already addressed
   - Note gaps that need to be filled

3. **Interactive Spec Writing**
   Using the spec-writer skill, guide through:
   - **Purpose**: Why does this exist?
   - **Scope**: What's in and out?
   - **Success Criteria**: How do we know it's working?
   - **Current Phase**: Where are we now?
   - Plus contextual properties as relevant

4. **Validate Completeness**
   Check that required properties are addressed:
   - [ ] Purpose is clear and specific
   - [ ] Scope has explicit in/out boundaries
   - [ ] Success criteria are verifiable
   - [ ] Current phase is defined

5. **Write Spec**
   - Write updated spec to `projects/[name]/spec.md`
   - Preserve any existing content not being updated
   - Add/update timestamp

## Arguments

- `[project]` (optional): The project to plan. If omitted, will ask.

## Examples

```
/mm:plan              # Ask which project, then guide spec writing
/mm:plan my-webapp    # Plan/update spec for my-webapp
```

## Probing Approach

Don't just ask "what's the purpose?" - probe deeper:

**Purpose**:
- "If this succeeds, what's different?"
- "Who benefits and how?"
- "What problem becomes solvable?"

**Scope**:
- "What will users expect that you WON'T do?"
- "What's the most common misconception?"
- "If you cut half the features, which half stays?"

**Success**:
- "How would you demo this working?"
- "What would make you say 'done'?"
- "What would disappoint you even if it 'works'?"

## New Project Setup

If the project directory doesn't exist in the vault:
1. Create `projects/[name]/` directory
2. Create initial `spec.md`
3. Create empty `status.md`
4. Create `sessions/` directory

Remind user to run `/mm:add` if project isn't in config.yaml.
