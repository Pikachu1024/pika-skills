---
name: wayfinder
description: Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets under docs/wayfinder/, resolving them one at a time. Use when the effort is too big for one session and the path isn't clear yet.
disable-model-invocation: true
---

A loose idea arrives, too big for one agent session and wrapped in fog: the way to the **destination** isn't visible yet. Wayfinding finds that way. This skill charts it as a **shared map** under `docs/wayfinder/<map>/`, then works its **decision tickets** (questions whose resolution is a decision, not a build slice) one at a time until the route is clear.

Naming the destination is the first act of charting; it shapes every ticket. It might be a spec to iterate on, a decision to lock before planning, or an in-place change like a data migration. The map is domain-agnostic: engineering, course content, whatever fits.

## Plan, don't do

Wayfinder is **planning** by default: each ticket resolves a decision, and the map is done when the way is clear with nothing left to decide. The pull to just do the work usually means you've reached the edge of the map — time to hand off. An effort can override this in its **Notes**, carrying execution into the map, but absent that, produce decisions, not deliverables.

## Refer by name

Every map and ticket has a **name**: the map's folder name and each ticket's `title` frontmatter. In everything the human reads (narration, Decisions so far), refer to it by name, never by a bare number or slug; a wall of `01, 02, 04` is illegible. A name wraps its link — the link rides _inside_ the name, never stands in for it.

## The Map

The map is `MAP.md` inside `docs/wayfinder/<map>/`, the canonical artifact. Its tickets are the files beside it:

```
docs/wayfinder/<map>/
├── MAP.md
├── 01-<ticket-slug>.md
├── 02-<ticket-slug>.md
└── research/            ← linked research notes, created only when needed
```

The map is an **index**, not a store. It lists the decisions made and points at the tickets that hold their detail; a decision lives in exactly one place, its ticket, so the map never restates it, only gists it and links.

### The map body

The whole map at low resolution, loaded once per session. Open tickets are **not** listed: they are open ticket files, found by reading the folder.

```markdown
## Destination

<what reaching the end of this map looks like: the spec, decision, or change this effort is finding its way to. One or two lines; every session orients to it before choosing a ticket.>

## Notes

<domain; skills every session should consult; standing preferences for this effort>

## Decisions so far

<!-- the index: one line per closed ticket, enough to judge relevance, then zoom the link for the detail the ticket holds -->

- [<closed ticket title>](02-<ticket-slug>.md): <one-line gist of the answer>

## Not yet specified

<!-- see "Fog of war": in-scope fog you can't ticket yet; graduates as the frontier advances -->

## Out of scope

<!-- see "Out of scope": work ruled beyond the destination; closed, never graduates -->
```

### Tickets

Each ticket is a file `NN-<slug>.md`, numbered in creation order. Its frontmatter carries its identity and state; its body is the question, sized to one 100K token agent session:

```markdown
---
title: <the ticket's name>
type: research | prototype | grilling | task
status: open
blocked-by: []
---

## Question

<the decision or investigation this ticket resolves>
```

`blocked-by` lists the relative filenames of tickets that must close first. A ticket is **unblocked** when every ticket in `blocked-by` has `status: closed`; the **frontier** is the open, unblocked, unclaimed tickets, the edge of the known. A session **claims** a ticket by setting `status: in-progress` **before any work**, so concurrent sessions skip it; `open` means unclaimed.

