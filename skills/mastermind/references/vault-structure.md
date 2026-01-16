# Mastermind Vault Structure Reference

## config.yaml

Project registry with monitored directories:

```yaml
projects:
  my-webapp:
    path: /path/to/my-webapp
    description: React web application with Node backend
  rust-library:
    path: /path/to/rust-library
    description: Utility library for data processing
  # ... more projects
```

## state/sync-state.yaml

Tracks sync progress per project and session:

```yaml
my-webapp:
  last_synced: "2026-01-16T21:15:00.000Z"
  sessions:
    abc12345-def6-7890-ghij-klmnopqrstuv:
      last_message: "2026-01-16T08:57:54.881Z"
      message_count: 142
      report: "sessions/2026-01-15-implementing-jwt-authentication.md"

rust-library:
  last_synced: "2026-01-16T20:00:00.000Z"
  sessions:
    # ... sessions for this project

last_daily: "2026-01-15"
```

**Note**: The `report` field stores the analyzer-generated filename (not the slug). Filenames follow the format `YYYY-MM-DD-descriptive-title.md`.

## Claude Code Session Storage

Sessions are stored at `~/.claude/projects/[project-hash]/`:

- **Project hash**: Path with `/` replaced by `-`
  - `/home/user/projects/my-app` → `-home-user-projects-my-app`

- **Session files**: `[session-uuid].jsonl`
  - Each line is a JSON record
  - Types: `user`, `assistant`, `system`, `summary`

- **Key fields in JSONL records**:
  ```json
  {
    "sessionId": "abc12345-...",
    "uuid": "message-uuid",
    "parentUuid": "previous-message-uuid",
    "timestamp": "2026-01-08T05:27:01Z",
    "type": "user",
    "slug": "cheerful-dancing-penguin",
    "message": { "role": "user", "content": "..." }
  }
  ```

## projects/[name]/spec.md

Project specification (source of truth). Format varies by project, but should address:

- Purpose and vision
- Scope (in/out)
- Success criteria
- Current phase
- Key architectural decisions
- Constraints and dependencies

## projects/[name]/status.md

Current state summary, auto-updated by sync:

```markdown
# [Project Name] Status

**Last Updated**: 2026-01-16
**Current Phase**: [from spec]

## Recent Activity
- [Summary of recent session reports]

## Active Work
- [Current tasks in progress]

## Blockers
- [Known blockers or issues]
```

## projects/[name]/sessions/YYYY-MM-DD-title.md

Session reports with timestamp-prefixed descriptive names.

**Filename format**: `YYYY-MM-DD-descriptive-title.md`
- **Date**: Session start date (enables chronological sorting)
- **Title**: Hyphen-connected summary of the session (max 10 words)
- **Example**: `2026-01-15-implementing-jwt-authentication.md`

**Why not slugs?** Claude Code generates random slugs like "cheerful-dancing-penguin" which are meaningless. Descriptive titles make it easy to find sessions without opening files.

Reports are narrative documents capturing work done in a Claude Code session. They include YAML frontmatter with the filename. See `report-properties.md` for what properties to capture.

## daily/[YYYY-MM-DD].md

Cross-project daily digest:

```markdown
# Daily Digest: 2026-01-16

## Summary
[High-level summary of today's work across all projects]

## By Project

### my-webapp
[Summary of webapp work today]

### rust-library
[Summary of library work today]

## Key Decisions
[Important decisions made today across projects]

## Tomorrow
[Suggested focus areas]
```
