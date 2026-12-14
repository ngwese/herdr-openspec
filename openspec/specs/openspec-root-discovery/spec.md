# openspec-root-discovery Specification

## Purpose

The OpenSpec panel follows the focused pane across component roots and preserves the current view when navigation stays within the same root.

## Requirements

### Requirement: Resolve the focused pane's OpenSpec root

The panel SHALL debounce focused location changes and asynchronously search on the focused pane's machine for the nearest ancestor containing an `openspec/changes` directory. It SHALL check the directory containing `.git/` for a match and SHALL terminate the search there if no match is found.

#### Scenario: Component root takes precedence

- **WHEN** a pane is focused beneath a component and both the component and monorepo have an OpenSpec root
- **THEN** the panel displays the component's changes and specs using that root's schema

#### Scenario: Parent root is the fallback

- **WHEN** the component has no OpenSpec root and a parent directory has one
- **THEN** the panel displays the nearest matching parent's OpenSpec data

#### Scenario: Git root bounds discovery

- **WHEN** an ancestor contains a `.git` directory and there is no OpenSpec root below it
- **THEN** the panel uses the OpenSpec root at that ancestor if present
- **AND** it shows the empty state if no OpenSpec root exists through that ancestor, even if a parent above it has one

#### Scenario: Rapid location changes

- **WHEN** the focused location changes several times within the debounce period
- **THEN** the panel keeps its current view during discovery and starts a lookup for the final location after the debounce
- **AND** an earlier lookup that completes late cannot replace the current view

### Requirement: Rebuild the panel only when the resolved root changes

The panel SHALL compare successful lookup results using the machine and resolved OpenSpec directory before resetting root-specific view state.

#### Scenario: Navigation within a root

- **WHEN** the focused pane moves to another directory or tab that resolves to the same OpenSpec root on the same machine
- **THEN** the panel retains its open file, expansion state, and existing watch

#### Scenario: Switch between roots

- **WHEN** a lookup resolves to a different path or machine
- **THEN** the panel cancels the former root's watch and loads the new root's changes, specs, and schema
- **AND** a pending read for the former root cannot update the new view

#### Scenario: No root is found

- **WHEN** a successful lookup finds no matching ancestor for the current location
- **THEN** the panel releases the previous root and displays its empty state
