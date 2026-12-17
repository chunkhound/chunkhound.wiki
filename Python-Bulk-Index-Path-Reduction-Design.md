# Python Bulk-Index Path Reduction — Design (retire `CHUNKHOUND_USE_RUST`)

> **Superseded.** LanceDB is being removed outright, so the Python bulk path is deleted rather than reduced. See [Remove LanceDB and the Python Bulk-Index Path — Design](Remove-LanceDB-And-Python-Bulk-Index-Path-Design). The analysis below is retained for the reasoning only; its plan is cancelled.

**Status:** Proposed — design approved, not implemented | **Date:** 2026-12-17 | **Follow-up to:** [Unified Rust + PyO3 Indexing Pipeline Design](Unified-Rust-PyO3-Indexing-Pipeline-Design) (its rollout section lists "remove the feature flag — Rust pipeline is the only path" as the final step)

Reduces the Python bulk-index pipeline to a thin orchestration over primitives that already exist, deletes the duplicated parse machinery, and retires the `CHUNKHOUND_USE_RUST` environment variable. It does **not** delete the Python bulk path itself — see [Why the fallback cannot be deleted outright](#why-the-fallback-cannot-be-deleted-outright).

---

## Table of Contents

1. [Why](#why)
2. [Current state](#current-state)
3. [Goals](#goals)
4. [Non-goals](#non-goals)
5. [Why the fallback cannot be deleted outright](#why-the-fallback-cannot-be-deleted-outright)
6. [What the LanceDB case actually needs](#what-the-lancedb-case-actually-needs)
7. [Design](#design)
8. [Flow today vs. after](#flow-today-vs-after)
9. [Decisions](#decisions)
10. [Risks](#risks)
11. [Breaking change](#breaking-change)
12. [Test inventory](#test-inventory)
13. [Plan (mergeable phases)](#plan-mergeable-phases)
14. [Open questions](#open-questions)

---

## Why

ChunkHound carries two implementations of the bulk directory-index pipeline. The Rust one (`chunkhound_native.IndexingPipeline`) is the default and the intended standard path. The Python one survives for two reasons: the `CHUNKHOUND_USE_RUST=0` opt-out, and the configurations the Rust pipeline cannot serve.

The bulk of the Python path is not the dispatch — it is a **second, complete parse implementation**: `chunkhound/services/batch_processor.py` (410 lines) re-implements language detection, the NUL/binary guard, the structured-config size gate, and the per-file timeout child process. `chunkhound/pipeline_bridge.py` already owns all of that for the Rust parse thread, with deliberately identical skip tokens (`batch_processor`'s own docstrings say "matches batch_processor's convention"). Two copies of one contract, drifting independently.

## Current state

There are **two** Python write paths, and only one of them is behind the flag:

**A. Bulk directory-index fallback** — selected by `CHUNKHOUND_USE_RUST=0`:
`IndexingCoordinator.process_directory()` → `else:` branch → `_process_files_in_batches()` → `services/batch_processor.py` (a `ProcessPoolExecutor` of parse workers) → `_store_parsed_results()`.

**B. Per-file Python writer — runs unconditionally, no flag check:**
`services/realtime/pipeline.py:1712` (every live change), `lancedb_provider.py:2508`, `serial_database_provider.py:684`.

The single switch point is `IndexingCoordinator.resolve_rust_pipeline_decision()`, with three conditions:

1. `CHUNKHOUND_USE_RUST` (`utils/rust_pipeline_flag.py`, default on)
2. `provider.supports_rust_pipeline` — `True` only on `DuckDBProvider`
3. `db_path` basename is exactly `chunks.db`

Conditions 2 and 3 exist because of Rust-side limits, not Python ones — covered next.

## Goals

- **One parse implementation.** The Python bulk path calls the same `parse_file_callback` / `_parse_one_file` primitive the Rust parse thread calls.
- **Delete duplicated machinery.** `batch_processor.py` and `_process_files_in_batches` go; ~660 lines of production code net.
- **Retire the flag.** `CHUNKHOUND_USE_RUST` stops existing; the Rust-vs-Python decision becomes a capability predicate with no user knob.
- **No behaviour change.** Same skip tokens, same DB rows, same progress reporting, same timeout accounting, for every configuration.

## Non-goals

- Deleting the Python bulk path. It is still required (see below).
- Teaching the Rust pipeline arbitrary DuckDB filenames — that is [Phase 2](#plan-mergeable-phases), a separate change touching lease identity.
- Fixing the pre-existing LanceDB orphan-cleanup no-op (tracked as its own issue; see [Open questions](#open-questions)).

## Why the fallback cannot be deleted outright

`src/pipeline/pipeline.rs:153-159` computes its target as `self.config.db_path.join("chunks.db")`, and `src/database_coordination/lease.rs:79` fixes `Backend::DuckDb => "chunks.db"` with `validate_shape` enforcing file-vs-directory per backend. The Rust pipeline therefore only ever writes a DuckDB file **named** `chunks.db`, and only for DuckDB at all.

Two live configurations consequently require the Python bulk path:

1. **LanceDB** (`--database-provider lancedb`, documented as experimental).
2. **Any DuckDB database not named `chunks.db`** — `chunkhound index . --db ./foo.duckdb`, plus a large share of the test suite, which uses `db.duckdb` paths.

One capability-gated Python bulk path serves both. Making it LanceDB-only requires the Rust filename work, which is deliberately deferred.

## What the LanceDB case actually needs

Verified against the current code, capability by capability:

| Capability | LanceDB status today | Decision |
|---|---|---|
| Discovery | shared native scanner, never flag-gated | unchanged |
| Change detection (`SELECT path, size, modified_time, content_hash FROM files`) | supported — `lancedb_provider.py:2441` implements exactly this query | keep |
| Parallel parse (`batch_processor`) | used | replace with pooled `parse_batch_callback` |
| Chunk diff + store (`_store_parsed_results` → `plan_chunks`) | shared with realtime | keep |
| Orphan cleanup (`SELECT id, path ...`) | adapter returns `[]` for this query → reports "Cleaned up 0", does nothing | keep anyway — live for custom-filename DuckDB |
| HNSW drop/rebuild | `SerialDatabaseProvider` implements both as `pass` | keep anyway — live for custom-filename DuckDB |
| Compaction boundary | `compact_database_async` raises `NotImplementedError`; boundary reports `skipped` | unchanged |
| Embeddings | `generate_missing_embeddings` shared | keep |

So LanceDB's real needs are only: discovery (free), change detection, parallel parse, chunk-diff store, embeddings.

## Design

### 1. Retire the feature flag

Delete `chunkhound/utils/rust_pipeline_flag.py`. Replace `resolve_rust_pipeline_decision()` with a predicate reading only capability and filename — the same two conditions it applies today after the env check:

```python
def uses_rust_pipeline(self, *, log_reason: bool = True) -> bool:
    if not getattr(self._db, "supports_rust_pipeline", False):
        ...  # log: provider cannot drive the Rust pipeline
        return False
    if not hasattr(self._db, "db_path"):
        return False
    if Path(str(self._db.db_path)).name != "chunks.db":
        ...  # log: Rust pipeline only writes chunks.db
        return False
    return True
```

Behaviour is identical to today's default (`CHUNKHOUND_USE_RUST` unset, i.e. `"1"`). The `process_directory()` local `_rust_flag` (used only for the discovery-backend log line) disappears; discovery is unconditional. Two call sites follow the rename: `process_directory()` and `DirectoryIndexingService._drop_hnsw_indexes()` (which passes `log_reason=False`).

### 2. Reuse one parse implementation

`pipeline_bridge.parse_file_callback()` is the canonical path → chunks primitive (the function the Rust parse thread calls); `_parse_one_file()` is its timeout-capable wrapper.

- **Delete** `chunkhound/services/batch_processor.py`.
- **Move** `ParsedFileResult` to `chunkhound/services/parsed_file_result.py`. It stays a plain dataclass (`file_path`, `chunks`, `language`, `file_size`, `file_mtime`, `status`, `error`, `content_hash`), so `_store_parsed_results` keeps its current contract.
- **Add** `parse_pool_config_from_config(config) -> _ParsePoolConfig` in `pipeline_bridge.py`, reading the same `indexing.*` knobs `run_rust_pipeline()` reads (`detect_embedded_sql`, `per_file_timeout_seconds`, `per_file_timeout_min_size_kb`, `config_file_size_threshold_kb`, `parse_thread_pool_size` via `indexing.max_concurrent`, `index_unknown_files`) — so the two call sites cannot drift.
- **Replace** `IndexingCoordinator._process_files_in_batches()` (~195 lines) with `_parse_files()` (~40 lines) that builds the parse config, calls `parse_batch_callback([...paths], cfg)` inside `asyncio.to_thread` (it is synchronous and fans out to `_leased_parse_pool`), and maps each `(language, chunks, error, skip_reason)` tuple into a `ParsedFileResult` paired with the caller's precomputed content hash and an `os.stat()` for size/mtime.

### 3. Parity requirements for the mapping

These are the traps; the mapping must reproduce them exactly.

| Case | Today (`batch_processor`) | Must remain |
|---|---|---|
| Unknown extension, `index_unknown_files` off | `skipped` / `"Unknown file type"` | same token |
| Unknown extension containing NUL bytes | `skipped` / `"binary_file"` | same token |
| Structured config over threshold | `skipped` / `"large_config_file"` | same token |
| Per-file timeout | `skipped` / `"timeout"` | **same token** — see below |
| Parser failure | `error` / message | same |
| Unhandled exception | `error`, `language=UNKNOWN`, `size=0`, `mtime=0.0` | same |

**The timeout token is the sharp edge.** `_parse_one_file()` reports `"parse timed out after {N}s"`, while the Python path's `_on_batch_store` classifies timeouts as `r.error.lower() == "timeout"` and the CLI's timeout-exclusion prompt keys off that bucket. The adapter must map the `_parse_one_file` timeout message back to `status="skipped"`, `error="timeout"`. Without that remap, Python-path timeouts stop being counted in `skipped_due_to_timeout` and stop being written as `skip_reason` rows.

`max_concurrent_timeouts` (a coordinator-computed `min(workers * 2, 32)`, not a user setting) disappears with `batch_processor`. It should be unnecessary: `_leased_parse_pool` runs one file per worker, so concurrency is bounded by `parse_thread_pool_size` instead of `workers × children`. This is an argued equivalence, not a measured one — see [Open questions](#open-questions).

### 4. Dead surface removed with it

`SerialDatabaseProvider.process_file()` and its per-file `process_directory()` loop (~120 lines), plus the matching `DatabaseProvider.process_file` / `process_directory` interface stubs they implement. No production or test call site resolves either name on a provider instance: the live surface is `DirectoryIndexingService.process_directory` → `IndexingCoordinator`, and `IndexingCoordinator.process_file` is what realtime and LanceDB use. `LanceDBProvider.process_file_incremental` calls the coordinator directly and is unaffected.

### 5. Explicitly unchanged

The non-Rust bulk branch keeps discovery, change detection (mtime/hash + `refresh_file_mtimes_async`), `_cleanup_orphaned_files` and its two helpers, `_store_parsed_results`, `_plan_chunk_changes`, `_validate_chunk_sizes`, `ChunkCacheService`, `_check_disk_usage_limit`, `generate_missing_embeddings`, and the batch-compaction contract.

`DirectoryIndexingService._drop_hnsw_indexes` / `_ensure_hnsw_indexes` keep their gating, re-expressed against the renamed predicate — real work for custom-filename DuckDB, no-ops for LanceDB. `IndexingCoordinator.process_file()` (the realtime and LanceDB single-file writer) keeps its behaviour; only its parse call and the skip/error mapping move onto the shared primitive. The legacy `Database.process_file` / `Database.process_directory` wrappers in `chunkhound/database.py` stay as-is (the latter is exercised by `tests/test_duckdb_compaction.py:1949,1980`).

## Flow today vs. after

Legend: 🐍 = Python, 🦀 = Rust

**Today — two parse implementations, three-way switch**

```
chunkhound index / MCP startup scan
  └─ DirectoryIndexingService.process_directory
       └─ IndexingCoordinator.process_directory
            ├─ discovery 🦀 scan_files (always)
            ├─ resolve_rust_pipeline_decision: env AND provider AND chunks.db
            │
            ├─ 🦀 Rust branch ── run_rust_indexing_phase
            │     └─ IndexingPipeline.run → 🐍 parse_file_callback (pooled)
            │                              🐍 embed_batch_callback
            │                              🦀 diff / write / compact / HNSW
            │
            └─ 🐍 Python branch ── _process_files_in_batches
                  └─ batch_processor.process_file_batch   ← duplicate parse impl
                       └─ _store_parsed_results → 🐍 plan_chunks → write
```

**After — one parse implementation, capability-only switch**

```
chunkhound index / MCP startup scan
  └─ DirectoryIndexingService.process_directory
       └─ IndexingCoordinator.process_directory
            ├─ discovery 🦀 scan_files (always)
            ├─ uses_rust_pipeline: provider AND chunks.db   (no env var)
            │
            ├─ 🦀 Rust branch ── run_rust_indexing_phase
            │     └─ IndexingPipeline.run → 🐍 parse_file_callback (pooled)
            │                              🐍 embed_batch_callback
            │                              🦀 diff / write / compact / HNSW
            │
            └─ 🐍 Python branch ── _parse_files
                  └─ 🐍 parse_batch_callback (pooled)   ← same impl as 🦀 branch
                       └─ _store_parsed_results → 🐍 plan_chunks → write

Realtime (unchanged, no flag):
  🐍 IndexingCoordinator.process_file → _parse_files → _store_parsed_results
```

## Decisions

| Decision | Rationale |
|---|---|
| Reduce the Python bulk path instead of deleting it | LanceDB and non-`chunks.db` DuckDB have no Rust implementation; deleting would drop both |
| Reuse `parse_batch_callback` rather than keeping `batch_processor` | One parse contract; deletes the NUL/config/timeout logic that already exists on the Rust side |
| Keep `_cleanup_orphaned_files` and HNSW gating in Phase 1 | Both are live for custom-filename DuckDB; harmless no-ops for LanceDB. They are revisited in Phase 3, not here |
| Retire `CHUNKHOUND_USE_RUST` rather than keep it as a knob | The remaining Python path is a capability fallback, not a user preference. The flag's stated default is already "Rust, not an open question" |
| Phase 2 (Rust arbitrary filenames) lands separately | Touches lease identity; needs `make rust-check` + `cargo test` as its own gate |
| Remap the timeout token in the adapter | Preserves `skipped_due_to_timeout` accounting, `skip_reason` rows and the CLI prompt |

## Risks

- **Skip-token drift.** Four tokens are user-visible (DB `skip_reason` rows, CLI summaries). Mitigation: a contract test asserting all four survive end to end, including `"timeout"`.
- **Timeout concurrency.** Removing the `max_concurrent_timeouts` semaphore changes how many timeout children can run at once. Mitigation: pooled workers are bounded by `parse_thread_pool_size`; verify with a large-file fixture under the Python path.
- **Silent flag retirement.** A user with `CHUNKHOUND_USE_RUST=0` on a default DuckDB project gets no fallback and no warning. Mitigation: explicit CHANGELOG breaking-change entry. It is documented nowhere else (no CLI flag, no site docs).
- **Two-path split becoming permanent.** If Phase 2 never lands, DuckDB databases with custom filenames keep using the Python writer forever. Accepted and documented, not accidental.

## Breaking change

`CHUNKHOUND_USE_RUST` stops being honoured. It appears only in `CHANGELOG.md` today — no CLI flag, no site docs — so the CHANGELOG entry is the entire user-facing surface.

Alongside it: `src/AGENTS.md` §"Feature flag & fallback layers" (L96-112) replaces its "`CHUNKHOUND_USE_RUST` defaults to on" paragraph with the capability predicate, and `scripts/bench_pipeline.py` drops its `--python-only` / `_BACKENDS = ("python", "rust")` switch.

## Test inventory

**Deleted:** `tests/unit/test_rust_pipeline_flag.py` (the flag is gone); the two `index_with_python_restores_use_rust_env_var` cases in `tests/contracts/test_harness_self_consistent.py` (nothing to restore).

**Edited — drop the `monkeypatch.setenv("CHUNKHOUND_USE_RUST", ...)` line; assertions unchanged (14 files):** `tests/cli/test_retired_mp_setting.py`, `tests/contracts/{pipeline_harness,test_harness_self_consistent,test_orphan_cleanup_rust_parity,test_parse_pool_broken_worker,test_reopen_after_close,test_rust_index_unknown_files,test_rust_skipped_filtered,test_rust_startup_reader_access}.py`, `tests/integration/{test_directory_indexing_hnsw,test_root_file_discovery_defaults,test_rust_pipeline_lancedb_fallback}.py`, `tests/unit/test_rust_error_classification.py`.

**Rewritten — they monkeypatch `_process_files_in_batches`, which no longer exists:** `tests/integration/{test_duckdb_skip_unchanged,test_lancedb_checksums,test_directory_service_root_indexing}.py`, `tests/unit/{test_checksum_verify_flow,test_reindexing_workflow}.py`.

**New coverage — external contracts only:** the Python bulk path still indexes a real directory through the shared parse pool (custom-filename DuckDB) with the same `IndexResult` shape; all four skip tokens survive end to end.

**Gates:** `uv run pytest tests/test_smoke.py -v -n auto`, then `uv run pytest tests/ -v`, plus `make lint` and `uv run mypy chunkhound`.

## Plan (mergeable phases)

**Phase 1 — Reduce the bulk path, retire the flag (this document).** Measured: **781 production lines deleted, 79 added, ~25 modified** (2 modules removed, 1 added). Pure Python; no Rust or coordination change. Independent of Phase 2.

**Phase 2 — Rust accepts arbitrary DuckDB filenames.** `pipeline.rs` stops joining `chunks.db`; `lease.rs:215` and `install.rs:75` relax the DuckDB leaf-name check to "a file" (the existing `validate_shape` already enforces file-vs-dir per backend); `pipeline_bridge.run_rust_pipeline` passes the DB file path instead of its parent. Rust's internals are already filename-agnostic — `PipelineConfig.db_path` is consumed as a full path by `duckdb_backend/compaction.rs` (`.compact`, `.old`, `.swap_intent`, `Connection::open`), and Rust's own tests already use `t.duckdb` / `test.db`. Only the leaf-name checks and the `join` assume the canonical name.

**Phase 3 — Remove the residual Python-path gating (two alternatives, pick one).** Once Phase 2 lands, the Python bulk path is LanceDB-only. Two code blocks then have no live consumer except LanceDB, where they are already no-ops: orphan cleanup (`_cleanup_orphaned_files` + `_build_cleanup_path_filter` + `_classify_cleanup_candidate`, 230 lines, `indexing_coordinator.py:3399-3629`) and the HNSW drop/rebuild gating (`_drop_hnsw_indexes` / `_ensure_hnsw_indexes`, ~62 lines, `directory_indexing_service.py:198-256`).

Which of the two blocks survives depends on the LanceDB orphan-cleanup decision below, and the alternatives are mutually exclusive:

- **3a — Delete both blocks (~292 lines).** Orphan cleanup disappears entirely. LanceDB never cleans orphaned rows; the leak becomes a documented limitation rather than a silent bug. Largest deletion, and it forecloses fixing the adapter later without re-adding the code.
- **3b — Fix the LanceDB adapter, delete only the HNSW gating (~62 lines).** Extend `LanceDBProvider.execute_query` to serve `SELECT id, path ...`, which makes `_cleanup_orphaned_files` genuinely live for LanceDB and fixes the leak. Smaller deletion, correct behavior, and the cleanup code stops being dead weight.

3b is the recommended default: it removes only gating that is provably a no-op and converts a silent bug into working code, where 3a trades a real fix for ~230 more deleted lines.

> **Naming note:** an earlier revision of this page called Phase 3 "shim removal". That was wrong — these blocks are not compatibility shims, they are real functionality whose only remaining consumer is the custom-filename-DuckDB configuration that Phase 2 moves onto Rust.

## Open questions

- **Is removing `max_concurrent_timeouts` truly safe?** The argument is that `_leased_parse_pool` runs one file per worker, so concurrency equals `parse_thread_pool_size` rather than `workers × children`. Unmeasured; validate with the large-file timeout fixture before shipping Phase 1.
- **LanceDB orphan cleanup is a silent no-op today.** `LanceDBProvider.execute_query` whitelists only the change-detection query and returns `[]` for `SELECT id, path ...`, so `_cleanup_orphaned_files` reports "Cleaned up 0" and deleted files leak `files` rows. Pre-existing. This is the fork that selects [3a vs. 3b](#plan-mergeable-phases): fix the adapter (3b, leak fixed) or delete the cleanup code (3a, leak documented). Note that porting cleanup into the Rust diff does not help — the Rust pipeline has no LanceDB backend.
- **Should realtime indexing move to Rust?** It is the last unconditional Python writer (path B). Requires a single-file Rust entry point; the per-file connection release/reconnect cost is the open question.
