# Proposal

## Why

`layouts/main-openspec.json` and `mods/tabs-openspec` were cloned from Herdr's
`main` layout and `tabs` mod at version 0.1.15. Herdr 0.1.19 replaces that
shell with a new "sheet" design — a `sheet-side` sidebar, a `sheet-tabs` tab
row with responsive panel buttons, a `sheet-pane` header, root layout options
(pane gaps, sidebar button, space marks, helpers), and side panels drawn
`bare`. The clone still ships the old shell, so it misses these improvements and
drifts further from upstream with every release.

## What Changes

- Rebase `layouts/main-openspec.json` on the 0.1.19 `main` layout: `sheet-side`
  sidebar (with `part` props), `sheet-tabs` tab row, `sheet-pane` pane headers,
  the sheet row's margins and corners, the root `options`, `preview`,
  `traffic_lights` and `terminal_padding`, and the panel stack whose `files`
  and `changes` children use `props.bare`.
- Keep the OpenSpec integration: the tab block points at a `tabs-openspec`
  clone that always offers an OpenSpec panel button, and the panel stack keeps
  the `openspec` child.
- Rebase `mods/tabs-openspec` on `sheet-tabs` 0.1.19 (copy `sidebar.js`,
  `foot-*.svg` and `preview.svg`, and the responsive tab/panel/window code),
  then re-add the OpenSpec button — including it in the responsive width math
  and the per-space panel memory.
- Add a `bare` prop to `mods/openspec` so the panel drops its own border,
  background and rounded corners and matches the sheet's surfaces.
- Refresh `README.md` and `RECIPE.md` for the new base and re-clone
  instructions.

## Capabilities

### New Capabilities
- `app-shell`: the OpenSpec layout's window shell and how the OpenSpec panel is
  hosted beside Herdr's Files and Changes panels.

### Modified Capabilities

## Impact

- `layouts/main-openspec.json`, `mods/tabs-openspec/*`, `mods/openspec/main.js`,
  `README.md`, `RECIPE.md`.
- No change to the panel's data behavior (changes, tasks, specs) or to how the
  `openspec/` folder is read.
