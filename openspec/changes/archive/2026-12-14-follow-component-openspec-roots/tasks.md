## 1. Discover component roots

- [x] 1.1 Debounce focused location changes and guard asynchronous results with a request identity. Check for OpenSpec at the Git root before stopping the ancestor search.
- [x] 1.2 Keep the visible root separate from the lookup location and compare resolved roots by machine and path.
- [x] 1.3 Route watch and polling refreshes through the displayed root, with fallback discovery for roots created or removed in place.

## 2. Apply root changes

- [x] 2.1 Preserve open content, expansion state, and watches when navigation resolves to the same root.
- [x] 2.2 On a root change, retire the old watch and reads, reset root-specific state, and load the new data and schema.
- [x] 2.3 Handle no match and lookup failures as distinct outcomes.

## 3. Verify panel behavior

- [x] 3.1 Exercise same-root navigation, nested roots with different schemas, parent fallback, a match at the Git root, and no match when OpenSpec exists only above the Git root.
- [x] 3.2 Exercise rapid tab and directory changes with delayed results, including matching paths on different machines.
- [x] 3.3 Run the Herdr mod checker and verify watch and polling behavior in the app.
