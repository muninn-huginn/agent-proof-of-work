# The Proof-of-Work Protocol

Version 1.0 · agent-agnostic specification

## 1. Purpose

Coding agents are generative; the cost of producing output is low. Verification by humans is expensive. Without a convention, agents default to declarative outcomes ("done", "fixed", "implemented") that force humans to verify from scratch.

The Proof-of-Work Protocol is a convention that requires the agent to ship a verifiable artifact alongside meaningful work. The artifact serves three purposes:

- **Verification** — a human can confirm the work without redoing it
- **Record** — the artifact persists as evidence of what was done and why
- **Discipline** — the act of producing the artifact forces the agent to confirm its own work before declaring it done

## 2. When the protocol fires

The protocol fires for **meaningful work** and is skipped for trivial work.

### Fire on
- A new feature or component
- A UI change visible to a user
- A multi-step plan (three or more commits, or a written specification)
- A bug fix that required real debugging — not a typo
- Anything that touches data flow, schema, or external integrations
- A multi-file refactor
- An exploratory research task or investigation, even with no code change — the research itself is the deliverable

### Skip on
- Typo corrections
- Renames
- Single-line fixes
- Configuration tweaks
- Documentation- or comment-only changes
- Trivial dependency bumps

### Cumulative scope (drift guard)

The most common failure mode is **drift** — each individual step looks small, no single one crosses the threshold, and the agent reacts turn-by-turn without ever recognizing the cumulative shape of the session. The protocol must fire on aggregate as well as per-task.

**Cumulative trigger:** if since the last POW (or session start) the agent has made **three or more commits, touched five or more files, fixed more than one bug, or shipped any feature**, the session as a whole is POW-worthy. The agent owes one consolidated POW covering the work to date — even if no individual step crossed a threshold on its own.

### Override phrases
The user may force the protocol on or off:

- **Force on:** "proof this", "POW this", "with proof"
- **Force off:** "no proof", "skip proof"

Overrides take precedence over the heuristic.

## 3. Announce upfront — and re-check mid-stream

Before starting meaningful work, the agent states the proof plan in chat:

> "This is meaningful — I'll prove it with: [list of artifacts]. OK to proceed, or want to adjust?"

The proof plan is part of the work plan, not an afterthought. The agent waits for confirmation (or proceeds if the user signals "go" or similar). This prevents surprise artifacts and gives the user a chance to redirect.

### Mid-stream re-check

A single up-front decision is insufficient — agents reason turn-by-turn and routinely cross the threshold without noticing. The agent re-checks at every natural pause:

- After a milestone commit
- Before answering *"what's next?"*
- Whenever the work has visibly grown beyond the original ask

If small steps have compounded into meaningful scope, the agent **announces a consolidated proof plan immediately** and produces a single POW covering the session's work to date. Retrospective consolidation is a first-class path through the protocol, not a fallback for failure. Treating it as "extra work" is the rationalization that produces drift — and the spec explicitly rejects that framing.

### Session-end check

Before ending a session — when the user signals closure ("thanks," "looks good") or the agent is about to wrap a multi-step thread — the agent totals up the session: commits made, files touched, features shipped, non-trivial bug fixes. If the aggregate crosses the heuristic in §2, the agent owes one consolidated POW before ending the turn. The session-end check is non-optional.

## 4. Artifact location

The artifact lives at:

```
proof-of-work/YYYY-MM-DD-<slug>/index.html
```

- **Project-relative** — under the project root the work was done in
- **Date-prefixed** — ISO date of the work
- **Slug** — short kebab-case name describing the task
- **Self-contained folder** — assets (screenshots, recordings, embedded data) live alongside `index.html`

`proof-of-work/` is **gitignored**. The first time the folder is created in a project, the agent adds `proof-of-work/` to `.gitignore` automatically. Reports follow the workspace, not the repository.

## 5. Format flexes per task

The format is not prescribed beyond the structural requirements in §6. The agent designs the report to fit the task. Examples:

| Task type | Typical artifacts |
|---|---|
| UI change | Annotated screenshot gallery, before/after, short screen recording |
| Backend / API | Request/response samples, test report, architecture diagram, sample curl commands |
| Refactor | Before/after diff highlights, file count + LOC delta, test report, dependency diagram |
| Data / schema change | Schema diff, sample query results, migration log |
| Bug fix | Repro steps, root cause writeup, before/after behavior, test that now passes |
| Research / investigation | Findings doc, comparison tables, recommendation with reasoning, source links, diagrams |

The agent should pick the artifacts that genuinely demonstrate the work — not a fixed checklist.

## 6. Required structure

Every report covers at minimum these four sections, in order:

1. **What was asked** — one sentence
2. **What was done** — short summary
3. **Evidence** — task-appropriate artifacts
4. **How to verify yourself** — commands or steps the reader can run

Beyond these four, the agent adds whatever else helps. Keep it skimmable. The point is "proof I can trust at a glance," not exhaustive documentation.

## 7. Technical requirements

- **Single `index.html` entry point** — the reader opens one file
- **Self-contained folder** — assets are embedded or live as relative paths in the same directory
- **No build step** — must open straight from `file://`
- **Diagrams via Mermaid or SVG** — Mermaid as inline `<script>`, or hand-written SVG; no external diagramming services
- **Screenshots and recordings as files** — `.png`, `.mp4`, `.gif` in the same folder, referenced via relative paths
- **No external CDN dependencies for critical content** — Mermaid from CDN is acceptable since it degrades gracefully; report content must remain readable if offline

## 8. Delivery

When the report is ready, the agent:

1. Opens it in the user's default browser (`open ./proof-of-work/.../index.html` on macOS, `xdg-open` on Linux, `start` on Windows)
2. Ends the turn with a one-line pointer in chat:

   ```
   Proof: ./proof-of-work/YYYY-MM-DD-<slug>/index.html
   ```

That's the entire delivery contract. No long summary in chat — the report is the summary.

## 9. Anti-patterns

The protocol fails when:

- The report fakes evidence — screenshots from a different feature, test output that wasn't run, claims that weren't checked
- The report is bloated — hundreds of words of prose explaining what the diff already shows
- The format is rigidly applied — a UI feature with a curl-command section, a backend feature with screenshots of the IDE
- The artifact is committed — pollutes the repo, blurs the line between source and evidence
- The protocol fires on trivial work — readers learn to ignore the reports
- **The agent drifts past the threshold turn-by-turn** — each step looked small in isolation, the proof plan was never announced, and the session ends without a POW despite cumulatively meaningful work. The drift guard in §2 and the mid-stream re-check in §3 exist specifically to prevent this. Producing a retrospective consolidated POW is the correct recovery — not a workaround.

## 10. Versioning

This specification is version 1.0. Changes are tracked in this repository's commit history. Adopters can pin to a specific version by referencing the commit hash.
