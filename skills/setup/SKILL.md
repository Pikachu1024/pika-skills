---
name: setup
description: "Initialize or retrofit a repository for agent-assisted development. Detect whether the repo is empty or existing, ask which stack and layout to use, then write AGENTS.md (with behavioral guardrails at the top), baseline project files, docs/prd, docs/adr, docs/wayfinder, and docs/ARCHITECTURE.md. Use when starting a project, onboarding an existing repo to AI agents, or standardizing project documentation. Never moves or deletes existing code without explicit confirmation."
---

# Setup

Create a consistent, agent-friendly baseline for any repository. This skill works for empty directories and for existing codebases. On existing repos it only adds or merges documentation; it never moves, renames, or deletes code without explicit confirmation.

## Process

### 1. Detect before asking

Inspect the repo first and report what you found. Do not ask questions the filesystem can answer.

- Git: `git status`, `git remote -v`, current branch.
- Emptiness: count tracked and untracked files; classify as **empty**, **scaffold-only**, **existing**, or **monorepo**.
- Stack manifests: `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `build.gradle` / `build.gradle.kts`, `Cargo.toml`.
- Package manager: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `uv.lock`, `poetry.lock`, `go.sum`.
- Existing docs: `AGENTS.md`, `CLAUDE.md`, `README.md`, `.editorconfig`, `.gitignore`, `GLOSSARY.md`, `docs/prd/`, `docs/adr/`, `docs/wayfinder/`, `docs/ARCHITECTURE.md`, `CODING_STANDARDS.md`.
- Monorepo signals: `pnpm-workspace.yaml`, `workspaces` in `package.json`, `go.work`, multi-project Gradle settings, `packages/*` with their own manifests.

Present a one-paragraph summary: stack, project shape, existing docs, and what is missing.

### 2. Ask one round of questions

Ask at most four questions in one round, each with a recommended answer. Accept a one-word answer.

1. **Stack**: TypeScript/Node, Java/Kotlin, Python, Go, or other. Recommend the detected stack; if the repo is empty, ask.
2. **Project shape**: application, library, or monorepo.
3. **Architecture style**: feature-based deep modules (recommended), layered, or hexagonal.
4. **Docs to create**: confirm the default set below. For existing repos, confirm **docs-only** mode (recommended) or ask for a migration proposal.

Default docs set: `AGENTS.md`, `README.md`, `.editorconfig`, `.gitignore`, `docs/prd/`, `docs/adr/`, `docs/wayfinder/`, `docs/ARCHITECTURE.md`. Create `GLOSSARY.md` and `CODING_STANDARDS.md` lazily, only when there is content for them.

### 3. Write `AGENTS.md`

Start from `assets/AGENTS.md.tmpl`. Replace `{{REPO_NAME}}` with the repository name and fill the command and layout sections from what you detected.

- Keep the **Behavioral guidelines** section at the top, verbatim and in the same order. Do not shorten, reorder, or move it below other sections.
- If `AGENTS.md` already exists, merge: preserve every user-written section, update only the generated sections in place, and never append a duplicate heading.
- Keep the file under roughly 150 lines. Use navigation pointers to other documents instead of copying their content.
- Follow `references/WRITING-FOR-AGENTS.md` for pointer wording and pruning.

### 4. Write baseline files

- `README.md`: create when missing; otherwise add only missing sections. Include install, run, test, and a short layout summary.
- `.editorconfig`: create when missing. Use the stack's common defaults.
- `.gitignore`: create when missing; when present, append only missing stack entries and never remove existing rules.
- `docs/prd/README.md`: purpose, naming (`NNNN-<slug>.md`), and a pointer to the `spec` skill.
- `docs/adr/README.md`: purpose, naming (`NNNN-<slug>.md`), and the conditions for writing one (hard to reverse, surprising without context, a real trade-off).
- `docs/wayfinder/README.md`: purpose, one folder per map, and a pointer to the `wayfinder` skill.
- `GLOSSARY.md`: create only when the first domain term is resolved.
- `CODING_STANDARDS.md`: create only for judgement calls that no linter can enforce. Mechanical rules belong in the linter, not this file.
- Do not create `LICENSE`, CI workflows, or package manifests. Those are user-owned choices.

### 5. Write `docs/ARCHITECTURE.md`

Start from `assets/ARCHITECTURE.md.tmpl` and pick the layout for the chosen stack from `references/LAYOUTS.md`.

Describe the current or target module boundaries, the dependency direction, the test seams, and where new code belongs. For existing repos, first describe the structure that exists, then add a **Recommended migration** section; do not execute the migration.

### 6. Safety rules for existing repos

- Never move, rename, or delete existing files.
- Never overwrite a non-generated file. Merge or append instead.
- If the existing layout conflicts with the recommendation, record the gap in `docs/ARCHITECTURE.md` and ask before changing anything.
- If a file cannot be merged safely, stop and show the user the proposed diff.

### 7. Verify

- [ ] `AGENTS.md` exists and contains the Behavioral guidelines block verbatim at the top.
- [ ] Every path named in `AGENTS.md` exists.
- [ ] Every command in `AGENTS.md` is real and runnable.
- [ ] `docs/prd/`, `docs/adr/`, and `docs/wayfinder/` exist with their README files.
- [ ] `docs/ARCHITECTURE.md` matches the chosen stack layout.
- [ ] No existing file was overwritten or moved.

### 8. Report

List the files created and updated. End with the next step: run `spec` to turn the first idea into a PRD and ADRs, or `wayfinder` if the effort is too large for one session.

## References

- `references/LAYOUTS.md`: best-practice directory layouts for TypeScript/Node, Java/Kotlin, Python, Go, and generic repos.
- `references/WRITING-FOR-AGENTS.md`: how to write documents agents consume.
- `references/SKILL-MECHANICS.md`: frontmatter and invocation guidance for skills.
- `assets/AGENTS.md.tmpl`: the default `AGENTS.md` template.
- `assets/ARCHITECTURE.md.tmpl`: the default `docs/ARCHITECTURE.md` template.