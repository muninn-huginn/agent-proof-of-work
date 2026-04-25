# agent-proof-of-work

A convention for coding agents to deliver verifiable proof when work is meaningful — not just "done."

## What it is

The Proof-of-Work Protocol is a lightweight, agent-agnostic convention. When a coding agent finishes meaningful work, it produces a self-contained HTML report inside the project at:

```
proof-of-work/YYYY-MM-DD-<slug>/index.html
```

The report contains:

1. **What was asked** — one sentence
2. **What was done** — short summary
3. **Evidence** — task-appropriate artifacts: screenshots, diagrams, test output, diffs, recordings, sample requests, comparison tables
4. **How to verify yourself** — commands or steps the reader can run

Open it from `file://`. No build step, no server, no toolchain.

## Why it exists

"Done" is cheap. When an agent says "done," verification cost shifts to the human — re-running tests, hunting for screenshots, asking what changed, re-reading diffs. Proof-of-work shifts that cost back to the agent, where it belongs.

The artifact also doubles as a record. Six weeks later, when somebody asks "why did we do it that way?", the report is still there.

## How it works (TL;DR)

1. Before meaningful work, the agent **announces a proof plan** in chat: "this is meaningful — I'll prove it with [list of artifacts]."
2. The agent does the work.
3. The agent writes `proof-of-work/<date>-<slug>/index.html` — single page, opens in a browser, evidence inside.
4. The agent ends the turn with a one-line pointer to the report.

`proof-of-work/` is gitignored — the artifacts are local, not commits. They follow the workspace, not the repository.

See [`SPEC.md`](./SPEC.md) for the full protocol.

## Install

Drop the protocol into your agent's instructions file. Two options:

### Option 1 — Copy-paste

Paste the contents of [`PROOF_OF_WORK.md`](./PROOF_OF_WORK.md) into your agent's instructions file:

| Agent | Instructions file |
|---|---|
| Claude Code | `CLAUDE.md` (project) or `~/.claude/CLAUDE.md` (global) |
| Cursor | `.cursorrules` |
| Aider | `.aider.conf.yml` (`read:` directive) |
| GitHub Copilot Chat | `AGENTS.md` |
| Other | your agent's equivalent |

### Option 2 — `@`-import (Claude Code only)

Clone this repo somewhere, then add this single line to your `CLAUDE.md`:

```
@/absolute/path/to/agent-proof-of-work/PROOF_OF_WORK.md
```

For other agents, copy-paste is the simplest path until they support imports.

## Examples

Three sample reports demonstrating that the format flexes per task type. Each opens directly via `file://`:

- [**UI change** — dark mode toggle](./examples/2026-04-25-ui-dark-mode-toggle/index.html) — annotated before/after, component diagram, manual QA log
- [**API change** — cursor pagination](./examples/2026-04-25-api-pagination/index.html) — request/response samples, sequence diagram, schema diff
- [**Research investigation** — build time](./examples/2026-04-25-build-time-investigation/index.html) — findings, comparison table, recommendation (no code change)

## Adapting for your agent

The protocol uses generic language ("the agent") so it ports across tools. When the spec mentions:

- **CLAUDE.md** — substitute your agent's instructions file
- **`@`-import** — fall back to copy-paste if your agent doesn't support imports
- **`open` command** — substitute your OS equivalent (`xdg-open` on Linux, `start` on Windows)

The protocol itself is just a convention. Adopt the parts that fit your workflow.

## Contributing

Open issues or PRs to refine the spec, add example reports, or contribute adapters for new agents.

## License

MIT. See [`LICENSE`](./LICENSE).
