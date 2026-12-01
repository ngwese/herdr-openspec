# task-list Specification

## Purpose
The task list view shows the tasks parsed from a change's `tasks.md`, grouped
under their section headings with completion state and progress, inside the
OpenSpec panel's change detail.

## Requirements

### Requirement: Full task descriptions stay readable

The task list view SHALL show each task's complete description without
truncation, wrapping the text across as many lines as the available width
requires.

#### Scenario: Task description wider than the panel
- **WHEN** a change's `tasks.md` has a task whose description is wider than the panel
- **THEN** the task row grows to show the entire description, wrapped across lines
- **AND** the completion marker stays beside the first line of the description

#### Scenario: Task description that fits on one line
- **WHEN** a task's description fits within the panel width
- **THEN** the row renders on a single line with the existing spacing
