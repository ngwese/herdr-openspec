# Design

## Context

The repo's layout and tab bar were cloned from Herdr `0.1.15`. Herdr `0.1.19`
ships a new `main` layout built from `sheet-side` (sidebar), `sheet-tabs` (tab
row) and `sheet-pane` (pane header) mods, with root `options`, a sheet row with
8px side margins, and a panel stack whose `files`/`changes` children are drawn
`bare`. The old clone references `workspace-chrome`, `spaces`, `agents`,
`pane`, `workspace-status` and the old `tabs` mod, none of which the new shell
uses.

Upstream `sheet-tabs` is 282 lines and pulls in `./sidebar.js` plus
`foot-left.svg`/`foot-right.svg`; it computes responsive panel labels/icons and
draws Windows window buttons from `mods/tabs/win-*.svg`. The repo's
`tabs-openspec` predates all of this and only adds an OpenSpec panel button.

## Goals / Non-Goals

**Goals:**
- Adopt the 0.1.19 sheet shell and its look/options.
- Keep the OpenSpec panel as a first-class peer of Files and Changes, with its
  own button and per-space memory.
- Keep the layout a two-edit layer over the shipped `main` layout.
- Match the bare panel surfaces.

**Non-Goals:**
- Changing the panel's data behavior (changes, tasks, specs) or the
  `openspec/` file handling.
- Porting the Files panel's Windows/PowerShell fallback (still Unix-only).
- Inventing new layout options beyond the shipped ones.

## Decisions

- **Rebase from the shipped file, don't hand-merge.** Take the 0.1.19 `main`
  layout as the base and re-apply only the two OpenSpec edits: point the tabs
  block at `tabs-openspec`, and add the `openspec` child to `panel-body`
  (giving `files`, `changes` and `openspec` `props.bare`). Set
  `cloned_from: {name: "main", version: "0.1.19"}`.
  - Alternative considered: diff-patch the old layout — rejected because the
    shell changed shape (sidebar, sheet margins, options), so a patch would be
    most of the file anyway.
- **Rebase `tabs-openspec` from `sheet-tabs`.** Copy `main.js`, `sidebar.js`,
  `foot-left.svg`, `foot-right.svg` and `preview.svg` into the repo, bump
  `mod.json`'s `cloned_from` to `{name: "sheet-tabs", version: "0.1.19"}`, then
  re-apply the one integration change: append `"openspec"` to the panel list it
  reads (`shared("workspace.panels")`) and add
  `panelButton("openspec", "OpenSpec", "mods/openspec/openspec.svg")`. Also add
  the OpenSpec width to `panelWidths`/`iconWidths` so label/icon responsiveness
  accounts for it, and toggle/remember it like Files and Changes.
  - The clone rewrites its own `mods/sheet-tabs/foot-*.svg` paths to
    `mods/tabs-openspec/foot-*.svg`; the `mods/tabs/win-*.svg` references stay
    (they are shipped `tabs` assets), so the four copied `win-*.svg` files are
    dropped.
  - Alternative considered: reference the shipped `sheet-tabs` directly and
    find another place for the OpenSpec button — rejected because the button
    lives inside the tab row mod.
- **Add `bare` to `mods/openspec`.** Read `props()?.bare === true` in `render`
  and, mirroring `files`/`changes`, drop `rounded(10)`, `bg(t.background)` and
  `border_1()`, shrink the header from 42px to 32px, and use
  `font_medium`/12.5 text for the bare header.
- **Keep the version marker honest.** Both `cloned_from` entries name the
  upstream file and the version they were taken from, so a future rebase is a
  diff against that version.

## Risks / Trade-offs

- **Drift.** A clone never tracks upstream; this rebase will need repeating.
  The README/RECIPE call this out and the version markers make the base clear.
- **Saved clicks.** `layouts/.state/main-openspec.json` from the old shell may
  not map onto the new node ids; recommend `layout.reset {name:"main-openspec"}`
  after installing. The layout file's structure wins over stale clicks anyway.
- **Shipped-asset dependency.** The Windows window icons come from
  `mods/tabs/`; if a future Herdr drops `tabs`, copy them into the clone then.
