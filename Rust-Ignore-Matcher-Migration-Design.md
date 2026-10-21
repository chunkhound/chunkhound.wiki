# Rust Ignore-Matcher Migration — Design (ALGINF-5737)

Status: **Planned** (design agreed, implementation not started)

## Why

`chunkhound/utils/ignore_engine.py` (~840 lines), `chunkhound/utils/file_patterns.py` (~930 lines, including a Python `os.walk` fallback scanner) and `chunkhound/services/realtime_path_filter.py` duplicate what the Rust `scan_files` does with the `ignore` crate. `src/AGENTS.md` lists an unfixed anchor-pruning bug in the Python fallback scanner.

## Goals (user stories)

- **Consistency:** batch indexing and real-time watching make identical include/exclude/gitignore decisions, so a file is never indexed by one path and skipped by the other.
- **Bug removal:** deleting the Python fallback scanner removes the anchor-pruning bug.
- **Speed:** `should_index(path)` becomes a fast native call, so event bursts don't saturate Python.
- **Maintainability:** one Rust ignore matcher with a thin Python wrapper; pattern semantics live in one place, covered by a shared test matrix.

## Current state

- `src/lib.rs::scan_files` uses the `ignore` crate (0.4) but only handles extensions, exact names, `skip_dirs` and simple excludes. It does not read `.gitignore`/`.chignore` or understand repo nesting.
- `ignore_engine.py` is the pathspec-based, repo-aware matcher, with a Python backend and an optional libgit2 (`pygit2`) backend selected by `gitignore_backend`.
- `RealtimePathFilter.should_index` calls into the Python engine and `file_patterns` for every filesystem event.
- Roughly 53 test files and callers in `indexing_coordinator`, CLI `run.py`, `git_discovery`, `code_mapper` and the realtime adapters reference these modules.

## Design

One Rust matcher (new module next to `scan_files`), exposed as a PyO3 class:

- Built from workspace root, ignore sources, `.chignore` filename, config excludes, include patterns, `index_unknown_files`, and the workspace-root-only flag.
- Exposes `should_index(path)` and `matches(path, is_dir)`.
- Uses `ignore::gitignore` builders per repo root plus a repo-root detector shared by both modes.
- Follows the repo's Rust rules: no `unsafe`, no `.unwrap()` at the boundary, `py.allow_threads` with owned `String`s.
- `scan_files` is rebuilt on the same matcher, which eliminates the `HEAVY_DIRS` anchor workaround and the Python fallback.
- `RealtimePathFilter` becomes a thin wrapper over the matcher.

### Backend modes (`gitignore_backend`) — behavior must mimic today's Python

**`python` mode** (as `RepoAwareIgnoreEvaluator`): honors `.chignore`, per-repo nested `.gitignore`, and root-only gitignore for non-repo trees.

**`libgit2` mode** (as `RepoAwareLibgit2Evaluator`):
- Active only if the backend is `libgit2` **and** `gitignore` is in the sources.
- `config_exclude` (gitwildmatch; directories also tried with a trailing `/`) is applied first as a hard exclude.
- Then the nearest repo's git ignore rules: nested `.gitignore`, `.git/info/exclude`, `core.excludesFile`, negations. The git index is not consulted, so tracked-but-ignored files count as ignored.
- `.chignore` is **not** applied; paths outside a repo get **no** gitignore filtering; repos that cannot be opened get `config_exclude` only; errors fail open.

## Decisions

| Decision | Rationale |
|---|---|
| Emulate libgit2 mode with the `ignore` crate; **no `git2` dependency** | Keeps wheels lean and avoids a C dependency that clashes with the glibc 2.31 / musl constraints. `pygit2` is used only as a test oracle. |
| Keep `gitignore_backend` as a setting | It is user-visible; removing it would be a breaking change. |
| Cutover and deletion of old modules in the **same PR** | No intermediate release carrying both implementations. Shadow comparison is a development-time check only. |

## Risks

Gitignore semantics differ subtly between the `ignore` crate and the hand-written Python engine. Mitigation: run both implementations on real repos (nested `.gitignore`, negations, submodules) during development, log disagreements, and resolve each as either a Rust fix or a known Python bug.

## Plan

1. Rust matcher + Rust unit tests; rebuild `scan_files` on it.
2. Development-time shadow comparison (env flag) and disagreement report.
3. Shared parametrized contract matrix in `tests/contracts/` (anchored/unanchored, `**`, negation, dir-only, nested `.gitignore`, character classes, `?`, the anchor-pruning case), with `pygit2` as oracle for `libgit2` mode.
4. Cutover: point `indexing_coordinator`, `run.py`, `git_discovery`, `code_mapper` and realtime adapters at the matcher; delete `ignore_engine.py`, the fallback scanner and dead helpers; update `src/AGENTS.md` §4–5 and `CHANGELOG.md`.
5. Verification: `make rust-check`, `cargo test`, ruff, mypy, smoke tests, full suite, and a `should_index` burst benchmark (~100k events).

## Open questions

- Whether to keep a minimal shadow-comparison hook after merge (default: remove before merge).
