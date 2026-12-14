## Why

A monorepo can have a shared OpenSpec directory and separate ones for individual components. The panel already searches upward from the focused folder, but it clears its view before finding out whether the root changed. Moving between folders within a component can therefore discard the open file and expanded sections.

## What Changes

- Debounce changes to the focused pane's working directory by 250 ms, then resolve the nearest ancestor with an `openspec/changes` directory on the pane's machine. Check the directory containing `.git/` for OpenSpec before stopping the search there.
- Keep the current view during discovery. Preserve it when the result resolves to the same machine and OpenSpec directory.
- Switch the panel to the new root's changes, specs, and schema when the root changes. Show the empty state after a successful lookup with no match.
- Ignore stale lookup results after a newer focus or directory change.

## Capabilities

### New Capabilities

- `openspec-root-discovery`: Follow the focused pane across component roots without resetting the panel for navigation within one root.

## Impact

The OpenSpec mod's discovery, refresh, and watch lifecycle will change. The layout and tab controls are outside the scope of this proposal, as is remembering a separate file or expansion state for each tab.
