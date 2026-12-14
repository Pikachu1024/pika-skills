---
name: setup
description: "Set up or retrofit a repo for agent-assisted development by writing AGENTS.md. Use when starting a project, onboarding an existing repo to AI agents, or standardizing agent instructions. Writes only AGENTS.md; never moves or deletes existing code."
---

# Setup

Write one file, `AGENTS.md`, that orients an agent in this repository: the stack, the commands, the layout, and the behavioral guardrails. It works for empty directories and existing codebases; on existing repos it only adds or merges that one file. The other documents in the workflow (PRDs, ADRs) are created lazily by `spec` when it writes the first one.

## Process

### 1. Detect before asking

Inspect the repo first and report what you found. Do not ask questions the filesystem can answer.

- Git: `git status`, `git remote -v`, current branch.
- Emptiness: count tracked and untracked files; classify as **empty**, **scaffold-only**, **existing**, or **monorepo**.
- Stack manifests: `package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `build.gradle` / `build.gradle.kts`, `Cargo.toml`.
- Package manager: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `uv.lock`, `poetry.lock`, `go.sum`.
- Existing docs: `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/prd/`, `docs/adr/`.
- Monorepo signals: `pnpm-workspace.yaml`, `workspaces` in `package.json`, `go.work`, multi-project Gradle settings, `packages/*` with their own manifests.

Present a one-paragraph summary: stack, project shape, existing docs, and what is missing.

### 2. Ask one round of questions

Ask at most three questions in one round, each with a recommended answer. Accept a one-word answer.

1. **Stack**: TypeScript/Node, Java/Kotlin, Python, Go, or other. Recommend the detected stack; if the repo is empty, ask.
2. **Project shape**: application, library, or monorepo.
3. **Architecture style**: feature-based deep modules (recommended), layered, or hexagonal.

### 3. Write `AGENTS.md`

Start from `assets/AGENTS.md.tmpl`. Replace `{{REPO_NAME}}` with the repository name, then fill the command and layout sections from what you detected and the answers above.

- Keep the **Behavioral guidelines** section at the top, verbatim and in the same order. Do not shorten, reorder, or move it below other sections.
- If `AGENTS.md` already exists, merge: preserve every user-written section, update only the generated sections in place, and never append a duplicate heading.
- Keep the file under roughly 150 lines. Use navigation pointers to other documents instead of copying their content.
- Follow §Context pointers and §Pruning in `references/WRITING-FOR-AGENTS.md` for pointer wording and pruning.

### 4. Safety rules

- Never move, rename, or delete existing files.
- Never overwrite a non-generated file. Merge or append instead.
- If `AGENTS.md` cannot be merged safely, stop and show the user the proposed diff.
- Create no other file: no `README.md` changes, no `.editorconfig`, no `.gitignore`, no docs tree. `spec` creates `docs/prd/` and `docs/adr/` lazily when it writes the first PRD or ADR.

### 5. Verify

- [ ] `AGENTS.md` exists and contains the Behavioral guidelines block verbatim at the top.
- [ ] Every path named in `AGENTS.md` exists.
- [ ] Every command in `AGENTS.md` is real and runnable.
- [ ] No existing file was overwritten or moved.
- [ ] No file other than `AGENTS.md` was created.

### 6. Report

Report the path written and a one-line summary of stack and layout. End with the next step: run `spec` to turn the first idea into a PRD and ADRs, or `wayfinder` if the effort is too large for one session.

## References

- `references/WRITING-FOR-AGENTS.md`: how to write documents agents consume.
- `references/SKILL-MECHANICS.md`: frontmatter and invocation guidance for skills.
- `assets/AGENTS.md.tmpl`: the `AGENTS.md` template.
