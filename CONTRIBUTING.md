# Contributing to Megaloogle

Start with the [example project](README.md). Use small synthetic Lean files
to report problems. Include the command, Lean version and expected result.
Please keep private project sources, databases and build products local.

## Local checks

Use the README prerequisites plus Python 3.11+ for the integration tests.
From the repository root run the following.

```sh
cargo fmt --all -- --check
cargo clippy --offline --locked --all-targets -- -D warnings
cargo test --offline --locked
cargo build --release --offline --locked
python3 -B tests/test.py --lean
```

The CLI tests use temporary directories. Omit `--lean` for index-only checks.
For a separate build directory set `MEGALOOGLE_BIN` to the binary path.
The real Lean tests check pattern matching, full signatures, stale inputs,
and the difference between a statement reference and an example proof step.

## Optional Megalurbo check

With a separate Megalurbo build on macOS arm64, set `MEGALURBO_BIN`
to its absolute path. With sibling checkouts, run the following.

```sh
MEGALURBO_BIN="$PWD/../Megalurbo/target/release/megalurbo" python3 -B tests/test.py --lean
```

The test checks output against fresh Lean with the session off and with it
running. It also checks for a resident response on repeated queries.
Changes to `src/Interface.lean` change the digest recognized by Megalurbo.
Review the script and adapter together before updating a supported digest.
Update the index format identifier in `src/index.rs` when old data can no
longer be reused safely.

Contributions are licensed under the [MIT License](LICENSE).
