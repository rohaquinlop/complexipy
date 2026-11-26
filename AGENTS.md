# complexipy

Cognitive complexity analyzer for Python: it measures how hard code is for
humans to understand. Scoring follows G. Ann Campbell's SonarSource cognitive
complexity paper. The engine is Rust under `crates/`; `complexipy/` is the thin
Python package over the compiled `_complexipy` extension.

## Commands

```bash
uv sync                                             # install dependencies
uv run maturin develop                              # build the Rust extension
uv run pytest                                       # Python suite (testpaths = tests/)
cargo test --workspace                              # Rust tests, whole workspace
UPDATE_SCHEMA=1 cargo test -p complexipy-cli committed_schema  # regenerate complexipy.schema.json
grep -H '^description' crates/*/Cargo.toml          # what each crate does
grep -m1 -HE '^"""|^//!' tests/*.py crates/*/tests/it/*.rs  # what each test file covers
uv run ruff check .                                 # lint
uv run ruff format .                                # format
uv run ty check .                                   # type check
cargo check -p complexipy-core --no-default-features
cargo check -p complexipy-wasm --target wasm32-unknown-unknown
cargo clippy --manifest-path zed/Cargo.toml --target wasm32-wasip2  # Zed extension
uv run complexipy . --diff main --max-complexity-allowed 15  # run the tool
./benchmarks/benchmark-cli.sh; ./benchmarks/benchmark-competitors.sh  # timing, README chart
./build-wasm.sh                                     # wasm-pack -> web/wasm/
./serve-web-version.sh                              # serve web/ on :8080
complexipy lsp                                      # stdio LSP server
uv run mkdocs serve                                 # preview the docs site
./deploy-docs.sh                                    # deploy the docs site by hand
```

- Rebuild after any `crates/**/*.rs` edit: `uv run maturin develop`. Without it,
  pytest exercises the `.so` built from the previous source, and both a pass and
  a failure are meaningless.
- CI runs `cargo test --workspace`, clippy, fmt, and the wasm check, but nothing
  checks `--no-default-features`: run that one by hand whenever you touch a
  feature gate. Each crate declares its own target and features, so read its
  `Cargo.toml` before adding a dependency.
- One test: `uv run pytest tests/main.py::TestFiles::test_match`, or
  `cargo test -p complexipy-core rules::registry`.
- `cargo test -p complexipy-core` alone does not compile the `config` feature,
  so its tests are skipped. Use `cargo test --workspace`, which is what CI runs.

## Invariants

- A shared type that crosses into Python changes in four places in lockstep: the
  type declaration, the `#[pymodule]` export list, the stubs in
  `complexipy/_complexipy.pyi`, and `tests/test_stubs.py`, which reads the Rust
  declarations and fails when a stub disagrees.
- Rules consume `ComplexityRegion`s. A rule never re-parses source to find structure.
- `--fix` applies a suggestion only inside a function over the threshold, and
  only when its tier is `MachineApplicable` and its `CodeSuggestion.spliceable`
  flag is true. Each pass checks the threshold again. Never gate fixes on
  `rule_id`.
- `RuleRegistry::analyze()` drops inactive rules first, then sorts, resolves
  overlap, and caps the result at 5 plans per function. `effectiveness` in
  `RuleMetadata` is the single ranking source; no `match rule_id` exists
  anywhere.
- Rule selection lives in one `RuleSet`: `--ignore` wins over `--select`, a bare
  `# complexipy: ignore` drops the function, and `# complexipy: ignore[C007]`
  subtracts rules for one function only.
- A new rule is registered in `register_defaults()` and documented in both
  `docs/refactoring-rules.md` and `docs/es/refactoring-rules.md`.
- Never emit a suggestion the tool cannot stand behind. When a heuristic is not
  confident, emit `help` text rather than a wrong `suggestion`, and never print a
  complexity number the code knows is fabricated.
- Over the threshold means strictly greater than `max-complexity-allowed`, in the
  CLI and in the server alike.
- The server analyzes only `python` documents, or paths ending in `.py`.
- On stdout the server writes protocol frames and nothing else. Every log line
  goes to stderr, and the `lsp` branch of `complexipy/cli.py` never prints.
- Exclusion has two matchers: the walker's pattern program and
  `helpers::exclude::ExcludeMatcher`, which the server compiles once per config
  load for open documents. `helpers/exclude/tests.rs` pins them together, so a
  change to one has to keep the other in agreement. Patterns match relative to
  the path argument or cwd, and explicit file arguments bypass them, like ruff.
