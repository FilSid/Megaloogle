# Megaloogle

A local theorem search and premise selection engine for Lean 4, combining full-text search, elaborated references, and proof dependency graphs.

[简体中文](README.zh-CN.md) · [Search guide](docs/usage.md) · [Contributing](CONTRIBUTING.md)

Start with a mathematical phrase. Find the declaration, see where it is used,
then ask Lean for its full type alongside a tactic that uses it. The index
lives in your project. Regular searches need no server, API key or Lean process.

## Try it on a small proof

Use Rust 1.91+ with Cargo, system SQLite 3.38+ with JSON and FTS5, and
Lean 4.36.0 via Elan. On macOS the Xcode Command Line Tools provide the
libraries and linker. The [example](examples/Doubles/Basic.lean) has no
external Lean packages. If needed, install its toolchain once with
`elan toolchain install leanprover/lean4:v4.36.0`.

From this repository's root, build the CLI and the sample project.

```sh
cargo build --release --locked --offline
export SEARCH="$PWD/target/release/megaloogle"
cd examples
lake --no-cache build
"$SEARCH" build
"$SEARCH" find multiplication --context
"$SEARCH" show Doubles.twice_eq --full --at Check
```

The last command prints the type and finds the proof step in
[Check.lean](examples/test/Check.lean). Look for these lines.

```text
Doubles.twice_eq (n : Nat) : Doubles.twice n = 2 * n
example RHS test/Check.lean:5
exact Doubles.twice_eq n
```

Try these in the same terminal to explore the reference graph.

```sh
"$SEARCH" uses Doubles.twice_eq --examples
"$SEARCH" deps Doubles.twice_zero
"$SEARCH" similar Doubles.twice_zero
"$SEARCH" suggest --at Check --goal 'Doubles.twice n = 2 * n' --context
```

## Search your project

Keep `SEARCH` set to the absolute binary path. From a trusted Lake project
root containing `lean-toolchain`, build your imports and clients as usual,
then run `"$SEARCH" build`. Repeat after editing or rebuilding. The first
index can take a while on Mathlib. A refresh updates changed entries.

- `branch` covers local modules. `upstream` detects a local Mathlib checkout
  under `.lake/packages/mathlib`. Use `--scope branch` on both the build and
  queries to skip dependencies.
- For custom source directories or other packages, list the roots in
  [megaloogle.roots](docs/usage.md#project-layout). No Lake dependency is required.
- A source-only hit may have a short name. Fresh `.ilean` files provide resolved
  names and uses. `STALE` calls for rebuilding affected modules and refreshing.
- `show --full` and `match` invoke Lean. Run only on trusted projects and pass
  trusted patterns. A reference can occur in a statement. Check the proposed
  use in the intended proof.

See the [search guide](docs/usage.md) for query flags, ranking limits and
optional acceleration with Megalurbo. Tested on macOS arm64 with Lean 4.36.0.

[MIT License](LICENSE) · [Citation](CITATION.cff)
