# app-shell Specification

## Purpose
The OpenSpec layout's window shell: the sidebar, tab row, pane headers and side
panel that host the OpenSpec, Files and Changes views.

## Requirements

### Requirement: OpenSpec panel is offered beside Files and Changes

The OpenSpec layout SHALL present the OpenSpec panel as a peer of Herdr's Files
and Changes panels, reachable from the tab row.

#### Scenario: Panel button is present
- **WHEN** the OpenSpec layout is active
- **THEN** the tab row shows an OpenSpec button next to the Files and Changes buttons
- **AND** the panel stack includes an `openspec` child

#### Scenario: Toggling the panel
- **WHEN** the person clicks the OpenSpec button while another panel is showing
- **THEN** the OpenSpec panel is shown and the other panel is hidden
- **WHEN** the person clicks the OpenSpec button while it is showing
- **THEN** the panel column is hidden

#### Scenario: Remembered per space
- **WHEN** the person switches away from a space with the OpenSpec panel open and back
- **THEN** that space shows the OpenSpec panel again
- **AND** spaces that chose another panel, or none, keep their own choice

### Requirement: Panel matches the shell surface

The OpenSpec panel SHALL adopt the shell's surface styling when the layout marks
it bare, so it reads as one sheet with the other panels.

#### Scenario: Bare panel
- **WHEN** the layout places the OpenSpec panel with `props.bare`
- **THEN** the panel draws no border, rounded corners or background of its own
- **AND** its header matches the other bare panels in height and type

### Requirement: Layout follows the shipped shell

The OpenSpec layout SHALL stay a thin layer over Herdr's shipped `main` layout,
differing only where the OpenSpec integration requires it.

#### Scenario: Differences from main
- **WHEN** the layout is compared with the shipped `main` layout of the same version
- **THEN** its only structural differences are the tab block pointing at `tabs-openspec` and the `openspec` child added to the panel stack
