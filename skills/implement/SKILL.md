---
name: implement
description: Implement a PRD in docs/prd, a wayfinder map, or a described piece of work. Sizes the job, builds test-first at pre-agreed seams, runs the suite, reviews the diff, and commits. Use when the user asks to implement, build, or work through a spec.
disable-model-invocation: true
---

# Implement

Implement the work described by the user. The source of truth is, in order: a PRD in `docs/prd/`, a wayfinder map, or the request as written.

Read `AGENTS.md`, the relevant PRDs, and any ADRs in the area before touching code. If the user passes a reference, state its title before starting; if the reference is ambiguous, ask.

## Size the job

Work from the PRD's task list when it has one; otherwise size by decisions and decompose yourself.

- **Small** (one module, a few tasks): implement in one pass, in list order.
- **Large** (several independent modules or task areas): build a **task graph** from the tasks and their blockers. The graph always has a **frontier** of tasks whose blockers are done; only start tasks on the frontier.

## Steps

1. **Confirm the seams.** Use the PRD's Testing Decisions. If they are missing or stale, agree the seams with the user first: prefer existing seams, use the highest seam possible, and test external behavior only.

2. **Build test-first.** Take the smallest complete change — reuse an existing helper, the stdlib, or an installed dependency before writing anything new. Read [TDD.md](references/TDD.md), which points to the worked examples and mocking guidance. Red before green, one vertical slice at a time, one test then one minimal implementation. Refactoring belongs to review, not the red → green loop.

3. **Keep the loop tight.** Run the typechecker regularly, the touched test files regularly, and the full suite once at the end.

4. **Parallelise large jobs.** Use a fresh **implementer subagent** per task from the task list, each in its own worktree branched from a single **integration branch**. Each implementer confirms it is based on the integration tip, builds, then merges the integration tip into its branch before reporting done. Merge completed work with a **merger subagent**, then start newly unblocked tasks. Communicate through **context pointers** (PRD path, ADR paths, commits), not duplicated prose. When all tasks are done, run the full suite on the integration branch.

5. **Design the interface when it is in question.** Read [CODEBASE-DESIGN.md](references/CODEBASE-DESIGN.md) for the module / interface / depth / seam / adapter / leverage / locality vocabulary. For deepening an existing module see [DEEPENING.md](references/DEEPENING.md); for exploring alternative interfaces see [DESIGN-IT-TWICE.md](references/DESIGN-IT-TWICE.md).

6. **Review.** Call the Skill tool with `code-review` on the final branch. Fix every issue it raises in a single fresh implementer pass, then re-review.

7. **Commit.** Commit to the current branch, or to the integration branch for a large job, following the repo's commit conventions. Report: source document, tasks completed, tests run, and the branch or commit.

Do not restructure code outside the PRD's scope; follow the Behavioral guidelines in `AGENTS.md`.