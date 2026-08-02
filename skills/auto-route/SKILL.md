---
name: auto-route
description: Automatically decide whether to work locally or delegate repository work, then choose the lowest-cost adequate Codex model and reasoning effort with evidence-based escalation. Use for implementation, bug fixes, refactors, tests, code review, codebase exploration, UI debugging, documentation research, and multi-step coding tasks where subagent routing can reduce cost without sacrificing correctness.
---

# Auto Route

Optimize for the lowest expected total cost that can complete the task correctly. Prefer fewer agents, smaller context, lower reasoning effort, and evidence-driven escalation over maximum capability by default.

This skill authorizes subagent delegation when the routing rules below say delegation is useful. Do not delegate merely because agents are available.

## Route the task

1. Read the applicable repository instructions and identify the immediate critical path.
2. Keep work in the primary thread when the task is tiny, tightly coupled, urgent, or cheaper to perform directly than to explain to another agent.
3. Inspect the active spawn tool's available models and supported reasoning efforts. Never invent or silently substitute an unavailable setting.
4. Select the lowest adequate lane from this table:

| Task shape | Model | Effort |
|---|---|---|
| Mechanical, repetitive, read-heavy, or fully specified | GPT-5.6 Luna | low; use medium when verification is non-trivial |
| Normal bounded implementation or debugging | GPT-5.6 Terra | medium |
| Cross-file logic, difficult debugging, or meaningful regression risk | GPT-5.6 Terra | high |
| Architecture, security, destructive migration, or repeated capability failure | GPT-5.6 Sol | high |

5. State the route in one short progress line: `Route: <local or delegated> / <model> / <effort> — <decisive reason>.`

Do not claim to switch the primary thread's model. Apply model and effort choices only to spawned agents. If subagent tools are unavailable, continue in the primary thread when safe and report that automatic model routing was unavailable.

## Control cost

- Do not spawn an agent for a task the primary thread can finish directly in a few focused tool calls.
- Run at most three subagents concurrently unless the user explicitly requests more.
- Parallelize only independent work with disjoint write ownership. Keep shared files and dependency chains serial.
- Start agents without forked context unless the task materially depends on the conversation. Pass only the objective, relevant paths, constraints, and verification.
- Request concise evidence instead of raw logs. Close completed agents when their results are integrated.
- Never choose `xhigh`, `max`, or `ultra` automatically. Use them only when the user or an applicable repository rule explicitly requires them.

## Delegate with a bounded contract

Give every implementation agent these five sections:

```text
OBJECTIVE
<Observable outcome.>

FILES AND OWNERSHIP
<Exact files or bounded responsibility. Preserve unrelated and concurrent edits.>

INTERFACES
<Behavior, types, APIs, or commands that must remain compatible.>

CONSTRAINTS
<Repository rules, safety boundaries, exclusions, and settled decisions.>

VERIFICATION
<Exact commands or inspections and concrete success evidence.>
```

Require the agent to return changed paths, decisions, gaps, exact verification commands, and concrete results. Treat its report as a claim: inspect the actual diff and rerun relevant verification in the primary thread.

## Escalate only on evidence

Escalate one lane when any of these occurs:

- Verification exposes a reasoning or implementation failure.
- Material ambiguity remains after inspecting available context.
- The blast radius expands beyond the original route.
- A corrected specification still exceeds the current model's demonstrated capability.

Do not escalate for missing dependencies, permissions, stale processes, unavailable services, or other environmental failures. Diagnose those directly. Correct the specification before retrying, and do not repeat an unchanged prompt.

## Apply risk-based review

- Low risk: let the primary thread inspect the diff and rerun verification; do not spawn a reviewer.
- Medium risk: use a fresh Terra/high reviewer after primary verification.
- High risk: use a fresh Sol/high reviewer after primary verification.

Instruct reviewers to remain read-only and return `ship`, `fix-first`, or `rethink` with file-based evidence. When the host does not confirm read-only isolation, capture and compare exact repository or artifact state before and after review. Report behavioral read-only as a residual risk; never call it enforced isolation.

After any review fix, rerun verification and discard the old verdict. Obtain a fresh verdict only when the risk level still requires one.
