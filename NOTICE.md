# Notice

This repository adapts skills from [mattpocock/skills](https://github.com/mattpocock/skills), MIT licensed, Copyright (c) 2026 Matt Pocock. Upstream revision: `255351f0a1d3a3a1b6fcf87200c1110f5e8c5777`.

Most skill bodies and reference documents are reproduced from upstream with interface changes only: tracker commands replaced by local files under `docs/prd/` and `docs/adr/`; skill-to-skill calls replaced by relative reference links; and related upstream skills merged into one entry point.

Adapted material by skill:

- `setup` — original; uses upstream `writing-for-agents` and its skill-mechanics reference. The Behavioral guidelines in its `AGENTS.md` template adapt [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT).
- `spec` — merges upstream `to-spec` and `grilling`, with `ADR-FORMAT.md`; the term-settling rule is adapted from upstream `domain-modeling`.
- `wayfinder` — upstream `wayfinder`, retargeted from an issue tracker to a map folder in the OS temp directory.
- `implement` — merges upstream `implement` and `implement-spec`; bundles upstream `tdd` (including `tests.md` and `mocking.md`) and `codebase-design` (including `DEEPENING.md` and `DESIGN-IT-TWICE.md`) as references.
- `code-review` — upstream `code-review`, with the tracker dependency removed and PRD paths added.
- `diagnosing-bugs` — upstream `diagnosing-bugs` (including `hitl-loop.template.sh`), with one paragraph added to Phase 5 on fixing the root cause in the shared function.
- `improve-codebase-architecture` — upstream `improve-codebase-architecture`, with `codebase-design` and `grilling` bundled as references.
- `research` — upstream `research`, plus upstream `to-questionnaire` as a second mode.
- `handoff` — upstream `handoff`, verbatim.