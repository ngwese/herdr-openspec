# Design

## Context

The Specs section renders one `specRow` per spec (`this.specs` is just
`{ name }`). Clicking a row calls `openItem("spec", name)`, which switches to
the spec detail view and lists the directory there; a second click on the file
row previews it. The change detail already expands a specs tree in place with
`buildTree` + `rows`, but the top-level list does not.

The preview resolves a file path against the open item's base directory
(`this.base`, set by `loadFiles`), which is null while the list view is showing.
Opening a spec file from the list therefore has to establish that base too, and
the preview's staleness guard must treat a null open item as valid rather than
rejecting it.

## Goals / Non-Goals

**Goals:**
- One click from a spec row to a single-file spec's content.
- Inline expansion of multi-file spec directories, with each child file opening
  on click.
- Keep the list responsive and avoid re-listing on every repaint.

**Non-Goals:**
- Changing the Changes section or the change-detail Specs tree.
- Reworking how the detail view or the preview resolves paths beyond what the
  list needs.

## Decisions

- Know each spec's shape by listing its directory once and caching the result
  (`spec -> files`), so a click decides between "open the single file" and
  "expand inline" without a second listing.
  - Rationale: the branch depends on the file count, so the count has to be
    known before the click can act. A cache keyed by spec name keeps the cost
    to one `listFiles` per spec.
  - Alternative considered: always expand on click and let a one-child list
    stand in — rejected because the goal is a single click straight to the
    content.
- Track expanded spec rows in a set (like the existing `collapsed` set for the
  detail tree) and render the single-file case as a list-rooted preview: the
  file previews with the spec directory as its base but without opening the
  spec detail item, and a scope label (`specs/<name>`) keeps the breadcrumb
  informative. Back then returns straight to the list instead of a one-child
  detail view.
- Compare the open item by identity in `show()` rather than by kind/name, so a
  list-rooted preview (no open item) still resolves while an intervening
  navigation still discards a stale read.
- Reuse `buildTree`/`rows` for the inline children so nested spec files and the
  existing folder/file rows and preview behavior carry over.

## Risks / Trade-offs

- Listing every spec's directory adds one `exec` per spec on refresh; for repos
  with many specs this is more work than today. Caching and the existing 10 s
  refresh bound it, and it can move to lazy-on-first-click if it proves costly.
- A spec directory can hold nested folders as well as files; "single file" is
  defined as exactly one file and no subdirectories, so anything richer expands.
