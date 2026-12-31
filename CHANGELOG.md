# Changelog

## 0.1.0

- Package the local search CLI with Cargo and system SQLite.
- Discover local modules and Mathlib, with optional explicit source roots.
- Index declaration text, compiled references and import edges. Refresh changed
  entries in a transaction and flag stale results.
- Search names and phrases, suggest premises, inspect dependencies and locate
  a tactic that uses a declaration in a compiled example.
- Run full lookups through fresh Lean or an optional Megalurbo session.
