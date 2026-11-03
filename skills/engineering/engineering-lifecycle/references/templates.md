# Templates and prompts

Contents: [Exploration brief](#exploration-brief) · [Implementation plan](#implementation-plan) ·
[Deviations file](#deviations-file) · [Session prompts](#session-prompts)

Keep each file in `.scratchpad/engineering-lifecycle/<task>/`.

## Exploration brief

File: `brief.md`. Facts only.

```markdown
# Exploration Brief: <task>

## Problem
What must be solved, in two or three lines.

## Current state
The relevant existing implementation.

## Constraints
Technical, architectural and operational limits.

## Relevant components
Files, modules, APIs, dependencies. Path and one line each.

## Unknowns
Questions that change the solution. Mark each as asked or open.

## Findings
Important facts and limits that you found.
```

## Implementation plan

File: `plan.md`. After approval it is frozen.

```markdown
# Implementation Plan: <task>

Status: draft | approved <date>

## Objective
The expected outcome.

## Decisions
Each approved decision, with the trade-off in one line.

## Scope
In: ...
Out: ...

## Tasks

### T1: <description>
- Files:
- Depends on:
- Changes:
- Acceptance criteria:

### T2: <description>
- Files:
- Depends on: T1
- Changes:
- Acceptance criteria:

## Batches
1. <T1, T2> then check: <command>
2. <T3> then check: <command>

## Verification
- Static: <commands>
- Unit: <commands>
- Integration: <commands>
- Build: <commands>

## Risks
Risk and mitigation, one line each.

## Open decisions
None, or the list. A plan with open decisions is not ready for approval.

## Completion criteria
The conditions that make the work done.
```

## Deviations file

File: `deviations.md`. One line per class 2 deviation. A class 3 deviation stops the work, so it is
raised with the user and is not logged here first.

```markdown
- T3: <what the plan said> -> <what was done> because <fact>.
```

## Session prompts

Use these to start a session for one phase.

**Explore session**

```text
Explore this problem and write the exploration brief to
.scratchpad/engineering-lifecycle/<task>/brief.md.
Inspect only the relevant code. Find the constraints, the relevant components, the unknowns
and the failure modes. Do not start implementation and do not propose a solution.
```

**Design session**

```text
Use the brief to design the simplest sound solution. Compare alternatives only where a real
trade-off exists. Write plan.md with decisions, ordered tasks, files, dependencies,
acceptance criteria and verification commands. List the open decisions. Do not implement.
```

**Execute session (fresh context)**

```text
Execute the approved plan in .scratchpad/engineering-lifecycle/<task>/plan.md.
This is an execution session. The decisions are settled. Do not explore, ideate or re-plan.
Implement in dependency order and batch independent operations. Run focused checks during the
work and the broad checks at the end. Reopen a decision only with concrete evidence that it
cannot work. Continue until the scope is implemented and verified. Report with: result,
checks (passed, failed, not run), deviations, unverified items.
```

**Verify session**

```text
Verify the work against the acceptance criteria in plan.md. Prefer automated checks. Run
independent checks together when it is safe. Classify each failure, find the root cause and
fix it. No unrelated refactoring and no repeated passing checks. Report: checks run, passed,
failed, unverified criteria, remaining risks.
```