- Start at most one git process per repository root, since each costs tens of
  milliseconds. Find the roots in Rust: walk up to a `.git` directory or file.
- The public Python API is a compatibility promise: `complexipy/__init__.py`, its
  `__all__`, and the `DiffStatus` values. A new export needs docs in `docs/` and
  `docs/es/`. `run_lsp` is a process entry point and stays out of `__all__`.
  It raises `ValueError` or `RuntimeError`. A panic reaching Python is a bug.
- Repository content is untrusted: read via `fs_guard::read_bounded`, write via
  `fs_guard::write_atomic`, escape terminal and log text via
  `sanitize::escape_controls`. `showMessage` sends constant text.

## Testing

- `tests/main.py` asserts the exact totals for the fixtures in `tests/src/`, plus
  paper conformance. An algorithm change renegotiates those numbers
  deliberately, never to make a run go green, and adds `TestPaperConformance`
  cases asserting `code_complexity(code).complexity` for what it fixes and keeps.
- `tests/fixtures/refactor_plans/` holds rule-behaviour fixtures and stays out of
  the `tests/src/` corpus, so rule work does not perturb the asserted totals.
- `pyproject.toml` collects `tests/main.py` (`python_files`) and skips
  `tests/src/` (`norecursedirs`).
- Rust tests that need private items are a `mod tests;` child module in a sibling
  file, as in `utils.rs` and `utils/tests.rs`. A new test file is invisible until
  its owning module declares it, so no inline `mod tests { }` and no `#[path]`.
- Integration tests go in `crates/<crate>/tests/it/`, declared in its `main.rs`.
  A file placed directly in `tests/` links one more test binary. Every test file
  opens with a one-line `"""` or `//!` doc saying what it covers.
- Read the LSP child's stdout in `tests/test_lsp.py` with `os.read` on a raw fd.
  A buffered read swallows the frame, and the following `select` then reports an
  empty pipe.
- CI runs on `windows-latest` too. Tests must pass there: use pathlib and avoid
  POSIX-only assumptions.

## Conventions

- Use `uv` for everything: `uv run pytest`, `uv run ruff`, `uv run complexipy`.
  Never `pip`, and never `python -m`.
- Commit only when asked. Stage explicit paths, never `git add -A` or `git add .`.
- Commit subjects and PR titles follow Conventional Commits. `CONTRIBUTING.md`
  states the rule; CI enforces the PR side.
- Record each behavior change under Unreleased in `CHANGELOG.md` and
  `docs/es/changelog.md`: scores, fingerprints, SARIF, exit codes, exclusion.
- Before implementing, check the linked issue or pull request with `gh` for the
  full scope and any earlier discussion.
- A `vscode-vX.Y.Z` tag releases the VS Code extension through
  `vscode-release.yml`, and `release.yml` ignores it. Push one only after the
  complexipy release with every server feature that extension version needs.
- Run `pre-commit run --files` with quoted paths. Unquoted globs yield a bogus "no files to check".

## Code Style

- No comments in code. The code must speak for itself.
- Exception: YAML and shell scripts may carry a comment that records a build
  invariant or the reason for a step. Those files are read while editing CI,
  and the comment is often the rule's only record.
- Docstrings only when necessary, and only about what the function does. Never a
  changelog or a history note.
- ASCII punctuation only. No em dash, en dash, or horizontal bar in code,
  comments, docs, or commit messages.
- Pre-commit runs complexipy on itself with `max-complexity-allowed = 15`,
  mdformat, and yamlfix. `SKILL.md` files are excluded from mdformat: it has no
  frontmatter support and rewrites the opening and closing `---`, which destroys
  the YAML that makes a skill loadable.

## Agent Configuration

- `AGENTS.md` (this file) is canonical. There is no `CLAUDE.md`.
- `.agents/skills/` holds the real skill files. `.claude/skills` is a symlink to
  `../.agents/skills`: do not replace it with a copy.
- `.agents/hooks/` holds the quality gate that `.claude/settings.json` and
  `.pi/hooks.json` both run. Add a new check there, not in one agent's hooks.
- `.sdd/` holds the specs and the change artifacts. Do not commit it.
- This file stays at or under 150 lines and 1,300 words, and a test fails above
  either: delete a line to add one, never raise the limit. No inventories of
  files or tests: point to a command that lists them. Update it in the same
  commit as a change to a command, an invariant, or a convention.
