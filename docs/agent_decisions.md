# Agent decisions

Append-only. Each entry is a call an agent made in pencil: a default it took
under the one-way-door test, with its undo. Written by `agent-decision`; the
heading is the UTC stamp, so `agent_decisions.md#<stamp>` links one entry.

### 20261104t112207z
- Conflict with main, which already passes the agent App secrets: kept main's lines plus this PR's two-line comment Undo: drop the comment in a follow-up commit ([#30](https://github.com/mark-brannan/wire-wright/pull/30))

### 20261117t213757z
- Issue 7 names no leaning renderer option; the stub takes (b), rendering in the demo page, as the smallest and most reversible of the three Undo: delete web/diagram.js and its hooks in web/app.js and web/index.html ([#7](https://github.com/mark-brannan/wire-wright/issues/7)) (no PR, branch claude/circuit-table-demo)

### 20261117t213802z
- Diagram draws the positive side only (battery, bus, fuse, run, load), dashed for planned and amber for unmeasured runs, reusing the page's existing colour variables Undo: revert the diagram section in web/index.html ([#7](https://github.com/mark-brannan/wire-wright/issues/7)) (no PR, branch claude/circuit-table-demo)

### 20261117t213810z
- The editable table and live sizing already shipped in #24, so this PR adds only the diagram stub and leaves the dist-web housekeeping question open Undo: none needed; nothing changed ([#7](https://github.com/mark-brannan/wire-wright/issues/7)) (no PR, branch claude/circuit-table-demo)

### 20261211t190653z
- bundle help worded 'current-carrying conductors bundled for more than 24 in'; NEC 210.20(A) cited via IAEI Magazine's quote Undo: revert ([#35](https://github.com/mark-brannan/wire-wright/pull/35))

### 20261226t163823z
- wire-wright's install line names the alpha tag; npm's latest is left for the first plain version Undo: npm dist-tag add wire-wright@<version> latest ([#39](https://github.com/mark-brannan/wire-wright/pull/39))

### 20261227t214312z
- Keep 'current-carrying conductors' and add that too high a bundle count only oversizes the wire Undo: revert ([#41](https://github.com/mark-brannan/wire-wright/pull/41))

### 20261231t080553z
- AGENTS.md: an agent merges main into a PR branch, overriding CONTRIBUTING.md's rebase line Undo: revert the AGENTS.md commit ([#43](https://github.com/mark-brannan/wire-wright/pull/43))
