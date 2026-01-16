---
name: sync
description: Analyze new Claude Code sessions and generate reports
argument-hint: "[project]"
allowed-tools: ["Read", "Write", "Glob", "Bash", "Task", "TodoWrite"]
---

# /mm:sync - Synchronize Session History

Analyze Claude Code session history for monitored projects and generate structured reports.

**Works from any directory** - reads vault location from global config.

## Exact Command Sequence

Execute these steps in order. Do not add exploration or verification steps.

### Step 1: Read Config (3 parallel reads)
```
Read ~/.claude/mastermind.local.md        → get vault path (e.g., ~/Documents/vault)
Read {vault}/config.yaml                  → get project paths
Read {vault}/state/sync-state.yaml        → get last sync state per session
```

### Step 2: List Sessions & Count Lines (2 bash commands)
```bash
# Command 1: List session files (UUID-named only, not agent-*)
ls ~/.claude/projects/{hash}/*.jsonl | grep -v '/agent-'

# Command 2: Count lines in each session file
wc -l ~/.claude/projects/{hash}/[0-9a-f]*-*-*-*-*.jsonl
```
Where `{hash}` = project path with `/` → `-` (e.g., `/home/user/projects/my-app` → `-home-user-projects-my-app`)

### Step 3: Identify Sessions to Process
Compare `wc -l` output with `sync-state.yaml`:
- Session NOT in sync-state → NEW, process it
- Session line count > stored `message_count` → UPDATED, process it
- Session line count == stored `message_count` → unchanged, skip it

### Step 4: Pre-filter Each Session (1 bash command per session)
```bash
jq -c '
  if .type == "summary" then
    { type: "summary", text: .summary }
  elif .type == "user" then
    {
      type: "user",
      ts: .timestamp[0:16],
      text: (
        if (.message.content | type) == "string" then .message.content
        else (.message.content[] | select(.type == "text") | .text) // ""
        end
      )
    }
  elif .type == "assistant" then
    (.message.content[] | select(.type == "text")) as $txt |
    if $txt then
      { type: "assistant", ts: .timestamp[0:16], text: $txt.text }
    else empty
    end
  else empty
  end
' ~/.claude/projects/{hash}/{uuid}.jsonl > /tmp/mm-{uuid}.jsonl
```
Run this for EACH session identified in Step 3.

### Step 5: Spawn Analyzer Agents (parallel Task calls)
For each filtered file, spawn a `mm:conversation-analyzer` agent:
```
Task(
  subagent_type: "mm:conversation-analyzer",
  prompt: "Analyze /tmp/mm-{uuid}.jsonl for project {name}. Session ID: {uuid}",
  run_in_background: true
)
```
**Launch ALL agents in a single message** (parallel execution).

### Step 6: Collect Reports
```
TaskOutput(task_id: {agent1_id}, block: true)
TaskOutput(task_id: {agent2_id}, block: true)
...
```
Each agent returns markdown with YAML frontmatter containing the `filename`.

### Step 7: Write Reports to Vault
Parse `filename` from each report's frontmatter, then:
```
Write {vault}/projects/{name}/sessions/{filename}
```

### Step 8: Update Sync State
Update `{vault}/state/sync-state.yaml` with new session entries:
```yaml
{project}:
  last_synced: "{now}"
  sessions:
    {uuid}:
      last_message: "{timestamp}"
      message_count: {lines}
      report: "sessions/{filename}"
```

### Step 9: Cleanup
```bash
rm /tmp/mm-*.jsonl
```

---

## Prerequisites

If `~/.claude/mastermind.local.md` doesn't exist, prompt user to run `/mm:init <vault-path>` first.

## Arguments

- `[project]` (optional): Sync only the specified project. If omitted, sync all monitored projects.

## Examples

```
/mm:sync              # Sync all monitored projects
/mm:sync my-webapp    # Sync only my-webapp project
```

## Reference

### Project Hash Mapping
`/path/to/project` → `-path-to-project` (slashes become dashes)

Example: `/home/user/projects/my-app` → `-home-user-projects-my-app`

