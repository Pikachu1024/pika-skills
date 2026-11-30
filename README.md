# pika-skills

English | [简体中文](README.zh-CN.md)

<a href="https://skills.sh/Pikachu1024/pika-skills"><img alt="skills.sh" src="https://skills.sh/b/Pikachu1024/pika-skills?style=for-the-badge" height="28"></a>
<img alt="10 skills" src="https://img.shields.io/badge/skills-10-0a0a0a?style=for-the-badge" height="28">
<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0a0a0a?style=for-the-badge" height="28"></a>

Ten focused agent skills for everyday software development, adapted from [Matt Pocock's skills](https://github.com/mattpocock/skills). No issue tracker, no router skill, no forced pipeline: each skill stands alone, and the ones that write project docs share one layout.

```text
skills/
├── setup/                         # bootstrap or retrofit a repo
├── spec/                          # idea → PRD + ADRs
├── wayfinder/                     # huge effort → map of decision tickets
├── implement/                     # PRD or map → code, test-first
├── code-review/                   # two-axis review of a diff
├── diagnosing-bugs/               # hard bug / perf regression loop
├── improve-codebase-architecture/ # deepening report, then grill a candidate
├── pr/                            # PR body with evidence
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

Invoke a skill by name (`/spec`, `/implement`, ...) or let the model pick one from its description. `setup`, `spec`, `wayfinder`, `implement`, `improve-codebase-architecture`, `pr`, and `handoff` are user-invoked; `code-review`, `diagnosing-bugs`, and `research` are model-invoked.

## How the skills fit

Nothing forces the order. A typical path looks like:

1. **`setup`** once per repo: detects the stack, asks the few things it cannot detect, writes `AGENTS.md` with behavioral guardrails at the top, and creates `docs/prd/`, `docs/adr/`, `docs/wayfinder/`, and `docs/ARCHITECTURE.md`. On existing repos it only adds or merges documentation.
2. **`spec`** when an idea is ready: grills the open decisions, then writes a PRD to `docs/prd/NNNN-<slug>.md` and an ADR to `docs/adr/NNNN-<slug>.md` for each hard-to-reverse choice.
3. **`wayfinder`** when the effort is too large for one session: charts a map under `docs/wayfinder/<map>/` and resolves one decision ticket at a time.
4. **`implement`** to build: reads the PRD or map, confirms the test seams, works test-first, reviews with `code-review`, and commits.
5. **`pr`** to open the pull request with a summary visual, evidence, and merge danger.

Use `diagnosing-bugs` when something breaks, `improve-codebase-architecture` when the codebase itself is the problem, `research` when you need facts or need to prepare questions for an expert, and `handoff` before ending a long session.

## Conventions these skills share

- `AGENTS.md` — agent navigation plus behavioral guardrails.
- `docs/prd/NNNN-<slug>.md` — product requirements.
- `docs/adr/NNNN-<slug>.md` — architecture decisions.
- `docs/wayfinder/<map>/MAP.md` — map plus numbered decision tickets.
- `GLOSSARY.md` — canonical domain language, created lazily.
- `docs/ARCHITECTURE.md` — module boundaries, dependency direction, test seams.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for upstream attribution.
