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

**Cumulative trigger — drift guard:**
Each step in isolation may look small, but the sum is what counts. Fire on cumulative scope: if since the last POW (or session start) you have made **3+ commits, touched 5+ files, fixed more than one bug, or shipped any feature**, treat the session as POW-worthy in aggregate — even if no single step crossed the threshold on its own.

**Force on/off (overrides heuristic):**
- "proof this" / "POW this" / "with proof" → fire
- "no proof" / "skip proof" → skip

### Announce upfront — and re-check mid-stream

Before starting meaningful work, state the proof plan in chat:

> "This is meaningful — I'll prove it with: [list of artifacts]. OK to proceed, or want to adjust?"

Wait for OK (or proceed if I say "go" or similar). The proof plan is part of the work plan, not an afterthought.

**Re-check at every natural pause.** After a milestone commit, before answering "what's next?", or whenever you notice the work has grown — pause and ask yourself: *"have I drifted past the threshold?"* If small steps have compounded into meaningful scope, **announce a consolidated proof plan now** and produce a single POW covering the session's work to date. Retrospective consolidation is the right move, not extra work — it is the protocol working as intended for sessions that grew incrementally.

### Session-end check

Before wrapping a session — when I say "thanks," "looks good," or you're about to end the turn on multi-step work — look back at the full session and total it up:

- Commits made?
- Files touched?
- New features, integrations, or non-trivial bug fixes?

If the session as a whole crosses the heuristic above, you owe one consolidated POW even if no individual step did. Do not end the session without it.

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
