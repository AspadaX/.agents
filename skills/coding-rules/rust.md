# Rust

Where the rules in [SKILL.md](SKILL.md) land in a Rust crate.

## Layout

```text
src/
  lib.rs           all logic; `pub mod` per module
  main.rs          parse arguments (clap), call the library, map errors to exit codes
  constant.rs      `pub mod constant`: every const and static of the crate
sql/               one file per query, loaded with include_str! into constant.rs
migrations/        SQL schema
tests/
  it/main.rs       the one test binary: `mod common; mod <area>;`
  it/<area>.rs     tests per area of the public API
  it/common/       shared helpers; constant.rs holds test-only values
  data/            fixtures and templates; fixtures/ when paired with snapshots
```

- Cargo builds every top-level file in `tests/` as its own binary, so link time grows
  with each one. One `tests/it/main.rs` keeps it to one.
- Files in a subdirectory of `tests/` are not test crates; only `main.rs` pulls them in.

## Tests

- No test code under `src/`: no inline `mod tests`, no `#[test]`, no test-only
  constants, no `#[path = "../tests/…"]` module. CI step, which also catches
  `cfg(all(test, …))` and fails when `src` is missing:

  ```yaml
  - run: "test -d src && ! grep -rnE '#\\[(cfg\\([^]]*\\btest\\b|test\\])' src"
  ```

  In a workspace, loop over `crates/*/src`.
- Reach failure paths through a trait or a spawner/clock parameter that the public
  constructor accepts (`Worker::with_spawner(fake)`), not through private access.

## Constants

- `format!` needs a literal pattern: keep it to `{}` placeholders and pass every fixed
  piece from `constant.rs`.
- Prefer a crate that builds the value: `tempfile` over a hand-built temp path, `url`
  over string concatenation.

## Branches

- `let … else` for an early return is fine.

## Files

- Templates compiled in: `include_str!("../tests/data/report.json")` or into a
  constant in `constant.rs`. Test-time data: read from `tests/data/`.

## Errors and lints

- Library crates define structured error types (`thiserror`) and convert via `From`;
  binary entry points may use `anyhow` with context.
- No `.unwrap()` in non-test code; use `.expect("...")` only for invariants whose
  failure is a bug.
- Override lints with `#[expect(lint_name, reason = "...")]` instead of `#[allow]`,
  so dead overrides fail when the lint no longer triggers.
