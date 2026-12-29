---
name: coding-rules
description: Must use whenever you write, refactor or review code. 
---

## Layout

The reader is the next agent, new to the domain, with no comments to lean on.
Apply every rule to tests too. A repo's own instructions decide where things live;
these rules decide how the code reads.

- For Rust, also read [rust.md](rust.md).

## Rules

### Names a stranger can read

- Name functions with verbs: `build_model`, `get_name`, `convert_to_wire`. Getters
  start with `get_`; conversions use a verb (`convert_to_*`, `build_*`), not `to_*`.
- Spell every name out: `heartbeat`, not `hb`; `config`, not `cfg`; `ttl_seconds`,
  not `ttl_s`. Public acronyms (DNS, UUID, MAC, JSON, SQL, HTTP, API, TTL, ID) are fine.

### Comments say what a construct is for

- A doc comment on a type, function, constant or field states its purpose, interface
  contract, or invariant in one or two sentences. It doesn't restate the body or
  list its steps.
- A `//` comment inside a body gives a reason the code can't show: why a branch
  exists, why a library wasn't used.
- Mark a deliberate shortcut with `shortcut: <the limit>, <when to upgrade>` and
  track it in a `pending` issue.

```text
Wrong: Looks up the lease, checks whether the instance is current, and if it is,
       renews last_seen_at; otherwise …
Right: Applies a heartbeat to the reporter's lease.
```

### No hard-coded values

A value written once in code is invisible to the next agent, who will repeat it or
contradict it. Every value that carries meaning is a named constant, defined once
and imported everywhere, tests included:

- strings and numbers: keys, names, placeholders, label names, defaults, timeouts;
- fixed lists (`["", "-wal", "-shm"]`, table names, rule IDs);
- the fixed pieces a string is built from (prefixes, separators, file names). Keep
  format patterns to placeholders, or use a library that builds the value (a temp-dir
  library instead of a hand-built temp path).

Rules:

- Keep constants in one module per package, public, so other packages and tests
  import them instead of redefining them.
- Values only tests use go in a shared test constants module. Check the package
  constants first.
- Search before adding. Never define the same value twice under two names.
- Name the whole value (`GRAPH_FIXTURES_GLOB = "fixtures/graph/*.yaml"`). Split it
  only when a part is reused elsewhere.
- Not constants: a value that only names what one assertion checks, and `0`, `1` or
  an empty collection used as such.

### Functions hold only logic

- Don't nest items: no type, function, constant or import declared inside a function
  or another item. Declare it at module level, private if nothing else needs it.
- Keep functions small. If one grows past a screen or needs nested state or branches,
  extract module-level helpers or a small state type so the entry function shows the
  flow at a glance — but extract a helper only when its name states an abstraction
  the call site doesn't, not to bounce the reader through one-line indirections.

### Flat branches

- Prefer a `match`/`switch` (with guards, or a small enum naming the cases) over
  `if` / `else if` / `else` chains.
- Where that doesn't fit, use separate `if`s that return early instead of `else`.

```text
Wrong: if current … else if superseded … else …
Right: match instance_role(row, heartbeat) {
           Current    => renew_lease(…),
           Superseded => flag_superseded_heartbeat(…),
           Other      => supersede_instance(…),
       }
```

### Design for low complexity

- Prefer deep modules: small, caller-centered interfaces that hide volatile
  decisions, representations, storage, protocol details, and edge handling inside
  one owning module.
- Don't add a type, wrapper, layer, flag, or helper that only forwards or passes
  state through. Every new abstraction must earn its keep by hiding real complexity
  from callers or enforcing an invariant, index, validation, or narrower interface.
- Keep shared knowledge together; split only at independently understandable
  boundaries. When one change spreads across many files, fix ownership instead of
  adding special cases.
- Treat hard naming, long explanatory comments, or call-order traps as signals to
  redesign the boundary.
- Never cut validation at trust boundaries, error handling that prevents data loss,
  or security checks to shrink a diff.
- Parse, don't validate: convert untrusted input at the boundary into a typed
  value that makes invalid states unrepresentable instead of re-checking raw
  strings deeper in the call stack.
- Enforce dependency direction with tooling (`import-linter` contracts in Python,
  workspace crate dependencies in Rust) so lower layers cannot import higher ones.

### Errors

- No silent fallbacks and no swallowed errors: either handle the failure, propagate
  it with context naming what failed, or fail fast.
- Never crash on fallible input or I/O in production code; reserve aborts and
  assertions for impossible programming bugs.

### Reuse before writing

Before writing a helper of general use (math, parsing, retries, temp files, encoding),
look for it in the standard library, the existing dependencies, then a maintained
package. Write your own only for a reason you can state in the PR.

### No dead or duplicate code

- Delete unused constants, functions, types and dependencies in the change that
  stops using them.
- One concept, one definition: no second constant, fixture or helper with the same
  value under another name.

### Data and templates live in files

- Don't embed JSON, YAML, SQL or other templates in string literals. Put them in files
  and load them (compiled in or read at test time).
- A variant of a template (a broken report, an extra field) is a file of its own, not
  a string replace on a literal.
- Short values inside an assertion (`"02:00:00:aa:bb:01"`) are not templates.

### Tests check behaviour through the public API

- Tests live in the test directory, never beside the code they test, and call only
  the public API. Private helpers are covered through the public function that calls
  them. If a helper can't be reached that way, it is a module of its own with its own
  small API.
- Don't make something public only so a test can call it.
- Keep logic in the library; the program entry point only parses arguments and calls it.
- Put side effects (processes, network, containers, clock, filesystem roots) behind an
  interface the caller passes in, so tests reach failure paths — timeouts, crashes,
  retries — with a fake.
- No tautological tests: test observable behaviour and invariants, not constants or
  values restated from the implementation.
- Enforce the layout in CI: fail if test-only code appears under the source directory.

### Fixtures come from real output

A parser of another tool's output (CLI text, logs, an API response) is tested against
output captured from the real tool, made synthetic only where it carries private
data (names, addresses, tokens). Never write a fixture from a guess at the format;
if you can't capture it, find the format in the tool's source or docs and cite it in
the fixture's directory.
