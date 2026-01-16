# Session Report Properties

Session reports capture the valuable information from Claude Code conversations. They are written as **readable narratives** (like technical blog posts), not rigid templates.

## Core Properties

### Goal
What was the user trying to accomplish in this session?

- Extract from initial user messages
- May evolve during the session
- Note if goal shifted or was refined

### Outcome
What was actually achieved?

- Success: Goal fully accomplished
- Partial: Some progress, work remains
- Blocked: Hit an obstacle that prevented progress
- Pivoted: Changed direction based on discoveries

### Decisions
Technical and architectural choices made during the session.

- What was decided
- Why (rationale, tradeoffs considered)
- Alternatives that were rejected
- Impact on future work

### Issues & Fixes
Problems encountered and how they were resolved.

For each significant issue:
- **Symptom**: What was observed
- **Root cause**: What was actually wrong
- **Fix**: How it was resolved
- **Code quote**: If the fix is non-obvious, quote the relevant code

### User Frustrations
Pain points and frustrations expressed by the user.

Indicators:
- "still not working", "again", "why does this keep..."
- Repeated attempts at the same thing
- Expressions of confusion or annoyance

Capture:
- What caused the frustration
- Whether it was resolved
- Patterns (recurring frustrations suggest systemic issues)

### User Preferences
Style and approach preferences revealed during work.

- Code style preferences
- Architectural preferences (simple vs. flexible, explicit vs. implicit)
- Tool preferences
- Communication style preferences

### Significant Code
Code worth quoting verbatim in the report.

Quote code when:
- It's a bug fix (show before/after or just the fix)
- It establishes an architectural pattern
- It's a workaround for a known issue
- It's a configuration that was tricky to get right
- The error message was key to diagnosis

Don't quote code when:
- It's routine/obvious
- It's just exploration
- It would be too long without adding value

### Unfinished Work
Tasks that were started but not completed.

- What was left incomplete
- Why (ran out of time, blocked, deprioritized)
- What would be needed to complete it
- Questions that remained unanswered

### Learnings
Insights and patterns discovered that apply beyond this session.

- How this codebase works
- Effective debugging approaches
- Patterns in the domain
- Things to remember for next time

## Writing Style

**DO:**
- Write in third person or neutral voice
- Use natural paragraph flow
- Include context for code quotes
- Be specific about what happened
- Vary structure based on content

**DON'T:**
- Force empty sections
- Use rigid markdown headers if content doesn't warrant
- Include every detail (summarize routine work)
- Lose the narrative thread

## Adaptive Structure

The report structure should adapt to the conversation:

**Short session (few exchanges)**:
Brief narrative covering goal, what happened, outcome.

**Debugging session**:
Focus on issues, diagnosis process, fixes. Quote error messages and fix code.

**Feature implementation**:
Focus on decisions, architectural choices, code patterns established.

**Exploratory session**:
Focus on learnings, discoveries about the codebase.

**Frustrated session**:
Focus on what went wrong, user frustrations, what finally worked (or didn't).