The answer isn't part of the question. It's recorded on resolution as a `## Resolution` section plus `status: closed` (see [Work through the map](#work-through-the-map)). Assets created while resolving a ticket are linked from the ticket, not pasted in.

## Ticket Types

Every ticket is either **HITL** (human in the loop, worked _with_ a human who speaks for themselves) or **AFK**, driven by the agent alone. A HITL ticket only resolves through that live exchange; the agent never stands in for the human's side of it (a grilling agent that answers its own questions has broken this).

- **Research** (AFK): Reading documentation, third-party APIs, or local resources like knowledge bases to surface a fact a decision waits on. Resolved by a subagent that calls the Skill tool with "research", writing its notes into `research/` beside the map and linking them from the ticket. Use when knowledge outside the current working directory is required.
- **Prototype** (HITL): Raise the fidelity of the discussion by making a cheap, rough, concrete artifact to react to (an outline, a rough take, a stub, or UI/logic code). Link the prototype from the ticket as an asset. Use when "how should it look" or "how should it behave" is the key question.
- **Grilling** (HITL): Conversation. The default case. Read `GLOSSARY.md` and the relevant ADRs before each round; update `GLOSSARY.md` inline as terms settle, and offer an ADR when a decision is hard to reverse, surprising without context, and the result of a real trade-off. Use the round format below.
- **Task** (HITL or AFK): Manual work that must happen before a _decision_ can be made: nothing to decide, prototype, or research, but the discussion is blocked until it's done. Signing up for a service so its API can be judged, provisioning access, moving data so its shape can be seen. This is the one type that _does_ rather than decides, and it earns its place by unblocking a decision, not by delivering the destination. The agent drives it alone where it can (AFK); otherwise it hands the human a precise checklist (HITL). Resolved when the work is done; the resolution records what was done and any resulting facts (credentials location, new URLs, row counts) later tickets depend on.

### Grilling rounds

Work the decision tree in rounds. The **frontier** is every decision whose prerequisites are settled: the questions you can ask _now_. Ask the whole frontier in one round, each question numbered with your recommended answer, then wait:

```
❓ **Q1** - **<question title>**: <question body, including choices if any>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommendation. Finding _facts_ is your job, never the user's; the _decisions_ are the user's. The round is done when the frontier is empty.

## Fog of war

The map is _deliberately_ incomplete: don't chart what you can't see yet. Beyond the live tickets is the **fog of war** — decisions and investigations you can tell are coming but can't pin down because they depend on open questions. Resolving a ticket clears the fog ahead of it, graduating whatever's now specifiable into fresh tickets, until the way to the destination is clear and no tickets remain.

That dim view lives in the map's **Not yet specified** section: the suspected question, the area to revisit later. Everything there is in scope, just not sharp enough to ticket. It doubles as a signpost for collaborators.

**Fog or ticket?** The test is whether you can state the question precisely now, _not_ whether you can answer it now.

- **Ticket** when the question is already sharp, even if blocked and you can't act on it yet.
- **Not yet specified** when you can't phrase it that sharply. Don't pre-slice the fog into ticket-sized pieces: one patch may graduate into several tickets, or none.

**Not yet specified** excludes what's already decided (Decisions so far), what's already a live ticket, and what's out of scope (the next section).

## Out of scope

Fog only gathers _toward_ the destination. The destination fixes the scope, so work beyond it is **out of scope**: not fog, and not in **Not yet specified**. It gets its own **Out of scope** section: work you've consciously ruled out of _this_ effort. Scope, not sharpness, lands it here. Out-of-scope work never graduates (the frontier stops at the destination), so it returns only if the destination is redrawn, then as a fresh effort.

Ruling something out of scope is a scoping act, not a step on the route. When a ticket turns out to sit past the destination (mis-scoped in while charting, or exposed by a resolution), **close it** (`status: closed`) and leave one line in **Out of scope**: the gist, why it's out of scope, and a link. It stays out of **Decisions so far**, which records the route actually walked; a scope boundary isn't a step on it.

## Invocation

Two modes. Either way, **never resolve more than one ticket per session**, with the exception of research tickets.

### Chart the map

User invokes with a loose idea.

1. **Name the destination.** Grill to pin down what this map is finding its way to: the spec, decision, or change. The destination fixes the scope, so it's settled first. Record new domain terms in `GLOSSARY.md` as they settle.
2. **Map the frontier.** Grill again, **breadth-first** this time: fan out across the whole space rather than deep on any one thread, surfacing the open decisions and the first steps takeable now. **If this surfaces no fog** (the way to the destination is already clear, the whole journey small enough for one session), you don't need a map. Stop and ask the user how they'd like to proceed.
3. **Create the map** at `docs/wayfinder/<map>/MAP.md`: Destination and Notes filled in, Decisions-so-far empty, the fog sketched into **Not yet specified**.
4. **Create the tickets you can specify now** as numbered files beside the map, then wire `blocked-by` in a **second pass** (tickets need filenames before they can reference each other). Write cross-references in that pass too, with real links, never a placeholder. Wiring sorts them into the frontier and the blocked; everything you can't yet specify stays in the fog: the **Not yet specified** section.
5. **Fire the research subagents.** For each `research` ticket you just created, spin up a subagent with a fresh context window that calls the Skill tool with "research" to resolve it in parallel, writing its notes to `research/` beside the map with a link from the ticket.
6. Stop: charting is one session's work; it hand-resolves nothing.

### Work through the map

User invokes with a map path.

1. Load the **map**: the low-res view, not every ticket body.
2. Choose the ticket. If the user named one, use it. Otherwise take the first frontier ticket in name order. **Claim it**: set `status: in-progress` before any work.
3. Resolve it as its `type` names (see [Ticket Types](#ticket-types)). Read the type, not just the body: the body never states it. **Zoom as needed**: read any related or closed ticket on demand; consult whichever skills the `## Notes` block names. If in doubt, grill.
4. Record the resolution: append `## Resolution`, set `status: closed`, and **append a context pointer** to the map's Decisions-so-far.
5. Add newly-surfaced tickets (create-then-wire); graduate any fog the answer has made specifiable, clearing each graduated patch from **Not yet specified** so it lives only as its new ticket. If the answer reveals that a ticket (this one or another) sits beyond the destination, **rule it out of scope** rather than resolving it on the route. If the decision invalidates other parts of the map, update or delete those tickets.

The user may run unblocked tickets in parallel, so expect other sessions to be editing the same folder concurrently.