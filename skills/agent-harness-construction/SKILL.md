---
name: agent-harness-construction
description: Design and optimize AI agent action spaces, tool definitions, and observation formatting for higher completion rates. Use when defining or revising an agent's tool set, action space, or observation format.
metadata:
  origin: ECC
---

# Agent Harness Construction

Use this skill when you are improving how an agent plans, calls tools, recovers from errors, and converges on completion.

## Core Model

Agent output quality is constrained by:
1. Action space quality
2. Observation quality
3. Recovery quality
4. Context budget quality

## Revision Workflow

1. Record the target task, the harness platform, and the observed failure mode.
2. Inventory the current system prompt, tool schemas, output parsers, retry policy,
   context limits, and completion validator.
3. Change one harness dimension at a time. Prefer a smaller action space and
   deterministic schemas over broader catch-all tools.
4. Build a fixture or representative task set before changing behavior.
5. Run the narrowest reproducible check, then the relevant skill or harness tests.
6. Compare completion rate, retries, pass@1, pass@3, and cost per success against
   the baseline.
7. Preserve the smallest prompt and tool contract that satisfies the target.

When evidence is insufficient to compare a revision, mark the result unknown.
Do not report a harness as improved solely because its implementation changed.

## Action Space Design

1. Use stable, explicit tool names.
2. Keep inputs schema-first and narrow.
3. Return deterministic output shapes.
4. Avoid catch-all tools unless isolation is impossible.

## Granularity Rules

- Use micro-tools for high-risk operations (deploy, migration, permissions).
- Use medium tools for common edit/read/search loops.
- Use macro-tools only when round-trip overhead is the dominant cost.

## Observation Design

Every tool response should include:
- `status`: success|warning|error
- `summary`: one-line result
- `next_actions`: actionable follow-ups
- `artifacts`: file paths / IDs

## Error Recovery Contract

For every error path, include:
- root cause hint
- safe retry instruction
- explicit stop condition

The recovery policy should distinguish:
- retryable transient failures
- invalid input or state that requires repair
- permission or policy failures that must stop
- missing evidence that cannot prove completion

Retry budgets must be bounded and visible. A retry that repeats the same action
without new evidence is a retry-loop, not recovery.

## Context Budgeting

1. Keep system prompt minimal and invariant.
2. Move large guidance into skills loaded on demand.
3. Prefer references to files over inlining long documents.
4. Compact at phase boundaries, not arbitrary token thresholds.
5. Separate queue state, session state, action results, and final validation.

Do not spend context on tool catalogs or repository instructions that the worker
cannot access or that are unrelated to the active task.

## Architecture Pattern Guidance

- ReAct: best for exploratory tasks with uncertain path.
- Function-calling: best for structured deterministic flows.
- Hybrid (recommended): ReAct planning + typed tool execution.

## Benchmarking

Track:
- completion rate
- retries per task
- pass@1 and pass@3
- cost per successful task

## Verify The Work Product

Define a narrow completion check before the worker starts. The check must verify
the artifact or state change itself, not merely confirm that the worker exited.
Keep queue selection, session hosting, action selection, and result validation
separate so different tools and models can share the same contract.

A completed revision should record:
- baseline and revised task results
- observed failure or improvement
- failed and successful validation evidence
- remaining unsupported or untested behavior

ECC's opt-in [verified work-item flow](https://github.com/affaan-m/ECC/blob/main/docs/architecture/verified-work-item-outcomes.md)
registers a deterministic artifact check and records failed and successful
attempts. Start with the `harness-adapter-documentation/v1` validator for adapter
matrix documentation. Repair the artifact after a failed check, then verify it
again. A manual `done` status is not evidence that a validator passed.

From an ECC checkout, set `ECC_SESSION_ID` to an existing session ID in the same
state database, then use a new work-item ID:

```bash
node scripts/work-items.js upsert adapter-docs --title 'Check adapter matrix' \
  --repo-root "$PWD" --verify harness-adapter-documentation/v1 \
  --artifact docs/architecture/harness-adapter-compliance.md
node scripts/work-items.js claim adapter-docs --owner docs-worker --as agent --session-id "$ECC_SESSION_ID"
node scripts/work-items.js verify adapter-docs --json
```

Compact models can eventually choose or repair tool calls through these same
interfaces; the current flow does not train models or automate those repairs.

## Anti-Patterns

- Too many tools with overlapping semantics.
- Opaque tool output with no recovery hints.
- Error-only output without next steps.
- Context overloading with irrelevant references.
