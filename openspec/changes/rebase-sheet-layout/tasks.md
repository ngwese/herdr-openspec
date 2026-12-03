# Tasks

## 1. Rebase the layout

- [x] 1.1 Start from the shipped 0.1.19 `main` layout and re-apply only the OpenSpec edits
- [x] 1.2 Point the sidebar/tabs/pane blocks at `sheet-side`/`tabs-openspec`/`sheet-pane` and keep the root `options`, `preview`, `traffic_lights` and `terminal_padding`
- [x] 1.3 Add the `openspec` child to `panel-body` and mark `files`, `changes` and `openspec` `bare`
- [x] 1.4 Set `cloned_from` to `{name: "main", version: "0.1.19"}`

## 2. Rebase the tab-row mod

- [x] 2.1 Copy `sheet-tabs` 0.1.19's `main.js`, `sidebar.js`, `foot-left.svg`, `foot-right.svg` and `preview.svg` into `mods/tabs-openspec`
- [x] 2.2 Update `mod.json` to `cloned_from: {name: "sheet-tabs", version: "0.1.19"}` and drop the now-unused `win-*.svg` copies
- [x] 2.3 Re-add the OpenSpec panel button, including it in the responsive width math and the always-offered panel list

## 3. Bare styling

- [x] 3.1 Add `bare` prop support to `mods/openspec`, mirroring the `files`/`changes` panels' border, background, corner and header treatment

## 4. Docs

- [x] 4.1 Update `README.md` and `RECIPE.md` for the new base, the dropped status row, and the re-clone/reset steps

## 5. Verify

- [x] 5.1 Run `herdr-app check` on both mods and confirm they render without errors
- [x] 5.2 Switch to `main-openspec` and confirm the tab row shows Files, Changes and OpenSpec, and the panel opens bare
- [x] 5.3 Confirm per-space panel memory and the new layout options (pane gaps, sidebar button, space marks, helpers)
- [x] 5.4 Run `openspec validate rebase-sheet-layout` and resolve any issues
