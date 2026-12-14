# pika-skills

English | [简体中文](README.zh-CN.md)

[![skills.sh](https://skills.sh/b/Pikachu1024/pika-skills)](https://skills.sh/Pikachu1024/pika-skills)

Nine focused agent skills for everyday software development, adapted from [Matt Pocock's skills](https://github.com/mattpocock/skills). No issue tracker, no router skill, no forced pipeline: each skill stands alone. Only two skills write repository files: `setup` produces `AGENTS.md`, and `spec` produces PRDs and ADRs. Everything else works in the conversation, with scratch artifacts in the OS temp directory.

```text
skills/
├── setup/                         # bootstrap or retrofit a repo
├── spec/                          # idea → PRD + ADRs
├── wayfinder/                     # huge effort → map of decision tickets
├── implement/                     # PRD or map → code, test-first
├── code-review/                   # two-axis review of a diff
├── diagnosing-bugs/               # hard bug / perf regression loop
├── improve-codebase-architecture/ # deepening report, then grill a candidate
├── research/                      # primary-source research or questionnaire
└── handoff/                       # compact a session into a handoff doc
```

## Install

Install from the directory:

```bash
npx skills add Pikachu1024/pika-skills
```

Or copy the skills you want into your agent's skills directory:

- **Project-level:** `.qoder/skills/<skill-name>/`
- **User-level:** `~/.qoder/skills/<skill-name>/`

The layout is the standard `SKILL.md` layout, so any agent that reads `skills/<name>/SKILL.md` can use this repo.

Invoke a skill by name (`/spec`, `/implement`, ...) or let the model pick one from its description. `setup`, `spec`, `wayfinder`, `implement`, `improve-codebase-architecture`, and `handoff` are user-invoked; `code-review`, `diagnosing-bugs`, and `research` are model-invoked.

## How the skills fit

Nothing forces the order. A typical path looks like:

1. **`setup`** once per repo: detects the stack, asks the few things it cannot detect, and writes `AGENTS.md` with behavioral guardrails at the top. That is the only file it writes.
2. **`spec`** when an idea is ready: grills the open decisions, then writes a PRD to `docs/prd/NNNN-<slug>.md` and an ADR to `docs/adr/NNNN-<slug>.md` for each hard-to-reverse choice.
3. **`wayfinder`** when the effort is too large for one session: charts a map in the OS temp directory and resolves one decision ticket at a time.
4. **`implement`** to build: reads the PRD or map, confirms the test seams, works test-first, reviews with `code-review`, and commits.

Use `diagnosing-bugs` when something breaks, `improve-codebase-architecture` when the codebase itself is the problem, `research` when you need facts or need to prepare questions for an expert, and `handoff` before ending a long session.

## Conventions these skills share

- `AGENTS.md` — agent navigation plus behavioral guardrails (written by `setup`).
- `docs/prd/NNNN-<slug>.md` — product requirements (written by `spec`).
- `docs/adr/NNNN-<slug>.md` — architecture decisions (written by `spec`).

No other repository files. Wayfinder maps, handoff documents, and architecture reports live in the OS temp directory; research findings stay in the conversation.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for upstream attribution.
