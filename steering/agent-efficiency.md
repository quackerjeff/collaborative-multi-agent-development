---
inclusion: always
---

# Agent Efficiency

## Context Budget

Every subagent has a context budget. When an agent's accumulated context approaches the budget, retire it and start a fresh agent with a handover.

**Default budget: 250k tokens.** This is a guideline, not a hard cutoff. The orchestrator should monitor agent context growth and retire agents proactively rather than waiting for degraded output.

### Why This Matters

An agent that grows to 400k+ tokens pays cache-read costs on every turn for context it no longer needs. Retiring at 250k and starting fresh with a short handover is cheaper than carrying the full history forward. In observed migrations, coder cost rose 68% specifically because reused agents accumulated context without retirement.

### Retirement Procedure

When retiring an agent:

1. Ask the agent for a structured handover — 15 lines maximum covering:
   - What was completed (task references)
   - Current state of in-progress work (file paths, what remains)
   - Decisions made that aren't recorded in `decisions.md`
   - Known issues or blockers
2. Start a fresh agent with:
   - The active spec path and assigned task(s)
   - The handover summary
   - Any relevant entries from `decisions.md` or `docs/tech.md`
3. The fresh agent continues from where the retired agent left off

### When to Retire

Retire an agent when any of these apply:
- The agent has completed 3+ tasks and is being assigned another
- The orchestrator observes the agent's responses slowing or degrading
- The agent's context is approaching 250k tokens (check via harness tooling when available)

Do NOT retire an agent mid-task. Let it finish the current task, produce the handover, then start fresh for the next task.

## Worktree Isolation

When running parallel coder agents, each agent MUST work in an isolated worktree unless the tasks are guaranteed to touch completely disjoint files.

### Why This Matters

Agents sharing one working tree produce false test failures when one agent runs the test suite while another is mid-edit. In observed projects, this caused investigation overhead on every parallel coding group — CSRF test failures during login work, payroll runs failing during mid-edit, and similar false alarms.

### Isolation Rules

- **Parallel coders in the same group:** use `isolation: "worktree"` for each agent. The orchestrator merges results after all agents in the group complete.
- **Single coder in a group:** worktree isolation is optional (no contention risk).
- **Review and QA agents:** these are read-only and do not need isolation.
- **Sequential agents (one at a time):** worktree isolation is optional.

### Merge After Isolation

When parallel worktree agents complete:

1. Verify each agent's worktree has no conflicts with the others
2. Merge each worktree back to the main working tree
3. Run the full test suite on the merged result before proceeding to review

If merge conflicts arise, resolve them before the review gate — do not send conflicting code to review.

## Model Selection

Choose the model tier based on the task, not the module. A page skeleton inside a security module does not need the most expensive model.

### Use the strongest available model for:
- Authentication, session, and authorization code
- Money arithmetic, financial calculations, and ledger logic
- Locking, transactions, and concurrency control
- Cryptographic operations and secrets handling
- First review and security review cycles

### Use a cost-efficient model for:
- Parsers, formatters, and serialization
- Read-only data services and simple queries
- UI pages, forms, and display components
- Documentation tasks
- Later review cycles (cycle 2+) that are fixing known, specific issues
- Test writing when the interface is already defined

### Orchestrator Efficiency

The orchestrator's context is the most expensive single line item because it persists across the entire spec lifecycle. Reduce orchestrator context growth by:

- Requesting short agent reports (8–10 lines) rather than full narratives
- Reading detailed reports from spec folder files only when needed for a decision
- Having agents write their own decision log entries and task completions directly, rather than relaying through the orchestrator
- Committing agent output files via script rather than reading and relaying them
