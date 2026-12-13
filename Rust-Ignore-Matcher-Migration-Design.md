# Rust Ignore-Matcher Migration — Design (ALGINF-5737)

Status: **In progress** — Phases 1–4 implemented (Phase 1: PR [#583](https://github.com/chunkhound/chunkhound/pull/583); Phase 2: PR [#603](https://github.com/chunkhound/chunkhound/pull/603); Phase 3: PR [#646](https://github.com/chunkhound/chunkhound/pull/646); Phase 4: PR [#647](https://github.com/chunkhound/chunkhound/pull/647))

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

*(Baseline above is pre-Phase-1. See Phase 1 results below for current state.)*

## Phase 1 results (tests only, zero production code changes)

PR [#583](https://github.com/chunkhound/chunkhound/pull/583), branch `phase1-ignore-contracts`. 80 passed, 3 skipped, 12 xfailed, 0 failed. Skips are environment preconditions only (git missing, `pygit2` missing, Windows-only test on non-Windows) — never a silenced disagreement. Every xfail is `strict=True, raises=AssertionError` with a factual reason and code pointer, so a setup bug can't masquerade as an expected failure.

**12 xfail items / 8 root causes** (documented disagreements, not bugs introduced by this PR):
1. libgit2 doesn't honor a `!keep.log` re-include after a nested `.gitignore` exclude.
2. Global `scratch/` pattern flattened to `**/scratch/` misses nested files in batch (`indexing_coordinator.py`, `file_patterns.py`).
3. Python realtime has no `core.excludesFile` source; libgit2 does.
4. Design doc says python mode honors `.chignore`; the code removed that source (`ignore_engine.py:135`) — doc/code gap, corrected below.
5. Git-repo batch ignores user `exclude_patterns` (`indexing_coordinator.py` ~L3177), both backends — **flagged as a real bug, not fixed in Phase 1.**
6. Submodule: parent `*.txt` rule not applied inside a nested repo root, both backends; git disagrees.
7. libgit2 reports a submodule's inner directory as ignored; git doesn't.
8. Python realtime admits files excluded via `.git/info/exclude`; batch (via `git ls-files`) excludes them.

**Doc correction:** the Backend modes section above says python mode "honors `.chignore`" — that's no longer true; the code path for it was removed. Tests assert current code behavior (not honored) and record the doc/code gap as xfail item 4.

**Two production bugs found and flagged, not fixed in this phase (future follow-up):**
- `RepoAwareLibgit2Evaluator`'s docstring (`ignore_engine.py:693`) claims a python fallback when the libgit2 repo fails to open; none exists — confirmed by forcing the failure (silently admits everything instead of falling back).
- `_discover_files_via_git` (`indexing_coordinator.py` ~L3177) drops the caller's `exclude_patterns` for git-backed batch discovery, using only config defaults.

Reviewed twice (independent read-only reviewers); round 2 verdict: **SOUND**.

## Phase 2 results (Rust matcher added, dead at runtime)

PR [#603](https://github.com/chunkhound/chunkhound/pull/603), branch `phase2-rust-ignore-main` (merged to `main` 2026-12-06). Adds the native matcher and wires it into the test matrix only — **nothing in production imports it**.

- Native `IgnoreMatcher` under `src/ignore_matcher/` (`matcher.rs`, `mod.rs`, `py.rs`) with a PyO3 class, exposing the same surface as the design: `should_index(path)` and `matches(path, is_dir)`, returning `MatchInfo | None`. It copies both Python modes: `python` semantics (nested `.gitignore`, root-only gitignore for non-repo trees; `.chignore` is **not** applied in any mode — see the Phase 1 doc correction) and `libgit2` semantics (config excludes first, nearest-repo rules, `.git/info/exclude`, `core.excludesFile`; no `.chignore`; fail open outside repos).
- Thin Python wrapper `chunkhound/utils/rust_ignore_matcher.py` matching the `_IgnoreMatcher` Protocol, returning the same `MatchInfo | None` shape as the Python engine.
- Two test backends, `rust` (python semantics) and `rust-libgit2` (libgit2 semantics), join the shared matrix in `tests/ignore/_backends.py`. Batch and realtime pipeline tests skip Rust values only when listed in `RUST_PIPELINE_SKIP_TESTS`; any other Rust value reaching a pipeline fails loudly.
- Wheel smoke test asserts the new `IgnoreMatcher` export.
- Decision reaffirmed: match Python behaviour wherever possible; divergences from git are kept only where Python is clearly buggy.

**Verification:** `DUCKDB_DOWNLOAD_LIB=1 cargo test` → 162 passed; `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` clean; `pytest tests/ignore tests/contracts tests/realtime/test_realtime_ignore_parity.py tests/test_smoke.py` → 385 passed, 32 skipped, 16 xfailed; `ruff check` and `mypy` clean on touched files.

**Not in this PR:** realtime and batch are not switched to Rust; `scan_files` is not rebuilt on the matcher; Windows and macOS are not verified locally.

## Phase 3 results (matrix parity, tests and a dev-only hook)

PR [#646](https://github.com/chunkhound/chunkhound/pull/646), branch `phase3-ignore-parity` (merged to `main` 2026-12-13). Nothing in production changes: the native matcher stays unused at runtime.

- **No Rust bug remained to fix.** With xfails ignored (`--runxfail`), the 12 remaining failures in `tests/ignore` are all Python-engine or pipeline bugs; the Rust matcher matches `git check-ignore` on every one. The matrix is at parity, so "fix Rust bugs until the matrix passes" had no work left at the matcher level.
- **Cross-path consistency test** — `tests/ignore/test_cross_path_consistency.py` asserts the native `scan_files` walker and the matcher's `should_index` agree on every matrix layout, and that the matcher's two entry points (`should_index`, `matches`) never contradict each other. The two layouts where `scan_files` cannot yet agree (it is not rebuilt on the matcher until Phase 5) are strict, named xfails: `.git/info/exclude` in libgit2 mode and the non-repo root-only overlay in python mode.
- **Dev-only shadow comparison** — `chunkhound/utils/ignore_shadow.py`. `compare_tree()` runs the Python engine and the native matcher over the same tree and reports every disagreement. Gated on `CHUNKHOUND_IGNORE_SHADOW`, and the gate is enforced (`compare_tree` raises while the flag is off). Nothing in production imports it; removed with the Python engine in Phase 6.
- **Documented exceptions** — the divergences where the Python engine is wrong are listed in `tests/ignore/_git_oracle.py`, each with the xfail that records it, with a CHANGELOG *Known Issues* note. `.chignore` is separated out as an **open design question**: the native matcher ignores it too, and git has no `.chignore` concept, so it is not a Python-engine bug and removing the Python engine would not fix it.

**Verification:** `pytest tests/ignore` → 119 passed, 14 skipped, 14 xfailed, 0 failed; `tests/test_smoke.py` → 14 passed; `ruff check`, `ruff format --check` and `mypy` clean on touched files. `cargo test` was not run (no Rust toolchain in the reviewing environment); `matcher.rs` is unchanged.

**Not in this PR:** realtime and batch are still not switched to Rust; `scan_files` is not rebuilt on the matcher.

**Done criterion:** *no unexplained xfails* — every remaining xfail names its concrete difference and the phase that closes it.

## Phase 4 results (realtime path wired onto the matcher)

PR [#647](https://github.com/chunkhound/chunkhound/pull/647), branch `phase4-realtime-rust-ignore` (merged to `main` 2026-12-13, `a5e8ffe`). The realtime path now builds the shared native `IgnoreMatcher` when a native backend is configured. Both the realtime path and the batch walk build their engine through `build_repo_aware_ignore_engine`, so one dispatch point covers both.

- **Factory dispatch.** `build_repo_aware_ignore_engine` returns the native `RustIgnoreMatcher` for the native backend names via `native_backend_mode()` (`rust` → python mode, `rust-libgit2` → libgit2 mode). `RealtimePathFilter` already built its engine through this factory, so its `should_index` runs on the matcher for those backends with **no change to the filter itself**.
- **No user-visible change.** The production names `python` / `libgit2` still build the Python engine in this phase, so the realtime switch stays inert in a released build until Phases 5–6 (batch/`scan_files` rebuild and engine deletion) land together — keeping the release rule that no release carries both implementations.
- `tests/ignore/_backends.py`: `RUST_PIPELINE_SKIP_TESTS` now lists only the batch-pipeline tests whose discovery output Phase 5 changes; the pure-realtime `test_realtime_admission_of_core_excludes_files_per_backend` runs on the native backends. `tests/ignore/_git_oracle.build_backend_engine` builds every backend through the production factory, so the matrix exercises the dispatch.
- New `tests/realtime/test_realtime_rust_matcher_wiring.py`: asserts the factory and `RealtimePathFilter` select the native matcher for the native backends (and the Python engine for the production names), and that realtime admission on the native backends agrees with the Python engine and with `git check-ignore`.

**Verification:** `pytest tests/ignore tests/realtime tests/contracts/test_ignore_batch_realtime_consistency.py` → 254 passed, 60 skipped, 19 xfailed, 0 failed; `ruff check` clean on touched files; `mypy` introduces no new errors. CI: 25 checks passed, 2 skipped, 0 failed. **No Rust change** — `matcher.rs` and the built extension are untouched, so no rebuild was needed.

**Not in this PR:** realtime and batch are still not the default engine (that is the Phase 5–6 switchover); `scan_files` is not rebuilt on the matcher.

## Plan (mergeable phases)

Main stays green after each phase; users see no change until the Phase 5–6 switchover flips the default engine.

1. **Safety net (tests only, no Rust).** ✅ **Implemented** — PR [#583](https://github.com/chunkhound/chunkhound/pull/583), branch `phase1-ignore-contracts` (merged to `main` 2026-11-30). Extracted shared git-oracle helpers and added a `backend` fixture (python, libgit2; `rust` hook ready for Phase 2) in `tests/ignore/`. Parametrized the existing parity tests over it. Added the missing cases (character classes, `?`, `.git/info/exclude`, `.chignore`, tracked-but-ignored, config excludes, submodule, `core.excludesFile`, user-exclude subtrees). Added `tests/contracts/test_ignore_batch_realtime_consistency.py` for batch-vs-realtime agreement. Recorded the helper-test mapping in `tests/ignore/_git_oracle.py`'s header; no old helper tests deleted yet. Zero production code changed. Result: 80 passed, 3 skipped (git/pygit2/Windows-only preconditions), 12 `xfail(strict=True, raises=AssertionError)` — each names a real, documented disagreement and its code location (see below), not a silenced failure. Two independent read-only reviews done; second round verdict **SOUND**.
2. **Rust matcher, unused.** ✅ **Implemented** — PR [#603](https://github.com/chunkhound/chunkhound/pull/603), branch `phase2-rust-ignore-main` (merged to `main` 2026-12-06). `IgnoreMatcher` module + PyO3 class + Rust unit tests, thin Python wrapper matching the `_IgnoreMatcher` Protocol. Added `rust` and `rust-libgit2` to the backend fixture; known divergences are explicit xfails. Dead at runtime. See Phase 2 results above.
3. **Matrix parity.** ✅ **Implemented** — PR [#646](https://github.com/chunkhound/chunkhound/pull/646), branch `phase3-ignore-parity` (merged to `main` 2026-12-13). The matrix was already at parity (no Rust-matcher-level failures), so this phase added the `scan_files` ↔ `should_index` cross-path test, the dev-only shadow comparison behind `CHUNKHOUND_IGNORE_SHADOW`, and documented the remaining Python-bug exceptions (with `.chignore` recorded as an open design question, not a bug). *Done when no unexplained xfails* — now holds. See Phase 3 results above.
4. **Realtime on Rust.** ✅ **Implemented** — PR [#647](https://github.com/chunkhound/chunkhound/pull/647), branch `phase4-realtime-rust-ignore` (merged to `main` 2026-12-13). `RealtimePathFilter` now builds the native matcher (through `build_repo_aware_ignore_engine`) when a native backend is configured — the biggest speed win, guarded by the realtime parity tests. The default `python` / `libgit2` stay on the Python engine until the Phase 5–6 switchover, so a released build still carries one implementation. See Phase 4 results above.
5. **Batch on Rust.** Rebuild `scan_files` on the matcher; point `indexing_coordinator`, `run.py`, `git_discovery`, `code_mapper` at it. Compare index results on real repos.
6. **Delete old code.** Remove `ignore_engine.py`, the `os.walk` fallback, helpers and their tests, plus any escape hatch and shadow hook; update `src/AGENTS.md` §4–5 and `CHANGELOG.md`; run the full suite, `make rust-check`, `cargo test`, ruff, mypy, and the ~100k-event benchmark.

**Release strategy (decided: Option A):** phases 1–3 merged early (tests and dead code only, no user-visible change). Phase 4 (PR [#647](https://github.com/chunkhound/chunkhound/pull/647)) is merged too; because it keeps the default engine on Python, a released build still carries only one implementation. Phases 5–6 (batch switch and deletion) land as one PR or stacked PRs released together, so no release carries both implementations. No config escape hatch; the shadow-comparison hook is dev-only and removed with the Python engine in Phase 6. Option B (one-release escape hatch) was considered and rejected: it keeps two implementations alive and able to disagree.

## Open questions

- Whether to keep a minimal shadow-comparison hook after merge (default: remove before merge).
- For known Python bugs, adopt the corrected Rust behavior (design default) or match Python exactly for now? Decide case by case.
