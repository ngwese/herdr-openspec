# Proposal

## Why

In the Specs section each spec is listed with a `>` disclosure triangle, but
clicking the row navigates to a separate detail view instead of expanding in
place. For the common case — a spec directory holding a single `spec.md` — this
forces a second click to reach the file. Specs with several files have no inline
way to see what they contain.

## What Changes

- Clicking a spec row whose directory contains a single file and no
  subdirectories renders that file in the preview immediately, with no
  intermediate expansion step.
- Clicking a spec row whose directory holds more than one file (or a
  subdirectory) expands the row in place to list its files; clicking one of
  those files renders it.
- The disclosure triangle reflects the expanded/collapsed state of a spec row.
- No change to the Changes section or the change-detail Specs tree.

## Capabilities

### New Capabilities
- `spec-list`: how the Specs section lists spec directories and reveals the
  files they contain.

### Modified Capabilities

## Impact

- `mods/openspec/main.js` — the Specs section (`specRow`) and the spec file
  listing done during refresh.
- No API, dependency, or data changes; the `openspec/specs/` layout is
  unchanged.
