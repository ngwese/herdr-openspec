# Design

## Context

`taskLine` in `mods/openspec/main.js` renders each task as a flex row with a
fixed `h(24)` and a `.truncate()` description. `truncate` forces nowrap plus an
ellipsis, so long text never wraps and is hidden. The detail view container
(`.id("os-files")`) already scrolls vertically, so taller rows scroll
naturally.

## Goals / Non-Goals

**Goals:**
- Show the full task description by wrapping it within the panel width.
- Keep the completion marker aligned with the first line of the description.
- Keep short tasks on one line at the current spacing.

**Non-Goals:**
- Changing task parsing, grouping, or completion counting.
- Per-task expand/collapse.
- Changing other rows (group headers, artifact rows, change strips) that still
  truncate.

## Decisions

- Drop the fixed row height (`h(24)`) and `.truncate()` from the task row and
  let the description div wrap by default. Switch `items_center()` to
  `items_start()` and add a little top padding so the marker sits on the first
  line.
  - Rationale: the scroll container already handles mixed row heights, and no
    virtual list depends on a uniform task row height.
  - Alternative considered: reveal the full text via a hover tooltip — rejected
    because it hides text from scanning and selection and the panel is
    read-only.

## Risks / Trade-offs

- Very long descriptions make the list taller and need more scrolling;
  acceptable, since readability is the point.
- Task rows are no longer uniform height. The `os-taskline-${i}` id reused
  across groups is pre-existing and unaffected.
