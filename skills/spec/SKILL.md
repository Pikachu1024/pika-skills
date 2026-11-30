---
name: spec
description: Turn a conversation, idea, or request into a PRD under docs/prd plus ADRs under docs/adr. Use when planning a feature, writing requirements or a PRD/ADR, or before implementation starts. Grills the user on unresolved decisions instead of guessing.
disable-model-invocation: true
---

# Spec

Turn what is known into two kinds of documents:

- A **PRD** at `docs/prd/NNNN-<slug>.md`: the problem, the solution, user stories, implementation and testing decisions, and what is out of scope.
- **ADRs** at `docs/adr/NNNN-<slug>.md`: only decisions that are hard to reverse, surprising without context, and the result of a real trade-off.

The PRD is the spec. ADRs are the durable record of the choices inside it. Read `GLOSSARY.md` and any ADRs in the area first, and use their vocabulary throughout.

## Process

### 1. Explore before asking

Explore the repo so you can answer factual questions yourself: the current state of the code around the feature, `GLOSSARY.md`, `docs/adr/`, `docs/ARCHITECTURE.md`, and prior PRDs in `docs/prd/`. Do not ask the user anything the repo can answer.

### 2. Grill the frontier

Stress-test the plan until every branch of the design tree is settled. Use the round format in [GRILLING.md](references/GRILLING.md): number each question, attach your recommended answer, ask the whole frontier in one round, then wait. A question that depends on an open question belongs to a later round. Facts are your job; decisions are the user's.

### 3. Agree the seams

Sketch the seams at which the feature will be tested. Prefer existing seams over new ones, and use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better; the ideal number is one. Confirm them with the user before writing them into the PRD.

### 4. Record ADRs

Offer an ADR only when all three are true: the decision is hard to reverse, it will surprise a future reader without context, and it came from a real trade-off. If any is missing, skip it; a PRD with zero ADRs is normal. Write each one using [ADR-FORMAT.md](references/ADR-FORMAT.md), numbered sequentially by scanning `docs/adr/`.

### 5. Write the PRD

Write to `docs/prd/NNNN-<slug>.md`, using the next free number after scanning `docs/prd/` (zero-pad to four digits). Cross-link ADRs from the Implementation Decisions section by number and path, e.g. `ADR-0003` at `docs/adr/0003-<slug>.md`, and add a `Related ADRs` line under the title when there are several. Do not invent implementation details that were not decided; leave them out rather than guessing.

### 6. Update the glossary

When the session resolves or sharpens a domain term, update `GLOSSARY.md` inline, creating it lazily if it does not exist. Follow [GLOSSARY-FORMAT.md](references/GLOSSARY-FORMAT.md). Only project-specific terms belong there; see [DOMAIN-MODELING.md](references/DOMAIN-MODELING.md) for the full discipline.

### 7. Report

Report the PRD path, the ADR paths (or state there are none), the confirmed seams, and any decisions deliberately deferred. Do not start implementing.

## PRD template

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>