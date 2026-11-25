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

## Flow today vs. after (🐍 = Python, 🦀 = Rust)

**Today — two implementations**

```
 BATCH INDEXING                                REAL-TIME WATCHING
 🐍 run.py, IndexingCoordinator,               🐍 watchman / watchdog adapters
    code_mapper, git_discovery                          |
        |                                               v
        v                                     🐍 RealtimePathFilter (per event)
 🐍 file_patterns.py (~930 lines)                       |
   |-- fast path --> 🦀 scan_files                      |
   |    (ignore crate: extensions, names,               |
   |     skip_dirs, simple excludes; NO .gitignore)     |
   |-- slow path --> 🐍 os.walk fallback                |
   |    (anchor-pruning bug)                            |
   +--------> 🐍 ignore_engine.py (~840 lines) <--------+
              pathspec, repo-aware
                |-- python mode: .chignore + nested .gitignore
                '-- libgit2 mode via 🐍 pygit2
                         |
                         v
              include / skip decision
```

**After — one matcher**

```
 🐍 run.py, IndexingCoordinator,               🐍 watchman / watchdog adapters
    code_mapper, git_discovery                          |
        |                                     🐍 RealtimePathFilter (thin wrapper)
        v                                               |
 🦀 scan_files (rebuilt on matcher)                     |
        +-------------------+---------------------------+
                            v
          🦀 IgnoreMatcher (PyO3 class, `ignore` crate)
             should_index(path), matches(path, is_dir)
               |-- python mode: .chignore + nested .gitignore
               '-- libgit2-style mode (no git2 dependency)
                            v
                 include / skip decision (same for both paths)

 Deleted: 🐍 ignore_engine.py, 🐍 os.walk fallback, dead helpers
 Kept:    🐍 gitignore_backend setting
 Test-only: 🐍 pygit2 oracle, 🐍 backend-parametrized tests/ignore/ matrix + tests/contracts/ batch-vs-realtime test, 🦀 cargo tests
```

## Upholding existing contracts and tests

About 25 existing test files cover this area. **Rule: a test is removed only when its subject is removed.**

| Group | Files | Treatment |
|---|---|---|
| Behavior contracts | `tests/ignore/test_git_parity*.py`, `test_libgit2_backend_parity.py`, `test_repo_aware_engine.py`, `test_windows_normalization.py`; `tests/realtime/test_realtime_ignore_parity.py`, `test_filter_consistency_realtime_cleanup.py`, `test_realtime_unknown_extension_opt_out.py`; `tests/integration/test_discovery_*`, `test_root_file_discovery_defaults.py`; `tests/test_rust_scanner.py`, `tests/test_file_patterns_exclude.py` | Must pass on the Rust matcher. Only setup code (how the matcher is built) may change; expected include/skip results stay. |
| Internal helper tests | `test_prune_helpers.py`, `test_fnmatch_to_gitignore.py`, `test_file_patterns_wildcard_dirs.py`, `test_global_gitignore.py`, `test_detect_repo_roots_gitignore_prune.py`, `test_discovery_backend_gitignore_prune.py` | Port the behavior each protects into a matrix case, then delete the test together with its helper. Record the mapping (test → matrix case / Rust test) before deleting. |

Divergences found between Rust and Python are triaged one by one: a **Rust bug** is fixed; a **known Python bug** (e.g. anchor-pruning) becomes an explicit, documented exception with the corrected expectation and a CHANGELOG note. Nothing is dropped silently.

A cross-path test asserts `scan_files` and `should_index` agree on every matrix path.

## Test inventory (what exists today)

`tests/contracts/` already exists (~50 end-to-end pipeline contracts via `pipeline_harness.py`); none test ignore semantics directly. Ignore semantics are covered mostly in `tests/ignore/`, `tests/realtime/`, `tests/integration/` — **almost all on the Python engine only**.

- **Covered (Python only):** anchored/unanchored, `**`, negation, dir-only, nested `.gitignore`, nested repos, non-repo root-only overlay, Windows normalization, `index_unknown_files`, include patterns.
- **Missing:** character classes and `?`; a real `.chignore`; `.git/info/exclude`; real `core.excludesFile` end to end (only mocked helper tests); tracked-but-ignored under libgit2; a real submodule.
- **Thin/partial:** libgit2 backend has one test (`foo/`); config excludes tested as functions, not through the repo-aware engine; batch vs realtime compared for only one layout (`test_filter_consistency_realtime_cleanup.py`), and `test_realtime_ignore_parity.py` compares realtime to git, not to batch.
- **Fixtures:** no backend fixture exists; parity tests copy-paste `run_git` / `git_ignored` / `engine_ignored` helpers.
- **Helper tests → what must be preserved before deleting:** `test_fnmatch_to_gitignore.py` → config-exclude matrix cases; `test_prune_helpers.py` + `test_detect_repo_roots_gitignore_prune.py` → batch-scan cases incl. anchor-pruning; `test_global_gitignore.py` → end-to-end `core.excludesFile` case; `test_discovery_backend_gitignore_prune.py` → mostly internal (repo-root cache key), may be dropped; log-once tests in `test_realtime_ignore_parity.py` → **keep** (wrapper must still log errors once); fast-path-decline tests in `test_rust_scanner.py` → removed with the fallback.

## Plan (mergeable phases)

Main stays green after each phase; users see no change until Phase 4/5.

1. **Safety net (tests only, no Rust).** Extract the shared git-oracle helpers and add a `backend` fixture (python, libgit2; rust later) in `tests/ignore/`. Parametrize the existing parity tests over it so libgit2 gets the same cases. Add the missing cases above. Add a batch-vs-realtime comparison across all cases in `tests/contracts/`. Record the helper-test mapping. *Done when green on both existing backends, `pygit2` as oracle.*
2. **Rust matcher, unused.** `IgnoreMatcher` module + PyO3 class + Rust unit tests, thin Python wrapper matching the `_IgnoreMatcher` Protocol. Add `rust` to the backend fixture; known divergences are explicit xfails. Dead at runtime.
3. **Matrix parity.** Fix Rust bugs until the matrix passes; document Python-bug exceptions; add `scan_files` ↔ `should_index` consistency test; dev-only shadow comparison behind an env flag. *Done when no unexplained xfails.*
4. **Realtime on Rust.** `RealtimePathFilter` becomes a wrapper over the matcher (biggest speed win, guarded by the realtime parity tests).
5. **Batch on Rust.** Rebuild `scan_files` on the matcher; point `indexing_coordinator`, `run.py`, `git_discovery`, `code_mapper` at it. Compare index results on real repos.
6. **Delete old code.** Remove `ignore_engine.py`, the `os.walk` fallback, helpers and their tests, plus any escape hatch and shadow hook; update `src/AGENTS.md` §4–5 and `CHANGELOG.md`; run the full suite, `make rust-check`, `cargo test`, ruff, mypy, and the ~100k-event benchmark.

**Release strategy (decision pending):** *Option A (suggested)* — merge phases 1–3 early (tests/dead code only), then phases 4–6 as one PR or stacked PRs released together, so no release carries both implementations (matches the "no intermediate release" decision). *Option B* — ship 4–5 with a one-release config escape hatch, remove in 6; easier rollback, but two implementations coexist for a while.

## Open questions

- Whether to keep a minimal shadow-comparison hook after merge (default: remove before merge).
- For known Python bugs, adopt the corrected Rust behavior (design default) or match Python exactly for now? Decide case by case.
- Release strategy: Option A (early dead-code phases, one switchover release) vs Option B (escape hatch for one release).
