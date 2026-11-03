---
name: engineering-lifecycle
description: "Four-phase workflow for substantial engineering work: Explore, Design, Execute, Verify. Spends reasoning on ambiguity and trade-offs, freezes the approved plan as an execution contract, runs the work in dependency-ordered batches, and proves correctness with automated checks instead of code inspection. Produces an exploration brief and an implementation plan, hands the plan to a fresh execution session, handles deviations in three categories, and ends with an evidence-based report. Use for any feature, migration, refactor, integration or multi-file change that is not a trivial edit. Also use when the user says 'plan this', 'explore then design', 'implementation plan', 'freeze the plan', 'execute the plan', 'stop re-planning', 'verify the work', 'engineering playbook', 'too much thinking', or when a session keeps re-deciding settled choices. Skip for typos and one-file fixes."
---

# Engineering Lifecycle

Spend reasoning where it creates value: unclear problems, trade-offs and risks. After a decision is
approved, execute it. Do not decide it again. Prove correctness with commands, not with opinion.

The goal is verified, completed tasks per unit of time. It is not to think less.

## Definitions

| Term | Definition |
|---|---|
| Phase | One of Explore, Design, Execute, Verify. Each has one objective and one output. |
| Brief | The output of Explore: facts about the problem, with no solution in it. |
| Plan | The output of Design: decisions, ordered tasks, acceptance criteria and verification commands. |
| Freeze | The moment the user approves the plan. After it, the plan is the execution contract. |
| Batch | A group of tasks that go together, with known dependencies and one completion check. |
| Evidence | The output of a command that you ran. Reading code is not evidence. |

## Where things live

This skill uses the three-directory convention of the project root.

| Directory | Committed? | Role in this skill |
|---|---|---|
| `.scratchpad/engineering-lifecycle/<task>/` | No (gitignored) | **Working memory.** `brief.md`, `plan.md` and `deviations.md`. The plan lives here so a fresh session can load it. |
| `.mynotes/` | No (gitignored) | Not used. |
| `docs/` | Yes | Only for decisions that outlive the task (an architecture choice, a new constraint). Ask before you write one. |

Before you write to `.scratchpad/`, run `git check-ignore -q .scratchpad/`. If it is not ignored, add
`.scratchpad/` and `.mynotes/` to `.gitignore` and tell the user.

Source code is the work product. It goes where the codebase already puts that kind of code.

## Choose the path first

Size the task before you start. Do not run a ceremony for a small task.

| Task | Path |
|---|---|
| Typo, one-file fix, clear small change | Skip phases 1 and 2. Make the change. Run the focused check. |
| Clear requirement, known code, few files | Short plan in chat (tasks and checks). Then Execute and Verify. |
| Ambiguous, multi-module, risky, or hard to undo | All four phases. Write the brief and the plan to files. |

Say which path you chose in one line. If the task grows, move up a path and say so.

