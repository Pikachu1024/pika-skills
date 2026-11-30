---
name: implement
description: Implement a PRD in docs/prd, a wayfinder map, or a described piece of work. Sizes the job, builds test-first at pre-agreed seams, runs the suite, reviews the diff, and commits. Use when the user asks to implement, build, or work through a spec.
disable-model-invocation: true
---

# Implement

Implement the work described by the user. The source of truth is, in order: a PRD in `docs/prd/`, a wayfinder map in `docs/wayfinder/<map>/`, or the request as written.

Read `AGENTS.md`, `docs/ARCHITECTURE.md`, `GLOSSARY.md` (if present), and any ADRs in the area before touching code. If the user passes a reference, state its title before starting; if the reference is ambiguous, ask.

## Size the job

- **Small** (one module, a few user stories): implement in one pass.
- **Large** (several independent modules or user stories): decompose into a **task graph** with blocking edges. The graph always has a **frontier** of work whose blockers are done; only start tasks on the frontier.

## Steps

1. **Confirm the seams.** Use the PRD's Testing Decisions. If they are missing or stale, agree the seams with the user first: prefer existing seams, use the highest seam possible, and test external behavior only.

2. **Build test-first.** Read [TDD.md](references/TDD.md), [tests.md](references/tests.md), and [mocking.md](references/mocking.md). Red before green, one vertical slice at a time, one test then one minimal implementation. Refactoring belongs to review, not the red → green loop.

3. **Keep the loop tight.** Run the typechecker regularly, the touched test files regularly, and the full suite once at the end.

4. **Parallelise large jobs.** Use a fresh **implementer subagent** per task, each in its own worktree branched from a single **integration branch**. Each implementer confirms it is based on the integration tip, builds, then merges the integration tip into its branch before reporting done. Merge completed work with a **merger subagent**, then start newly unblocked tasks. Communicate through **context pointers** (PRD path, ADR paths, commits), not duplicated prose. When all tasks are done, run the full suite on the integration branch.

5. **Design the interface when it is in question.** Read [CODEBASE-DESIGN.md](references/CODEBASE-DESIGN.md) for the module / interface / depth / seam / adapter / leverage / locality vocabulary. For deepening an existing module see [DEEPENING.md](references/DEEPENING.md); for exploring alternative interfaces see [DESIGN-IT-TWICE.md](references/DESIGN-IT-TWICE.md).

6. **Review.** Call the Skill tool with `code-review` on the final branch. Fix every issue it raises in a single fresh implementer pass, then re-review.

7. **Commit.** Commit to the current branch, or to the integration branch for a large job, following the repo's commit conventions. Report: source document, tasks or stories completed, tests run, and the branch or commit.

If the user wants a pull request, hand off to the `pr` skill after review. Do not restructure code outside the PRD's scope; follow the Behavioral guidelines in `AGENTS.md`.