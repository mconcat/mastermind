# Spec Properties Reference

Detailed definitions and examples for each spec property.

## Core Properties

### Purpose

**Definition**: The fundamental reason the project exists.

**Good Example**:
> This project provides a lightweight JavaScript runtime for resource-constrained environments (blockchain VMs, embedded systems). It enables developers to write familiar JS code that compiles to efficient, deterministic bytecode, bridging the gap between JS developer experience and constrained execution environments.

**Bad Example**:
> A JavaScript interpreter.

**Probe Questions**:
- What pain does this solve?
- What's impossible or painful without this?
- Who specifically needs this?

---

### Scope

**Definition**: Explicit boundaries of what the project will and won't do.

**Good Example**:
```
IN SCOPE:
- ES2020 syntax support (except dynamic import)
- Synchronous execution model
- Integration with CosmWasm, Solana, NEAR
- Deterministic execution (same input → same output)

OUT OF SCOPE:
- Async/await (fundamentally incompatible with determinism)
- DOM APIs (no browser environment)
- Node.js compatibility (different use case)
- JIT compilation (this is bytecode-interpreted only)
```

**Bad Example**:
> We'll implement JavaScript features as needed.

**Why Out-of-Scope Matters**:
- Prevents scope creep
- Sets expectations for users
- Guides decisions ("should we add X?" → "is X in scope?")

---

### Success Criteria

**Definition**: Observable conditions that indicate the project is working/done.

**Good Example**:
```
Phase 1 Success Criteria:
- Passes 100% of test262 tests for supported syntax
- Executes reference benchmarks within 2x of V8 interpreter mode
- Successfully deployed to testnet with 3 sample contracts
- Documentation covers all public APIs

Overall Success:
- Adopted by at least 2 production dApps
- Community contributions (PRs from non-core team)
```

**Bad Example**:
> Works correctly and is fast enough.

**Characteristics of Good Criteria**:
- Verifiable (can be tested)
- Specific (numbers, not adjectives)
- Timebound (for a phase or milestone)

---

### Current Phase

**Definition**: Where the project is now and what completing this phase means.

**Good Example**:
```
CURRENT PHASE: SSA IR Implementation

Goals for this phase:
- Complete SSA IR generation from AST
- Implement all bytecode operations
- Pass interpreter test suite with SSA backend

Exit Criteria:
- All existing tests pass with new backend
- Performance within 20% of old interpreter
- No correctness regressions

Next Phase: Optimization passes
```

**Bad Example**:
> We're working on the compiler.

---

## Contextual Properties

### Architecture Decisions

**Format**:
```
Decision: [What was decided]
Context: [Why this decision was needed]
Options Considered:
  - Option A: [pros/cons]
  - Option B: [pros/cons]
Chosen: [Which option and why]
Consequences: [What this means for the project]
```

**Example**:
```
Decision: Use arena allocation for AST nodes

Context: AST traversal is frequent, and individual node
allocations cause cache misses and fragmentation.

Options Considered:
  - Box<Node>: Simple but slow, many small allocations
  - Arena: Fast allocation, good locality, batch deallocation
  - Index-based: Maximum control but complex API

Chosen: Arena (bumpalo crate)

Consequences:
  - All AST operations require arena reference
  - Cannot easily remove individual nodes
  - Significant performance improvement for parsing
```

---

### Constraints

**Categories**:

**Technical**:
- Language/platform requirements
- Performance requirements
- Compatibility requirements

**Resource**:
- Team size/expertise
- Timeline
- Budget

**External**:
- API limitations
- Regulatory requirements
- Dependency constraints

**Example**:
```
Constraints:
- Must compile to no_std Rust (blockchain VMs don't have std)
- Maximum contract size: 500KB (Solana limit)
- Deterministic: same input must produce same output always
- Single-threaded only (no threading in blockchain VMs)
- No floating point (non-deterministic across platforms)
```

---

### Dependencies

**Format**: List with status and risk assessment.

**Example**:
```
Dependencies:
- bumpalo (arena allocation): Stable, low risk
- logos (lexer): Stable, considering replacement for perf
- CosmWasm SDK: Active development, breaking changes possible
- [Internal] core-parser: We control this, tightly coupled
```

---

### Risks

**Format**: Risk + likelihood + impact + mitigation.

**Example**:
```
Risks:

1. Performance insufficient for production use
   - Likelihood: Medium
   - Impact: High (project viability)
   - Mitigation: Early benchmarking, optimization phase planned
   - Contingency: Can add JIT later if interpreter too slow

2. Breaking changes in blockchain SDKs
   - Likelihood: High (SDKs are immature)
   - Impact: Medium (rework integration layer)
   - Mitigation: Abstraction layer between core and integrations
```

---

### Open Questions

**Format**: Question + context + deadline (if any).

**Example**:
```
Open Questions:

1. Should we support ES modules?
   - Context: Would be nice for code organization, but adds complexity
   - Blocker for: Phase 2 planning
   - Decide by: End of Phase 1

2. How to handle BigInt interop with blockchain native types?
   - Context: Different chains have different integer sizes
   - Currently: Punting, using JS BigInt everywhere
   - Needs: Research on performance implications
```

---

## Spec Anti-Patterns

### Too Vague
❌ "Build a good system"
✅ "Build a system that processes 1000 events/second with <100ms latency"

### No Boundaries
❌ "Support all JavaScript features"
✅ "Support ES2020 except modules, async/await, and generators"

### Wishful Thinking
❌ "Will be the fastest implementation"
✅ "Target: within 2x of V8 interpreter mode for our benchmarks"

### Missing Rationale
❌ "Use Rust"
✅ "Use Rust because: no_std support, safety guarantees, good WASM story"

### Stale Information
❌ Spec written 6 months ago, never updated
✅ "Last updated: [date], Current phase: X, Next review: Y"
