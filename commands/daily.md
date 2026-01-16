---
name: daily
description: Generate cross-project daily digest
allowed-tools: ["Read", "Write", "Glob"]
---

# /mm:daily - Daily Digest

Generate a cross-project summary of today's work across all monitored projects.

**Works from any directory** - reads vault location from global config.

## Prerequisites

This command requires mastermind to be initialized. If `~/.claude/mastermind.local.md` doesn't exist, prompt the user to run `/mm:init <vault-path>` first.

## Behavior

1. **Determine Date**
   - Use today's date by default
   - Could accept optional date argument for historical digests

2. **Gather Today's Activity**
   For each monitored project:
   - Find session reports from today (`projects/[name]/sessions/`)
   - Read recent status updates
   - Extract key activities, decisions, blockers

3. **Generate Digest**
   Create a readable summary covering:
   - High-level summary of the day
   - Per-project summaries
   - Key decisions made today (across all projects)
   - Blockers encountered
   - Suggested focus for tomorrow

4. **Write Digest**
   - Write to `daily/[YYYY-MM-DD].md`
   - Update any cross-references if needed

## Output Location

`daily/2026-01-16.md` (for today's date)

## Digest Format

The digest should read like a brief status report:

```markdown
# Daily Digest: 2026-01-16

## Summary

Productive day across 2 projects. Made significant progress on authentication
in my-webapp and resolved the SSA closure bugs in rust-library. No major
blockers remaining.

## my-webapp

Worked on user authentication flow. Key accomplishments:
- Implemented JWT token handling
- Added refresh token rotation
- Fixed session persistence issue

Decision: Chose to store refresh tokens in httpOnly cookies rather than
localStorage for security.

## rust-library

Continued SSA IR implementation. Key accomplishments:
- Fixed 3 closure capture edge cases
- Added test coverage for nested functions
- Identified one remaining issue with loop variables

Blocker resolved: The "borrowed as mutable" error was due to capture timing,
fixed by cloning before the loop.

## Key Decisions

1. **my-webapp**: HttpOnly cookies for refresh tokens (security over convenience)
2. **rust-library**: Clone captured variables pre-loop (correctness over performance)

## Tomorrow

Suggested focus:
- my-webapp: Add logout flow and token revocation
- rust-library: Fix remaining loop variable capture issue, then optimization pass

## Time Spent

- my-webapp: ~3 hours (2 sessions)
- rust-library: ~4 hours (3 sessions)
```

## If No Activity Today

If no sessions from today:
- Report "No activity recorded today"
- Show when last activity occurred for each project
- Don't create an empty digest file

## Aggregation Logic

**Key Decisions**: Extract from session reports where decisions were documented.

**Blockers**:
- Current blockers: Still unresolved at end of day
- Resolved blockers: Were blockers but got fixed today

**Tomorrow Suggestions**: Based on:
- Unfinished work from today's sessions
- Current blockers that need attention
- Next items from spec/roadmap
