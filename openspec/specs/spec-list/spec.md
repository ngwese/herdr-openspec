# spec-list Specification

## Purpose
The Specs section lists the capabilities under `openspec/specs/` and lets a
person open the files each spec directory contains, inline, from the panel's
top-level list view.

## Requirements

### Requirement: Spec directories reveal their files in one click

The Specs section SHALL let a person reach a spec file from its spec row in a
single click, expanding the directory in place when it holds more than one file.

#### Scenario: Spec directory with a single file
- **WHEN** the person clicks a spec row whose directory contains exactly one file and no subdirectories
- **THEN** that file renders in the preview immediately
- **AND** no intermediate expansion step is required

#### Scenario: Returning from a spec file
- **WHEN** a spec file opened from the list is showing and the person clicks Back
- **THEN** the main list returns immediately
- **AND** no intermediate spec-directory listing appears

#### Scenario: Spec directory with multiple files
- **WHEN** the person clicks a spec row whose directory contains more than one file or a subdirectory
- **THEN** the row expands in place to show the files beneath it
- **AND** clicking one of those files renders that file in the preview

#### Scenario: Collapsing an expanded spec directory
- **WHEN** the person clicks an expanded spec row again
- **THEN** the row collapses and hides the files beneath it

### Requirement: Disclosure state is visible

A spec row SHALL show whether its files are hidden or revealed, so the row's
state matches what is on screen.

#### Scenario: Reading the disclosure triangle
- **WHEN** a spec row is collapsed
- **THEN** its triangle points right
- **WHEN** a spec row is expanded
- **THEN** its triangle points down
