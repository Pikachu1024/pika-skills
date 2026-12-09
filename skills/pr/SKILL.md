---
name: pr
description: "Write a PR body from a Summary / Evidence / Merge-Danger template, choosing the smallest visual that makes the change clear. Use when opening a PR or drafting a PR description."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Use this template for writing the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

### Summary

Pick the smallest view that makes the key point clear. Match the visual to the point:

- **Logic / algorithm** → pseudocode.
- **Runtime control flow** → call tree.
- **UI structure** → component tree, including the state and module boundaries that matter.
- **File responsibility / broad refactor** → shallow file tree.
- **Component or data flow** → Mermaid.
- **What changes, when the surrounding shape already exists** → `diff`, in the shape of the topic (component, file layout, call tree, or state/control flow).
- **Whole block when most of it is new**, or when omitted context would hide ownership or order → show the block.

```text
submitForm
  createSession
    persistPrompt
+    expandSkillMention
  launchAgent
```

File-layout change:

```diff
 src/
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question. Use one or several; you're unlikely to need all of them, so don't overwhelm the user.

### Evidence

Concrete evidence that the change works, as a before/after. Screenshots are S-tier when the change is visual and the environment supports it. Execution-based evidence (test results, console output) is A-tier: show the exact test that now fails and passes.

### Merge Danger

State whether it's a one-way or two-way door. Two-way doors can be walked back; one-way doors can't, so a cheap-to-roll-back PR is lower risk. Destructive or hard-to-reverse changes are one-way doors.

The blast radius is the potential impact or scope of the change: layout shift, breakages for consumers, mobile responsiveness, etc.