### Session File Pattern
- Main sessions: `{uuid}.jsonl` (e.g., `5db1d5f9-9da6-474e-8e7c-38a3d0b005f9.jsonl`)
- Sub-agents: `agent-{hash}.jsonl` (skip these)

### Frontmatter Parsing
The analyzer returns markdown starting with:
```yaml
---
filename: 2026-01-15-descriptive-title.md
date: 2026-01-15
title: Descriptive Title
---
```
Extract `filename` field to determine output path.

### JSONL Message Structure (Reference Only)
The jq filter in Step 4 handles all parsing. This is for understanding only:
- `message.content` can be a string or array of content blocks
- The jq filter extracts text from both formats automatically
- Empty messages and tool results are filtered out

### Session Continuation Detection

Claude Code sessions can be continued after context limits. Look for messages containing:
`"This session is being continued from a previous conversation that ran out of context."`

These messages include summaries of prior work and indicate a logical continuation.

### Session Statistics (Reference Only)
Typical large session breakdown (no need to check this during sync):
- ~70% assistant messages
- ~30% user messages
- A few summary/system/snapshot records

### Incremental Sync
Only process sessions with file modification time > last_synced_timestamp.

### Subagent Deployment Pattern

**Why subagents are mandatory:**
1. Session files can be 50-100MB with 10,000+ messages
2. Reading a large JSONL into main context would fill it completely
3. Main agent would lose ability to coordinate or write reports
4. Each conversation deserves dedicated analysis context

**How to spawn subagents:**
```
# In a SINGLE message, spawn ALL analyzer subagents in parallel:

<Task tool call 1>
  subagent_type: "mm:conversation-analyzer"
  prompt: "Analyze /tmp/mm-abc123.jsonl for project my-app..."

<Task tool call 2>
  subagent_type: "mm:conversation-analyzer"
  prompt: "Analyze /tmp/mm-def456.jsonl for project my-app..."

<Task tool call 3>
  subagent_type: "mm:conversation-analyzer"
  prompt: "Analyze /tmp/mm-ghi789.jsonl for project other-project..."
```

**Subagent responsibilities:**
- Read and parse the full JSONL file (they have dedicated context for this)
- Extract key information per the conversation-analyzer agent spec
- Return a markdown report (do NOT write files - main agent handles that)

**Main agent responsibilities:**
- Discover which sessions need processing (file listing, timestamps)
- Spawn subagents with correct paths and parameters
- Collect returned reports
- Write/append reports to vault files
- Update sync state

### Handling Continued Sessions

When a session exceeds context limits, Claude Code compacts it and continues. These show up as:
- Same sessionId across multiple context windows
- Messages containing "This session is being continued from a previous conversation..."
- Summary records (`type: "summary"`) capturing compressed context

**For continued sessions:**
1. The subagent should note continuation points in its report
2. Main agent checks if a report already exists for this sessionId
3. If exists: Append new analysis under `## Continuation: [date]` header
4. Track the latest message timestamp in sync state

### Resume/Continuation Handling
- Same `sessionId` = same logical conversation (even if resumed across days)
- Track by session + timestamp to handle resumed conversations correctly
- Agent files (`agent-*.jsonl`) are sub-agents spawned during the session
- `isSidechain: true` identifies messages that are part of sub-agent execution chains

## Error Handling

- If `~/.claude/mastermind.local.md` not found: Guide user to run `/mm:init`
- If vault path doesn't exist: Error, suggest re-running `/mm:init`
- If no `config.yaml` in vault: Guide user to run `/mm:add` first
- If project path doesn't exist: Warn and skip that project
- If no new sessions found: Report "No new activity"
- If analyzer agent fails: Log error and continue with other sessions

## Troubleshooting

### Report Filename Missing or Invalid

If the analyzer returns a report without valid YAML frontmatter, use a fallback filename:
```
{session_id[:8]}-{date}-untitled.md
```
e.g., `a1b2c3d4-2026-01-15-untitled.md`

### jq Not Found

Install with `brew install jq` (macOS) or `apt install jq` (Linux).

### Large Session Takes Too Long

Expected for 100MB+ files. The jq filter is CPU-bound. Filtered output will be 95-98% smaller and fast to analyze.
