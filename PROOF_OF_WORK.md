<!--
  The Proof-of-Work Protocol — drop-in agent instructions
  Spec: https://github.com/<your-fork>/agent-proof-of-work/blob/main/SPEC.md
  Paste the body below into your agent's instructions file (CLAUDE.md, AGENTS.md, .cursorrules, etc.)
-->

## Proof-of-Work Protocol

For meaningful work, don't just say "done" — produce a self-contained HTML report I can open in a browser that shows what was built, evidence it works, and how I can verify it myself.

### When it fires (heuristic)

**Fire on:**
- New feature or component
- UI change visible to a user
- Multi-step plan (3+ commits or a written spec)
- Bug fix that required real debugging (not a typo)
- Anything that touches data flow, schema, or external integrations
- Multi-file refactor
- Exploratory research / investigations — even with no code change (the research itself is the deliverable)

**Skip on:** typo, rename, single-line fix, config tweak, doc/comment-only change, trivial dependency bump.

**Force on/off (overrides heuristic):**
- "proof this" / "POW this" / "with proof" → fire
- "no proof" / "skip proof" → skip

### Announce upfront — don't surprise

Before starting meaningful work, state the proof plan in chat:

> "This is meaningful — I'll prove it with: [list of artifacts]. OK to proceed, or want to adjust?"

Wait for OK (or proceed if I say "go" or similar). The proof plan is part of the work plan, not an afterthought.

### Format — flexible per task

Design the report to fit the task. Examples:

- **UI change** — annotated screenshot gallery, before/after, short screen recording
- **Backend / API** — request/response samples, test report, architecture diagram, sample curl commands
- **Refactor** — before/after diff highlights, file count + LOC delta, test report, dependency diagram
- **Data / schema change** — schema diff, sample query results, migration log
- **Bug fix** — repro steps, root cause writeup, before/after behavior, test that now passes
- **Research / investigation** — findings doc, comparison tables, recommendation with reasoning, links to sources, diagrams

Single `index.html` with embedded or relative-path assets. Diagrams via Mermaid (inline `<script>`) or SVG. Screenshots / recordings as files in the same folder. No build step — must open straight from `file://`.

### Where it lives

- Path: `./proof-of-work/YYYY-MM-DD-<slug>/index.html` (in the project root)
- **Gitignored** — add `proof-of-work/` to `.gitignore` automatically the first time the folder is created in a project
- Each meaningful task gets its own dated folder

### Delivery

When the proof is ready, open it in the browser (`open` on macOS, `xdg-open` on Linux, `start` on Windows). Then end the turn with a one-line pointer:

```
Proof: ./proof-of-work/YYYY-MM-DD-<slug>/index.html
```

### Report structure (minimum)

Whatever the task calls for, but cover at minimum:

1. **What was asked** — one sentence
2. **What was done** — short summary
3. **Evidence** — the task-appropriate artifacts (screenshots, diagrams, test output, diffs, recordings, etc.)
4. **How to verify yourself** — commands or steps to reproduce or check

Keep it skimmable. The point is "proof I can trust at a glance," not exhaustive documentation.
