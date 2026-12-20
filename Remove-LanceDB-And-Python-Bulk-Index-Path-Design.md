# Remove LanceDB and the Python Bulk-Index Path — Design

**Status:** Approved — Phase A and Phase B implemented; Phase C not started | **Date:** 2026-12-17 | **Supersedes:** Python Bulk-Index Path Reduction — Design (page removed)

Deletes the LanceDB connector outright (no migration, no backward compatibility), then teaches the Rust pipeline to index any DuckDB filename, then deletes the Python bulk-index path entirely. Follow-up to [Unified Rust + PyO3 Indexing Pipeline Design](Unified-Rust-PyO3-Indexing-Pipeline-Design), whose rollout section lists "remove the feature flag — Rust pipeline is the only path" as its final step.

---

## Table of Contents

1. [Why](#why)
2. [Current state](#current-state)
3. [Goals](#goals)
4. [Non-goals](#non-goals)
5. [The phases at a glance](#the-phases-at-a-glance)
6. [Phase A — Remove LanceDB](#phase-a--remove-lancedb)
7. [Phase B — Rust accepts any DuckDB filename](#phase-b--rust-accepts-any-duckdb-filename)
8. [Phase C — Delete the Python bulk-index path](#phase-c--delete-the-python-bulk-index-path)
9. [Phase D — Rust single-file entry (separate development)](#phase-d--rust-single-file-entry-separate-development)
10. [Flow today vs. after](#flow-today-vs-after)
11. [Decisions](#decisions)
12. [Risks](#risks)
13. [Breaking changes](#breaking-changes)
14. [Test inventory](#test-inventory)
15. [Phase A verification gaps](#phase-a-verification-gaps)
16. [Open questions](#open-questions)

---

## Why

The original goal was to remove the Python indexing flow completely. That was blocked: the Python bulk path was the only implementation for two live configurations — LanceDB, and any DuckDB database not named `chunks.db` (the Rust pipeline computed its target as `db_path.join("chunks.db")`, and the lease model fixed the filename per backend).

The maintainer then decided **LanceDB is not needed at all**: it was marked *"Experimental — not recommended for production use, for evaluation only"*, and it should be removed rather than ported. Combined with teaching Rust to accept any DuckDB filename, that removes the last justification for the Python bulk path.

Two things follow, and they are the point of this document:

- `supports_rust_pipeline` collapses to a **constant**. `LanceDBProvider` is the only class returning `False`.
- The Python bulk path stops having any reason to exist, so it is **deleted**, not refactored.

> **This cancels the previous plan.** That design *reduced* the Python bulk path (rewiring `batch_processor` onto `parse_batch_callback`) so it could keep serving LanceDB. With LanceDB gone and Phase B landing, that refactoring would rewrite code that Phases A–C delete outright — ~80 lines written to be thrown away, plus a full rewrite of five test files. It is dropped.

## Current state

The switch point is `IndexingCoordinator.resolve_rust_pipeline_decision()`, three conditions:

1. `CHUNKHOUND_USE_RUST` (`utils/rust_pipeline_flag.py`, default on)
2. `provider.supports_rust_pipeline` — `True` only on `DuckDBProvider`
3. `db_path` basename is exactly `chunks.db`

Two Python write paths exist, and only one is behind those conditions:

- **Bulk** — the `else:` branch of `process_directory()` → `_process_files_in_batches` → `services/batch_processor.py` → `_store_parsed_results`.
- **Per-file** — `IndexingCoordinator.process_file()`, used unconditionally by realtime (`services/realtime/pipeline.py:1712`).

The Rust pipeline runs only for DuckDB files named `chunks.db`; everything else falls to the Python bulk path.

## Goals

- **Delete LanceDB completely** — provider, config surface, CLI selector, dependencies, tests, docs.
- **One bulk-index implementation.** `process_directory` becomes Rust-only.
- **Retire `CHUNKHOUND_USE_RUST`**, `supports_rust_pipeline`, and the `chunks.db` capability predicate. No user knob, no capability probing, no fallback branch.
- **No behavior change for DuckDB users** other than LanceDB's removal and the flag's retirement.

## Non-goals

- **No migration path or backward compatibility for LanceDB.** The index is derived data — nothing in it is unique — so the only cost of a fresh start is re-doing parse and embedding work. A hard error plus a CHANGELOG note is the whole story; no converter, no `--from lancedb`, no optional extra kept for reading old indexes.
- **Realtime stays on Python in this document.** `process_file` is the last Python writer; moving it is Phase D, a separate development.
- No new database backend.

## The phases at a glance

| Phase | Change | Deleted | Added | Modified | Status |
|---|---|---|---|---|---|
| **A** | Remove LanceDB | ~5,735 | 0 | ~170 | ✅ Done |
| **B** | Rust accepts any DuckDB filename | ~5 | ~5 | ~35 | ✅ Done |
| **C** | Delete the Python bulk-index path | ~1,329 | ~40 | ~60 | ⬜ Not started |
| **A+B+C** | | **~7,064** | **~40** | **~265** | |
| **D** | Real-time single-file Rust entry (separate dev) | ~535 | ~1 file | open | ⬜ Not started |

Order is **A → B → C**. A first is deliberate: it removes the only provider returning `supports_rust_pipeline == False`, so Phase C never has to reason about capability at all — and it shrinks the tree C has to touch.

## Phase A — Remove LanceDB

### Files removed outright

| Item | Lines |
|---|---|
| `chunkhound/providers/database/lancedb_provider.py` | 2,645 |
| 14 test files (`tests/integration/test_lancedb_*`, `test_code_mapper_lancedb_scope`, `test_rust_pipeline_lancedb_fallback`; `tests/unit/test_lancedb_*`) | 2,670 |
| `operations/experiments/lancedb_concurrency_probe.py` | 420 |

### Coupling to unwind

Only **11 production files** reference LanceDB outside the provider (37 lines). An earlier scan reporting 29 files was wrong — `lance` matched `balanced`.

- `core/config/database_config.py` — `lancedb_index_type`, `lancedb_optimize_fragment_threshold`, the `.lancedb` path-layout branch (lines 192-198, unreachable once `provider` can only be `duckdb`), the `--database-provider` argument (line 221) and its override (302-303)
- `registry/__init__.py:540-541` — provider factory branch
- `database_factory.py:70-77` — `.lancedb` suffix detection
- `mcp_server/common.py:416` — `--database-provider` argument
- `core/config/config.py:875-880` — the "MCP requires duckdb" validation error becomes unreachable
- `api/cli/utils/database.py:29` — `config.database.provider == "duckdb"` guard
- `interfaces/database_provider.py` + `providers/database/duckdb_provider.py:361` — the `supports_embedding_sql_queries` seam, which existed only to give LanceDB a non-SQL path; with one backend both implementations return `True`. **It stays in Phase A** (see *Carried gaps*): collapsing it means rewriting `services/embedding_service.py:812,964` and belongs with Phase D, not with removing LanceDB.
- `database.py`, `providers/database/serial_database_provider.py`, `serial_executor.py`, `services/directory_indexing_service.py`, `services/indexing_coordinator.py` — comments and docstrings only (prose, no logic)

`SerialDatabaseProvider` (918 lines) **stays**: it is `DuckDBProvider`'s base class, not a LanceDB artifact (`class DuckDBProvider(SerialDatabaseProvider)`).

### The unsupported-database guard

Anything that is not the one supported backend must fail loudly. Three input channels reach the same message, produced by one helper so the wording cannot drift:

| Channel | Where it is caught | Today |
|---|---|---|
| `provider` in `.chunkhound.json`, or `CHUNKHOUND_DATABASE__PROVIDER` | `DatabaseConfig.validate_provider` (`database_config.py:129-135`) | accepts `duckdb` and `lancedb` |
| `--database-provider` (registered twice: `database_config.py:221`, `mcp_server/common.py:416`) | same validator, via the override at `database_config.py:302-303` | argparse rejects unknown values via `choices` |
| `--db` pointing at a LanceDB path, or a project that already has one | `get_db_path()` (`database_config.py:192-198`), `database_factory._db_root_path_for_config` | derives a `.lancedb` path |

The message:

```
Unsupported database provider 'lancedb'.
ChunkHound supports only DuckDB. LanceDB support was removed.
Delete the existing .lancedb index directory and re-index with DuckDB.
```

Two design consequences:

- **`provider` stays in the schema as a plain `str` with a validator**, not `Literal["duckdb"]`. A literal would surface pydantic's own wording (`Input should be 'duckdb'`) instead of the message above.
- **The `--database-provider` flag stays registered but loses `choices`**, in both registration sites. That is what lets the value reach our validator instead of dying in argparse as `invalid choice`, so a stale script gets the same explanation as a stale config file.

**The third channel is the one that matters most.** A project previously indexed with LanceDB has `path/lancedb.lancedb/` on disk and no `chunks.db`. `get_db_path()` for DuckDB would resolve to `path/chunks.db`, find nothing, and cheerfully create a brand-new empty index — the user sees empty search results and no error. So `get_db_path()` must detect a sibling `*.lancedb` directory next to the resolved path and raise the same message. That is a guardrail, not backward compatibility: nothing old keeps working, the failure is just legible.

### Dependencies

Four direct dependencies exist only for LanceDB — verified by import search across `chunkhound/`, `scripts/`, `tests/`, and `operations/` (the `operations/` scan was missing from the first pass; see *Phase A verification gaps*):

| Dependency | Only consumer |
|---|---|
| `lancedb>=0.25.3` | `lancedb_provider.py` |
| `pylance>=0.31.0` | (nothing imports it directly — pulled in by `lancedb`) |
| `pyarrow>=23.0.0,<24.0.0` | `lancedb_provider.py` (`import pyarrow as pa`, `pyarrow.compute`), one LanceDB test, the probe script |
| `pandas>=2.3.0` | `lancedb_provider.py` (`import pandas as pd`, `.to_pandas()`) — **but it is not LanceDB-only**; DuckDB's Python client also binds embedding vectors through it at runtime (see below) |

`lancedb`, `pylance`, and `pyarrow` are removed from `pyproject.toml`, the hand-maintained `requirements.txt`, and `uv.lock`. **`pandas` stays.** Decided: drop the three outright, do not keep any as an optional extra; keep `pandas`.

> **Correction (PR #677 CI).** The import search missed a *runtime* dependency: with `pandas` absent, `insert_embeddings_batch` wedges — a native access violation on Windows, a 30s serial-executor timeout on Linux/macOS — and `tests/test_e2e_chunk_size_constraints.py` fails or hangs. The first cut of Phase A removed `pandas` and broke 5 CI shards; the fix re-adds `pandas` and keeps only `pyarrow`/`pylance`/`lancedb` removed. The e2e file is the regression guard.

**The Windows workaround dies with the pin.** The `pyarrow<24.0.0` pin and its comment exist solely because importing `pyarrow.dataset` through lancedb crashes on Windows CI; the comment cites `win-3.14-CI.txt`, which is not in the repository (already a dangling reference). Nothing in `.github/`, the `Makefile`, or `scripts/` pins or installs these packages, so removing them retires the workaround outright.

**`numpy` stays** — `providers/database/duckdb/connection_manager.py:17-23` preloads `numpy.core.multiarray` as a DuckDB workaround, and `api/cli/commands/{daemon,mcp}.py` import-guard it. Do not sweep it up with the LanceDB dependencies.

### Docs

`configuration.template.md` drops the LanceDB section, the provider-table row (`| lancedb | Experimental |`), and the `CHUNKHOUND_DATABASE__PROVIDER` value list; the architecture page drops its LanceDB references; CHANGELOG records the removal.

## Phase B — Rust accepts any DuckDB filename

Rust's internals are **already filename-agnostic**: `PipelineConfig.db_path` is consumed as a full path by `db/duckdb_backend/compaction.rs` (`.compact`, `.old`, `.swap_intent`, `Connection::open`), and Rust's own tests already use `t.duckdb` and `test.db`. Only three places assume the canonical name:

1. `src/pipeline/pipeline.rs:153-159` — `self.config.db_path.join("chunks.db")` (treats the value as a directory)
2. `src/database_coordination/lease.rs:215` — `acquire_exclusive` requires the leaf name to equal `backend.filename()`
3. `src/database_coordination/install.rs:75` — the same check on the install candidate

`acquire_shared` (what `pipeline.rs` uses) does **not** check the leaf name, so only the exclusive/install path is affected. The change: stop joining, relax the DuckDB leaf check to "a file" (the existing `validate_shape` already enforces file-vs-dir per backend), and have `pipeline_bridge.run_rust_pipeline` pass the DB **file** path instead of its parent.

This is a small diff with real risk: it touches lease identity, which also covers compaction swap, ownership and crash recovery. Gate it on `make rust-check` and `cargo test`.

**The Rust and Python halves are one atomic change.** Today `run_rust_pipeline` is handed the *parent directory* (`rust_pipeline_runner.py:328` does `Path(str(db.db_path)).parent`) and Rust appends `chunks.db`. Dropping the `join` without simultaneously handing Rust the file path would make it open a directory as a database file and break the default layout. Both sides land in the same commit, verified by a contract test asserting `process_result["pipeline"] == "rust"` for `--db foo.duckdb`. The relaxation is scoped by a new `Backend::accepts_leaf`: DuckDB accepts any file leaf; the LanceDB directory rule (dead after Phase A, see *Carried gaps*) is left untouched.

## Phase C — Delete the Python bulk-index path

**Decision (recorded):** `:memory:` databases are rejected in the Rust-only bulk path. The Rust pipeline opens its own DuckDB connection and cannot share an in-memory database. `:memory:` is not user-reachable — `Config.model_post_init` resolves `database.path` (`config.py:632`), so `--db :memory:`, `CHUNKHOUND_DATABASE__PATH=:memory:` and JSON `"path": ":memory:"` all become literal `<cwd>/:memory:` paths (the CLI raises `WinError 123` on Windows). Only tests construct `DuckDBProvider(":memory:")` directly; those migrate to a `tmp_path` file DB.

### Deleted

| Item | Location | Lines |
|---|---|---|
| `services/batch_processor.py` (net of the moved dataclass) | whole file | 398 |
| `_process_files_in_batches` | `indexing_coordinator.py:671-864` | 194 |
| Python change-detection block | `indexing_coordinator.py:1385-1574` — the Rust differ owns this | 190 |
| Python `else:` branch of `process_directory` | `:1771-1822` | 52 |
| `_cleanup_orphaned_files` + `_build_cleanup_path_filter` + `_classify_cleanup_candidate` | `:3399-3629` | 230 |
| `_drop_hnsw_indexes` / `_ensure_hnsw_indexes` | `directory_indexing_service.py:198-256` | 62 |
| `SerialDatabaseProvider.process_directory` + `DatabaseProvider` stub | `serial_database_provider.py:692-796`, `database_provider.py:583-598` | 121 |
| `utils/rust_pipeline_flag.py` (42) + `uses_rust_pipeline` predicate + `supports_rust_pipeline` seam | | 82 |

### Added

- `services/parsed_file_result.py` (~15) — `ParsedFileResult` moves out of `batch_processor.py`; `_store_parsed_results` keeps its contract for the realtime writer.
- `parse_pool_config_from_config()` in `pipeline_bridge` — the single reader of the indexing knobs (`per_file_timeout_seconds`, `per_file_timeout_min_size_kb`, `detect_embedded_sql`, `config_file_size_threshold_kb`, `index_unknown_files`, pool size) shared by `run_rust_pipeline` and the realtime writer, so the two cannot drift.
- `IndexingCoordinator._parse_files()` / `_build_parsed_file_result()` (~45) so `process_file` parses through `pipeline_bridge._parse_one_file` — the primitive the Rust parse thread uses.

### Ordering and the one parity trap

Realtime must move onto the shared parser **before** `batch_processor` is deleted; otherwise there is a commit in which `process_file`'s parse implementation no longer exists.

Moving it changes the timeout wording. `_parse_one_file` reports `parse timed out after {N}s`, but the Python path's classifier and the CLI's timeout-exclusion prompt key on the `timeout` token, and the DB stores it as `skip_reason`. The adapter must remap it to `status="skipped"`, `error="timeout"`, or realtime timeouts silently become parse errors. Skip rows must also carry the **detected** language, since `parse_file_callback` returns an empty language string for `large_config_file` while the old bulk path recorded the detected one.

### What survives, and why

`process_directory` becomes Rust-only, but the **per-file** writer stays for realtime: `process_file`, `_store_parsed_results`, `_plan_chunk_changes`, `_validate_chunk_sizes`, `ChunkCacheService`, `generate_missing_embeddings` (also serves `--no-embeddings` recovery, MCP `check_missing_embeddings`, and the post-Rust embed-retry contract).

`_check_disk_usage_limit` and `_calculate_directory_size_mb` stay (the Rust branch pre-checks them). The post-Rust embedding-retry gate stays too — it keys off `result["pipeline"] == "rust"` and `rust_had_errors`, which is about error recovery, not about a Python fallback.

## Phase D — Rust single-file entry (separate development)

Deferred by decision. Once Rust can index a single file, realtime leaves Python and these die too: `process_file` (147), `_store_parsed_results` (182), `_plan_chunk_changes` (27), `_validate_chunk_sizes` (65), `chunk_cache_service.py` (89), and the ~25-line parse adapter — **~535 more lines**. Its open design question is the one this document deliberately avoids: per-file database ownership (today a Rust run releases and reacquires the connection, which is fine once per directory and questionable once per file event).

## Flow today vs. after

Legend: 🐍 = Python, 🦀 = Rust

**Today**

```
chunkhound index / MCP startup scan
  └─ DirectoryIndexingService.process_directory
       └─ IndexingCoordinator.process_directory
            ├─ discovery 🦀 scan_files (always)
            ├─ resolve_rust_pipeline_decision: env AND provider AND chunks.db
            ├─ 🦀 Rust branch ── run_rust_indexing_phase
            └─ 🐍 Python branch ── _process_files_in_batches
                  └─ batch_processor.process_file_batch   ← duplicate parse impl
```

**After A+B+C**

```
chunkhound index / MCP startup scan
  └─ DirectoryIndexingService.process_directory
       └─ IndexingCoordinator.process_directory
            ├─ discovery 🦀 scan_files (always)
            ├─ 🦀 run_rust_indexing_phase   (unconditional — no predicate left)
            │     └─ IndexingPipeline.run → 🐍 parse_file_callback (pooled)
            │                              🐍 embed_batch_callback
            │                              🦀 diff / write / compact / HNSW
            │                              (any DuckDB filename)

Realtime (unchanged until Phase D):
  🐍 IndexingCoordinator.process_file → single-file parse adapter → store
```

## Decisions

| Decision | Rationale |
|---|---|
| Remove LanceDB rather than port it to Rust | Documented as experimental/evaluation-only; porting would add arrow/datafusion/tokio and a two-writer format-compatibility risk |
| No migration path, no backward compatibility | The index is derived data; only re-embedding cost is lost, and the feature was never recommended for production |
| Delete the Python bulk path instead of reducing it | With LanceDB gone and Phase B landed, it has no remaining consumer — the previous "reduce" plan refactored code it would then delete |
| A before B before C | A removes the only `supports_rust_pipeline == False` provider, so C needs no capability reasoning and touches a smaller tree |
| Keep `SerialDatabaseProvider` | It is `DuckDBProvider`'s base class; removing LanceDB removes one subclass, not the ABC |
| Keep `DatabaseConfig.provider` as a validated `str`, not `Literal["duckdb"]` | Pydantic ignores unknown keys, so *deleting* the field would silently accept a stale `"provider": "lancedb"`. A literal would reject it with pydantic's wording; a validator gives the explicit "unsupported database provider" message. Guardrail, not backward compatibility |
| Keep `--database-provider` registered, drop its `choices` | A stale `--database-provider lancedb` must reach our validator and get the same explanation as a stale config file, instead of dying in argparse as `invalid choice` |
| Drop `pyarrow`, `pylance` and `lancedb`; **keep `pandas`** | `lancedb`/`pylance`/`pyarrow` are LanceDB-only (the `pyarrow<24` Windows pin exists only to keep lancedb importable); `pandas` is a DuckDB runtime dependency for binding embedding vectors |
| Phase D (realtime) separate | Its blocker is per-file DB ownership, an open design question unrelated to A–C |
| Reject `:memory:` in the Rust-only bulk path; migrate tests to a file DB | The Rust pipeline opens its own connection and cannot share an in-memory DB. `:memory:` is not user-reachable (`config.py:632` resolves the configured path), so only programmatic test construction reaches it — no user-facing behavior changes |

## Risks

- **Hidden LanceDB prose.** 5 of the 11 coupling files reference LanceDB only in comments/docstrings, which is harmless but will read as stale. Mitigation: sweep them in Phase A rather than leaving "for backends without SQL (e.g. LanceDB)" comments behind.
- **Lease identity (Phase B).** Relaxing the leaf-name check touches the same machinery as compaction swap and crash recovery. Mitigation: `cargo test` + `make rust-check`, and keep the `validate_shape` file-vs-dir check intact.
- **Realtime regression (Phase C).** `process_file` must keep working after `batch_processor` disappears. Mitigation: it moves onto `parse_file_callback`, whose skip tokens already match `batch_processor`'s; the four tokens (`Unknown file type`, `binary_file`, `large_config_file`, `timeout`) need an explicit contract test, with `timeout` the sharp one — `_parse_one_file` emits `parse timed out after {N}s` while the Python path classifies `"timeout"`.
- **Dependency removal fallout.** *Materialized.* Removing `pandas` broke the DuckDB embedding-insert path (5 CI shards on PR #677); it is kept. Removing `pyarrow` is safe (the e2e suite passes with `pandas` alone). Mitigation: run `tests/test_e2e_chunk_size_constraints.py` after any dependency change.

## Breaking changes

- **Major version, 7.0.0.** The LanceDB removal plus the dependency drop and the retired feature flag make this a breaking release.
- **LanceDB is gone.** `lancedb_index_type` and `lancedb_optimize_fragment_threshold` are removed. Any non-`duckdb` provider — from config, environment, CLI, or a `--db` path/`.lancedb` directory — raises the single "unsupported database provider" error described above. Existing `.lancedb` directories are orphaned and must be deleted; the CHANGELOG states that plainly, including the re-embedding cost.
- **`lancedb`, `pylance`, `pyarrow` disappear from the install.** The Windows `pyarrow<24` pin and its `win-3.14-CI.txt` reference go with them. `pandas` stays (DuckDB runtime dependency).
- **`CHUNKHOUND_USE_RUST` stops being honoured** (documented only in `CHANGELOG.md`; no CLI flag, no site docs).
- Doc updates: `src/AGENTS.md` §"Feature flag & fallback layers" (L96-112) replaces the flag paragraph with "Rust is the only bulk-index path"; `scripts/bench_pipeline.py` loses its `--python-only` / `_BACKENDS` switch.

## Test inventory

**Deleted with Phase A:** the 15 LanceDB test files.

**Deleted with Phase C:** `tests/unit/test_rust_pipeline_flag.py`; the two env-restore tests in `tests/contracts/test_harness_self_consistent.py`; the env save/restore in `tests/contracts/pipeline_harness.py`.

**Edited (drop `monkeypatch.setenv("CHUNKHOUND_USE_RUST", ...)`, assertions unchanged):** `tests/cli/test_retired_mp_setting.py`, `tests/contracts/{pipeline_harness,test_harness_self_consistent,test_orphan_cleanup_rust_parity,test_parse_pool_broken_worker,test_reopen_after_close,test_rust_index_unknown_files,test_rust_skipped_filtered,test_rust_startup_reader_access}.py`, `tests/integration/{test_directory_indexing_hnsw,test_root_file_discovery_defaults}.py`, `tests/unit/test_rust_error_classification.py`.

**Rewritten (they monkeypatch `_process_files_in_batches`, which no longer exists):** `tests/integration/{test_duckdb_skip_unchanged,test_directory_service_root_indexing}.py`, `tests/unit/test_checksum_verify_flow.py` — repointed at `run_rust_indexing_phase`, which `process_directory` imports locally, so module-attribute patching works and the fakes must return a `RustPhaseResult`.

**Partly deleted:** `tests/unit/test_reindexing_workflow.py` has 8 tests; the 6 whose subject is `_cleanup_orphaned_files` go, and the 2 covering row scoping and HNSW index identity stay. The Rust-side cleanup equivalent already exists as `tests/contracts/test_orphan_cleanup_rust_parity.py`.

**New coverage — external contracts only:** custom-filename DuckDB (`--db foo.duckdb`) indexes end to end through Rust; realtime still stores a single file; the four skip tokens survive.

**Gates:** `uv run pytest tests/test_smoke.py -v -n auto`, then `uv run pytest tests/ -v`; `make lint`; `uv run mypy chunkhound`; for Phase B, `make rust-check` and `cargo test`.

## Phase A verification gaps

Found while verifying the Phase A worklist against the tree (ChunkHound MCP regex search: 606 hits across 54 files) and the task-level plan. None were owned by a task; all are now **resolved and folded into the plan**.

- **`operations/experiments/lancedb_concurrency_probe.py` (420 lines).** Listed in *Files removed outright* but deleted by no task, and A5's import check (only `chunkhound/ scripts/ tests/`) missed it. **Disposition: deleted in Task A1**, which becomes the "test and experiment surface" task.
- **`operations/` prose.** `operations/README.md` and `operations/database_concurrency.md` describe the probe and LanceDB concurrency, and `operations/experiments/duckdb_concurrency_probe.py` opens by saying it "mirrors the LanceDB concurrency probe." **Disposition: Task A6 rewrites `database_concurrency.md` DuckDB-only** (keeping the DuckDB lock findings that justify the single-owner policy), drops the probe entry from `README.md`, and restates the DuckDB probe's docstring.
- **`MIGRATION_GUIDE.md`** documents the v2.2.0 config migration, a `(sqlite/lancedb)` provider list, and the removed env/CLI names; it is linked nowhere and obsolete beyond LanceDB. **Disposition: deleted in Task A6.**
- **`requirements-lock.txt`** is a tracked, release-time artifact generated by `scripts/prepare_release.sh` (`uv pip compile pyproject.toml --all-extras`) and still pinned `lancedb`, `pandas`, `pyarrow`, `pylance`; the dependency task originally covered only `pyproject.toml`, `requirements.txt`, and `uv.lock`. **Disposition: Task A5 regenerates it** after the packages leave `pyproject.toml`, since `uv lock` alone does not touch it. `pandas` remains in it.
- **`tests/remote_config/test_pipeline_e2e.py`** sets the remote-config rule `database.provider` to `"lancedb"` in two version-gating tests. **Disposition: Task A1 repoints them** at a neutral dotted path/value (e.g. `database.max_disk_usage_mb`), since rules are generic config paths and nothing should name a removed provider.
- **`tests/unit/test_database_path_consistency.py`** has a third LanceDB test the plan missed: `test_lancedb_path_transformation_matches_provider` (line 92). **Disposition: deleted in Task A1** with the other two.
- **`tests/CONFIG_TESTING_STRATEGY.md`** references LanceDB config knobs in two manual recipes. **Disposition: Task A6 updates it** to `duckdb` and drops `lancedb_index_type`.

**Resolved contradiction.** The Phase A coupling list originally said the `supports_embedding_sql_queries` seam "goes too," while *Carried gaps* said it stays for Phase D. The tree and the plan agree with *Carried gaps*: the seam is left in place and only its LanceDB prose is swept. The coupling bullet above now points there.

**Plan bookkeeping — refreshed.** The task-level plan's line references were updated to the current tree: `database_config.py` provider/`lancedb_*` fields at 33-46, the `.lancedb` path branch at 192-196, the env knobs at 261-266, the read-only guard at `config.py:888-896` with the `DB_READONLY_NON_DUCKDB` member at line 57, the registry selection block at `registry/__init__.py:534-558`, and the `--database-provider` sites at `database_config.py:221-224` and `mcp_server/common.py:415-417`. **Resolved:** the `UnsupportedDatabaseError` message carries no version number, so it cannot drift from the dynamic hatch-vcs version.

## Carried gaps

Deliberate leftovers, recorded so they are not rediscovered as surprises:

- **`Backend::LanceDb` stays in the Rust lease** after Phase A, because Phase A touches no Rust. It becomes dead code and wants a later Rust-only sweep — putting it in Phase A would mix Rust edits into a Python change.
- **`supports_embedding_sql_queries` stays** in the `DatabaseProvider` interface. With one provider it is constant `True`; collapsing it touches `embedding_service.py` in two places and belongs with Phase D, when the last Python-side writer goes, rather than being churned twice.

## Open questions

None outstanding. The release vehicle is settled (7.0.0); both earlier questions (the `provider` field, and the dependency set) are decided above.

## Implementation status

A task-level implementation plan exists as a local artifact under `docs/superpowers/plans/` (that directory is gitignored, so it is not linked here): 12 tasks across three ordered parts — A1-A6, B1, C1-C5 — each ending with a green suite and its own verification gate.

**Implemented:** Part A (A1-A6) on `phase-a-remove-lancedb`, and Part B (B1) on `phase-b-rust-custom-db-filename`. **Not started:** Part C (C1-C5).
