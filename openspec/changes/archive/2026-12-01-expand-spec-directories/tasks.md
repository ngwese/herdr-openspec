# Tasks

## 1. Know each spec's shape

- [x] 1.1 List and cache each spec directory's files during refresh so the row knows its file count
- [x] 1.2 Treat a directory as single-file only when it has exactly one file and no subdirectories

## 2. Row behavior

- [x] 2.1 Open the file directly when a single-file spec row is clicked
- [x] 2.2 Expand a multi-file spec row in place to show its files, and collapse it on a second click
- [x] 2.3 Render child file rows with the existing tree rows and open the clicked file in the preview
- [x] 2.4 Reflect expanded/collapsed state in the disclosure triangle
- [x] 2.5 Render a spec file opened from the list without an intermediate detail item, so Back returns to the list
- [x] 2.6 Keep the spec path in the breadcrumb for list-rooted previews

## 3. Verify

- [x] 3.1 Run `herdr-app check` on the mod and confirm the view renders without errors
- [x] 3.2 Verify a single-file spec (e.g. `task-list`) opens `spec.md` in one click
- [x] 3.3 Verify a multi-file spec expands inline and its children open on click
- [x] 3.4 Verify Back from a spec file returns straight to the main list
- [x] 3.5 Run `openspec validate expand-spec-directories` and resolve any issues
