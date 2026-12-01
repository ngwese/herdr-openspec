# Tasks

## 1. Wrap task descriptions

- [x] 1.1 Remove the fixed row height and `.truncate()` from `taskLine` so the description wraps
- [x] 1.2 Top-align the completion marker with a small top padding to match the first line
- [x] 1.3 Verify short tasks still render on one line and long tasks wrap fully

## 2. Verify

- [x] 2.1 Run `herdr-app check` on the mod and confirm the view renders without errors
- [x] 2.2 Review the change detail with a change whose `tasks.md` has a long description
- [x] 2.3 Run `openspec validate wrap-task-descriptions` and resolve any issues
