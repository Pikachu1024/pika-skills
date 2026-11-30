# Recommended Layouts

Pick the section that matches the stack the user chose. Each layout follows the same rule: one public entry point per module, implementation hidden below it, dependencies pointing inward, tests at the public seam.

If the repo is a monorepo, apply the layout inside each package and keep `AGENTS.md`, `docs/`, and `GLOSSARY.md` at the workspace root.

## TypeScript / Node

```text
src/
├── app/                    # composition root: wiring and entry points
├── features/
│   ├── <feature>/
│   │   ├── index.ts        # public entry point
│   │   ├── lib/            # private implementation
│   │   └── tests/          # tests through the entry point
│   └── ...
├── shared/
│   ├── index.ts            # public entry point
│   ├── lib/                # private implementation
│   └── tests/
└── main.ts
tests/                      # cross-feature integration tests
docs/
```

- Imports from outside a feature reach only its root entry files. Deep imports into `lib/` are forbidden.
- Dependency direction: `app` → `features` → `shared`. `shared` never imports a feature.
- Several small entry files are allowed (`index.ts`, `client.ts`, `server.ts`); avoid one giant barrel.
- Test through the same entry points callers use.

## Java / Kotlin

```text
src/main/java/<group>/<app>/
├── <feature>/
│   ├── api/                # public interfaces, DTOs, events
│   ├── internal/           # implementation, package-private
│   └── <Feature>Facade.java
├── shared/
└── Application.java
src/test/java/<group>/<app>/
```

- Public surface is `api/` plus the facade. Everything in `internal/` stays package-private.
- Dependency direction: application → feature facades → shared. A feature never reaches into another feature's `internal/`.
- Tests target the facade and the public API, not `internal/` classes.
- For Gradle multi-project repos, make each feature its own module and declare dependencies in `settings.gradle`.

## Python

```text
src/<package>/
├── <feature>/
│   ├── __init__.py         # public exports
│   ├── _internal/          # private implementation
│   └── ...
├── shared/
│   ├── __init__.py
│   └── _internal/
└── __main__.py
tests/
├── <feature>/
└── integration/
```

- `__init__.py` is the public surface; `_internal/` is private by convention.
- Dependency direction: entry points → features → shared. `shared` never imports a feature.
- Tests import through the public package, never through `_internal`.
- Keep `pyproject.toml` at the root and configure the `src/` layout for packaging.

## Go

```text
cmd/<binary>/main.go        # composition root
internal/
├── <feature>/
│   ├── <feature>.go        # public API
│   └── internal/           # private helpers
└── shared/
pkg/                        # only for code that is genuinely reusable outside this repo
tests/                      # end-to-end or cross-package tests
```

- `internal/` is enforced by the toolchain and prevents outside imports.
- Each feature package exposes a small API; helpers live below it.
- Dependency direction: `cmd` → `internal/<feature>` → `internal/shared`.
- Keep `pkg/` empty unless external consumers actually exist.

## Generic / other stacks

```text
src/                        # or lib/
├── <module>/               # public entry + private implementation
└── shared/
tests/
docs/
```

- One public entry per module; hide everything else.
- Dependencies point inward; a shared module never depends on a feature module.
- Tests live at the public boundary.

## Documentation layout

Every stack uses the same documentation tree:

```text
AGENTS.md                   # agent navigation and behavioral guardrails
README.md
docs/
├── ARCHITECTURE.md         # module boundaries, dependency direction, test seams
├── prd/                    # product requirements, NNNN-<slug>.md
├── adr/                    # architecture decisions, NNNN-<slug>.md
└── wayfinder/              # one folder per large-effort map
GLOSSARY.md                 # domain language, created lazily
CODING_STANDARDS.md         # judgement calls only, created lazily
```