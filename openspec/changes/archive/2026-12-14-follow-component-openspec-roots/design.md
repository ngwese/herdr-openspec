## Context

The current refresh path ties the displayed view to the focused folder. It resets panel state and cancels the watch before the async ancestor search completes.

## Decisions

- Track the desired lookup location separately from the displayed root. Use Herdr's live focus and working directory to schedule one lookup after 250 ms of stability. Reuse the existing ancestor search so a component root takes precedence over a parent root. At each ancestor, check for `openspec/changes` first, then stop if that ancestor contains a `.git` directory. This allows a match at the Git root and prevents inheriting a root from outside the repository.
- Give each lookup a request identity. Invalidate it as soon as focus or the working directory changes, including during the debounce. Check that identity before applying results so slow remote lookups cannot replace the current view.
- Identify the displayed root by machine and resolved path. Keep its view and watch if this pair matches. If the pair changes, cancel the previous watch, reset root-specific state, and load the new root's data and schema. Prevent outstanding reads for the former root from writing into the new view.
- Keep local watches and remote polling. Separate data refresh from discovery so ordinary watch events can refresh the displayed root without rebuilding the panel. Keep a discovery fallback for roots created or removed while the working directory stays the same. Treat lookup errors separately from successful lookups with no match.

## Trade-offs

The prior content stays visible during the debounce and lookup. A single displayed view keeps state tied to the current root. Returning to a root after visiting another root loads it afresh.