A phase does not repeat without a concrete reason. A newer idea is not a reason. A fact that breaks the
plan is (see [Deviations](#deviations)).

## Phase 1: Explore

**Objective:** understand the problem. Do not choose a solution.

1. Read the project rules (`AGENTS.md`, `CLAUDE.md`) and the code the task touches.
2. Find the relevant files, modules, APIs and dependencies. Search with `rg`. Read only what the task needs.
3. Find the constraints and invariants: types, contracts, data formats, conventions, deadlines.
4. List the unknowns that change the solution. Ask the user only about those, and only when the answer
   is expensive to get wrong.

Do not read the whole repo, study unrelated modules, research tools the project already chose, or write
implementation code in this phase.

**Output:** a brief (template in [references/templates.md](references/templates.md)). It holds facts. If
a sentence is a guess or a solution, move it to Design or to Unknowns.

## Phase 2: Design

**Objective:** the simplest sound solution that meets the requirements. Put most of the reasoning here.

1. **Alternatives, only where they matter.** Compare options when the approaches differ in a real way,
   the decision lasts long, a performance, reliability or security trade-off exists, or the obvious
   option conflicts with the project. For routine details, use the project convention. Do not invent
   alternatives for them.
2. **Evaluate with fixed criteria:** correctness, complexity, maintainability, performance, reliability,
   compatibility, extensibility. Find which criteria are real constraints for this task. Do not
   maximize all of them.
3. **Converge.** Remove options that break a hard constraint. Compare the rest. Take the smallest one
   that meets the requirements. Record the trade-off in one or two lines. Commit.
4. **Write the plan.** It must be actionable: decisions, scope (in and out), tasks in order, each with
   files, dependencies, changes and acceptance criteria, then verification commands, risks and
   completion criteria. Template in [references/templates.md](references/templates.md).
5. **List the open decisions** before you finish the plan. A plan with a hidden question is not ready.
6. **Get approval.** Show the plan. Wait for a clear yes. Then freeze it.

When two options are close, pick the one that is cheaper to undo and move on. Do not return to a
settled decision without new evidence.

For substantial work, tell the user to run Execute in a fresh session that loads `plan.md`. A long
Explore conversation costs context that Execute does not need. See
[references/templates.md](references/templates.md) for the handoff prompt.

## Phase 3: Execute

**Objective:** turn the frozen plan into working code with little new reasoning.

- Read the plan and the project rules. Read only the files of the current task.
- Group tasks into batches. Run them in dependency order. Run independent operations together (parallel
  tool calls, parallel agents only for truly independent work).
- Follow the decisions. Reuse the abstractions the codebase has. Make the change directly.
- No speculative refactoring. No new plans. No scope growth. No long explanations between steps.
- When a batch is done, run its focused check, then start the next batch. Do not stop to describe
  the work. Continue until the approved scope is implemented and verified.

Reasoning effort follows the work, not the size. Most large changes are many easy edits.

| Work | Effort |
|---|---|
| Simple or routine edit | Low to medium |
| Complex integration | Medium to high |
| Unexpected blocker | High, for that problem only |

Example batches for a feature: foundation (schema, models, interfaces), then logic (services,
validation, errors), then integration (handlers, routing), then verification (integration and
regression tests, final build).

### Deviations

Sort every surprise into one of three classes.

| Class | Action |
|---|---|
| Minor implementation detail | Decide and continue. |
| Unexpected but manageable constraint | Adapt. Write one line in `deviations.md`. Continue. |
| Fundamental contradiction of the design | Stop. Show the evidence. Ask for a design change. |

Class 3 needs proof: a failing command, an incompatible interface, a fact in the code. "Another approach
could be nicer" is not class 3. It is class 1 and it is ignored.

## Phase 4: Verify

**Objective:** show correctness with executable checks.

Run the levels in order. A lower level that fails blocks the next one.

1. **Static:** format, lint, type check, compile.
2. **Unit:** behavior, input validation, errors, boundaries, invariants.
3. **Integration:** component contracts, database, API, auth, external boundaries.
4. **Acceptance and regression:** each requirement in the plan, existing behavior, and performance or
   security needs where the plan has them.

Rules:

- Use the project's own commands. Find them in the rules file, `package.json`, `Makefile`, CI config.
- During Execute, run focused tests. Run the broad suite at integration boundaries and at the end.
- Run independent checks together only when they are safe to run together (no shared database, port or
  output directory). If unsure, run them one after another.
- Do not repeat a passing check without a reason.
- Do not infer success from reading code. A check that you did not run is "not run", never "passed".

### Failure loop

When a check fails: classify the failure, find the root cause, apply one fix, rerun the affected
checks. Do not restart the analysis or reopen the design for an ordinary failure. Trace the cause as
far back as the first wrong value, not to the line where the error shows. Three failed fixes on the
same failure is a signal: stop, state what you know, and check whether it is a class 3 deviation.

## Report

End with this, short and in this order:

```markdown
## Result
<done / partly done / blocked> in one line.

## Checks
- Ran and passed: <command> ...
- Ran and failed: <command> and the cause ...
- Not run: <check> and why ...

## Deviations
<from deviations.md, or "none">

## Unverified and risks
<requirements with no check, known limits>
```

## Definition of done

- [ ] Each approved requirement is implemented.
- [ ] Acceptance criteria are met, with evidence.
- [ ] The relevant automated tests pass.
- [ ] Integration points are verified.
- [ ] No known regression remains.
- [ ] Deviations are recorded.
- [ ] Unverified requirements and known limits are stated.

## Context hygiene

- Keep always-loaded instructions short. Put specialized workflows in skills, path rules in
  `.claude/rules/`, and deterministic automation in hooks.
- Start a fresh session for unrelated work. Keep the approved plan as a file, not as chat history.
- Do not change settings or environment flags to "think faster". If speed matters, measure
  first: time to first edit, total time, tool calls, first-pass test success and rework. Compare
  equal tasks. A faster run that causes rework is not an improvement.
