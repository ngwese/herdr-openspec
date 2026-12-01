# Proposal

## Why

Task lines in the OpenSpec panel's change detail view are pinned to a single
fixed-height row and truncate with an ellipsis, so any task description wider
than the panel is cut off. The full text is present in `tasks.md` but cannot be
read from the panel.

## What Changes

- Task rows in the change detail view wrap their description onto as many lines
  as it needs instead of truncating to one line.
- A task row grows to fit the wrapped text; the completion marker stays aligned
  with the first line of the description.
- Short tasks keep rendering on one line with the current spacing.
- No change to task parsing, grouping, completion counting, or the `tasks.md`
  format.

## Capabilities

### New Capabilities
- `task-list`: How the panel renders the tasks parsed from a change's
  `tasks.md` inside the change detail — grouping, completion state, and the
  per-task display.

### Modified Capabilities

## Impact

- `mods/openspec/main.js` — the `taskLine` row rendering.
- No API, dependency, or data changes; `tasks.md` stays source-compatible.
