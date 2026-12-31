# Search guide

[Quick start](../README.md) · [中文入门](../README.zh-CN.md)

Each command below assumes `megaloogle` is on your PATH. You can also use
`"$SEARCH"` from the quick start. Work from one trusted project root.

## Project layout

Use `megaloogle build` for local modules and any detected Mathlib checkout.
For local files only, use `megaloogle build --scope branch` and also pass
`--scope branch` to `find` and ordinary `show` queries. With an upstream
configured, those commands otherwise expect both indexes. Reference graph
queries default to the local project. Use `--scope upstream` for references
within a dependency. To find local uses of a Mathlib theorem, search the
branch index with its fully qualified name.

Discovery considers top-level Lean files, matching module directories,
uppercase or built module directories, and separate source roots at
`test/` and `tests/`. Source text in those test directories stays
out of the full-text corpus. Compiled references still contribute use sites
and can affect the reference bonus. Discovery skips
`lakefile.lean`, hidden folders, top-level scratch work and nested Lake
projects. It does not evaluate Lake configuration. Check the file counts
after indexing. A nonstandard project may have too few or too many files.

To select source roots explicitly, create `megaloogle.roots` at the project
root. Each scope listed overrides its own defaults. For example, a library
at `src/Tools.lean` with files in `src/Tools/`, a client under
`checks/Examples/` and two dependency packages could use the following.

```text
branch src Tools
branch checks Examples
upstream .lake/packages/mathlib Mathlib
upstream vendor/extra Extra
```

Each row has a scope, a directory and one top-level module. Use `.` for the
project root. Use relative directory names without whitespace or `..`.
Blank lines and full-line `#` comments are allowed. A root includes its
umbrella file and its submodules when present. Branch paths are source
directories. Upstream paths are package directories with sources at their
root. Compiled files must use the conventional `.lake/build/lib/lean` layout
within their package. Prefer simple dotted identifiers.

## Choose a query

| Question | Command in the example project |
| --- | --- |
| What matches a phrase? | `megaloogle find 'natural number' --kind def --context` |
| Where is the declaration? | `megaloogle show Doubles.twice_eq --context` |
| What does it use? | `megaloogle deps Doubles.twice_eq` |
| Who uses it? | `megaloogle uses Doubles.twice_eq` |
| Where does a compiled example mention it? | `megaloogle uses Doubles.twice_eq --examples --at Check` |
| Which tactic or term contains that reference? | `megaloogle show Doubles.twice_eq --full --at Check` |
| Which proofs share dependencies? | `megaloogle similar Doubles.twice_zero` |
| Which premises might help? | `megaloogle suggest Doubles.twice --at Check --context` |

Rows contain the name, a file and line, and evidence, separated by tabs.
`-n` accepts 1–100. The default is four, or two with `--context` or
`--examples`. Use `--kind def`, `lemma`, `module` or `private` with `find`.
Context adds bounded excerpts and a use site when available. Text search
splits identifiers and ranks names, documentation and signatures using
SQLite FTS5 BM25, with a bonus for resolved references. Source parsing is
approximate. Try a distinctive name or phrase if a search misses.

`show NAME --at CLIENT` pairs a local declaration with an example reference.
`--full` asks Lean to print the complete local signature and structure
fields. With both flags, Lean also parses a compiled client's source and
looks for the reference in an example body. This may include a type annotation.
Complex local syntax can prevent recovery. If so, drop `--full` and read
the surrounding source. An explicit client can be checked before its next
index refresh. Missing or stale clients fail explicit lookups.

## Suggest and check

```sh
megaloogle suggest --at Check --goal 'Doubles.twice n = 2 * n' --hyp 'n : Nat'
megaloogle match Init '(?a : Nat) + ?b = ?b + ?a' Nat.add_comm Nat.add_assoc
megaloogle find multiplication --match Doubles 'Doubles.twice ?n = 2 * ?n'
```

Give `suggest` one or more known names. Alternatively, supply both `--at`
and `--goal` to infer seeds. Repeat `--hyp` for additional context. Goal text
is compared as data. With `--at`, candidates and witnesses are restricted
to indexed imports of the module. Unindexed imports and ambiguous names
can hide useful results.

- `via=X` means X uses both a seed and the candidate.
- `shared=X` means the candidate refers to seed X.
- `used_by=X` means seed X refers to the candidate.
- `import=M` is a lexical clue from a direct import.

The graph includes statement references and omits standard toolchain
internals. The heuristic ranker cannot certify a proof. For a shortlist,
`match` runs a trusted Lean pattern in the indicated module. Repeated holes
must agree. Declaration binders stay fixed, so specializations can be missed.

## Refresh and trust

Use one writer per project. Each database under `.lake/megaloogle/` updates
in a transaction. Override the directory with `MEGALOOGLE_DIR` for a separate
index. Keep databases and their auxiliary files private and local to the
worktree. They contain source excerpts and names. Rebuild after changing
the toolchain, manifest, root configuration or dependencies. Refresh both
scopes after switching branches. Timestamps and file sizes cannot catch
every change. Rebuild affected imports and clients before relying on results.

`show --full`, `match` and `find --match` run `lake env lean --stdin`
by default. Project code, imports and patterns can execute code. Use only
trusted inputs. `MEGALOOGLE_LEAN` accepts a single executable path, with
`LEAN_GEOMETRY_LEAN` retained as a fallback for older integrations. Supply
the appropriate Lean environment when overriding the executable.

## Optional Megalurbo session

Build and index the project first. Set `TURBO` to the absolute path of the
Megalurbo executable. For the quick-start project, use the same terminal
in `examples/` and wait for `ready` after starting the session.

```sh
unset LEAN_PATH LEAN_SRC_PATH
export LEAN_PATH="$(lake --no-cache env printenv LEAN_PATH)"
"$TURBO" serve &
```

```sh
MEGALOOGLE_LEAN="$TURBO" MEGALURBO_TIMING=1 \
  megaloogle show Doubles.twice_eq --full --at Check
"$TURBO" stop
```

The stderr message `megalurbo interface=owner` confirms a resident lookup.
The adapter recognizes the exact embedded query script. An unknown script
or an absent owner can fall back to fresh Lean. After input drift, stop the
owner, check the build, refresh the index and restart. See
[CONTRIBUTING.md](../CONTRIBUTING.md) for the optional comparison test.
