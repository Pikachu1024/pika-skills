---
name: spec
description: Turn a conversation, idea, or request into a PRD under docs/prd plus ADRs under docs/adr. Use when planning a feature, writing requirements or a PRD/ADR, or before implementation starts. Grills the user on unresolved decisions instead of guessing.
disable-model-invocation: true
---

# Spec

Turn what is known into two kinds of documents:

- A **PRD** at `docs/prd/NNNN-<slug>.md`: the problem, the solution, implementation and testing decisions, the ordered task list, and what is out of scope.
- **ADRs** at `docs/adr/NNNN-<slug>.md`: only decisions that are hard to reverse, surprising without context, and the result of a real trade-off.

The PRD is the spec. ADRs are the durable record of the choices inside it. Use the vocabulary from existing PRDs and ADRs throughout.

## Process

### 1. Explore before asking

Explore the repo so you can answer factual questions yourself: the current state of the code around the feature, `docs/adr/`, and prior PRDs in `docs/prd/`. Do not ask the user anything the repo can answer.

### 2. Grill the frontier

Stress-test the plan until every branch of the design tree is settled. Number each question, attach your recommended answer, ask the whole frontier in one round, then wait. A question that depends on an open question belongs to a later round. Facts are your job: look them up rather than asking, dispatching a sub-agent for anything the repo can't answer. The decisions are the user's. Done when the frontier is empty; write the PRD only after the user confirms a shared understanding. Push back on scope the need doesn't justify before it reaches the PRD. Challenge fuzzy or conflicting terms as you grill: settle one canonical term per concept and use it in the PRD and ADRs.

### 3. Agree the seams

Sketch the seams at which the feature will be tested. Prefer existing seams over new ones, and use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better; the ideal number is one. Confirm them with the user before writing them into the PRD.

### 4. Record ADRs

Offer an ADR only when all three hold — hard to reverse, surprising without context, a real trade-off. If any is missing, skip it; a PRD with zero ADRs is normal. Write each one using [ADR-FORMAT.md](references/ADR-FORMAT.md), creating `docs/adr/` lazily and numbering sequentially by scanning it.

### 5. Write the PRD

Write to `docs/prd/NNNN-<slug>.md`, creating `docs/prd/` lazily and using the next free number after scanning it (zero-pad to four digits). Cross-link ADRs from the Implementation Decisions section by number and path, e.g. `ADR-0003` at `docs/adr/0003-<slug>.md`, and add a `Related ADRs` line under the title when there are several. Distil the decisions into the task list: one vertical slice per task, in dependency order, each landing with tests, every task traceable to a decision. Do not invent implementation details that were not decided; leave them out rather than guessing.

### 6. Report

Report the PRD path, the ADR paths (or state there are none), the confirmed seams, and any decisions deliberately deferred. Do not start implementing.

## PRD template

Write only the sections below. The line under each heading is an authoring rule, not text to copy into the document.

<spec-template>

## Problem Statement

The problem the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## Implementation Decisions

The decisions made: modules built or modified, interfaces changed, schema and API changes, specific interactions, technical clarifications. No file paths or code snippets — except a prototype snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inlined and noted as coming from a prototype, trimmed to the decision-rich parts rather than a working demo.

## Testing Decisions

What makes a good test (external behavior only, not implementation details), which modules are tested, and prior art for similar tests in the codebase.

## Tasks

Implementable slices in dependency order. One line per task, each one vertical slice that lands with tests and traces back to a decision above. Add `(after T1)` only when a task has blockers.

- **T1** <one-line imperative change>
- **T2** <one-line imperative change> (after T1)
- **T3** <one-line imperative change> (after T1, T2)

## Out of Scope

What this spec deliberately does not cover.

</spec-template>
