# ChunkHound — Unified Rust + PyO3 Indexing Pipeline Design

**Language:** Rust | **Integration:** PyO3 + maturin | **Eliminates:** Python 3.14 Requirement | **Issues:** [#262](https://github.com/chunkhound/chunkhound/issues/262) · [#280](https://github.com/chunkhound/chunkhound/issues/280) | **Date:** 2026-05-13

Full rewrite of ChunkHound's four-stage indexing pipeline in Rust, exposed to Python as a native extension via `PyO3` and `maturin`. Replaces `asyncio.Queue` + `ThreadPoolExecutor` (and the `serial_executor.py` bottleneck) with `crossbeam` bounded channels + `rayon` thread pool. tree-sitter runs natively in Rust. Embedding HTTP calls go directly to OpenAI/VoyageAI via `reqwest`. DB writes use the native `duckdb` / `lancedb` Rust crates. Eliminates the Python 3.14 free-threaded prerequisite entirely — true CPU parallelism on any Python version.

> **Supersedes:** *Indexing Pipeline Architecture Plan (2026-05-04)* and *Rust + PyO3 Indexing Pipeline (2026-05-12)*. Do not modify those source documents.

---

## Table of Contents

1. [Problem & Root Cause](#1-problem--root-cause)
2. [Architecture Overview](#2-architecture-overview)
3. [Why Rust](#3-why-rust)
4. [Crate Inventory](#4-crate-inventory)
5. [Python Boundary (PyO3)](#5-python-boundary-pyo3)
6. [Channel Design](#6-channel-design)
7. [Stage Contracts](#7-stage-contracts)
8. [CacheSnapshot in Rust](#8-cachesnapshot-in-rust)
9. [DB Writer Deep-Dive](#9-db-writer-deep-dive)
10. [Error Propagation & Shutdown](#10-error-propagation--shutdown)
11. [Embedding Provider Integration](#11-embedding-provider-integration)
12. [DB Backend Integration](#12-db-backend-integration)
13. [Configuration](#13-configuration)
14. [Provider Interface Diff](#14-provider-interface-diff)
15. [Failure & Recovery](#15-failure--recovery)
16. [System Invariants](#16-system-invariants)
17. [Build & Packaging](#17-build--packaging)
18. [Migration Phases](#18-migration-phases)
19. [Testing Strategy](#19-testing-strategy)
20. [Module Structure](#20-module-structure)
21. [Future: Worktree Support](#21-future-worktree-support)
22. [DB Writer Refactor to Rust — Extended Design](#22-db-writer-refactor-to-rust--extended-design)
- [References](#references)

---

## 1. Problem & Root Cause

The 9 bottlenecks in the old Python pipeline fall into three root-cause groups:

### 1.1 Serial Executor Bottleneck

| # | Bottleneck | Location |
|---|-----------|----------|
| 1 | All DB ops serialized to one thread | `serial_executor.py:93` — `ThreadPoolExecutor(max_workers=1)` |
| 2 | Two DB reads inside every write transaction | `indexing_coordinator.py:1555` & `:993` |
| 3 | Up to 16 parse workers queue on that one DB thread | `indexing_coordinator.py:130` |
| 6 | No singleton guard on real-time service | `realtime_indexing_service.py:212` |
| 7 | Single-op provider methods are dead weight | `database_provider.py` |

> **Root cause:** Application-level serialization via `ThreadPoolExecutor(max_workers=1)`. A SELECT inside an open write transaction holds the single thread busy, blocking all parse workers waiting to commit. The Rust design eliminates `serial_executor.py` entirely — DB Writer is a dedicated `std::thread` and makes no DB reads.

### 1.2 Phase Ordering

| # | Bottleneck | Location |
|---|-----------|----------|
| 4 | Embedding starts only after **all** files are stored | `indexing_coordinator.py:519–528` |
| 5 | HNSW drop/recreate optimization skipped in inline path | `indexing_coordinator.py:1747` |

### 1.3 Write/Read Feedback Loop

| Backend | Write side-effect | Read impact | Compaction mechanism |
|---------|------------------|-------------|----------------------|
| **DuckDB HNSW** | Dead row groups; WAL grows | ~2× I/O at 50% dead-row ratio | EXPORT/IMPORT cycle ([PR #240](https://github.com/chunkhound/chunkhound/pull/240)) |
| **DuckDB + USearch** | Dead rows + stale HNSW vectors | Reduced recall; higher traversal latency | DuckDB compaction + BackgroundRebuildCoordinator |
| **LanceDB** | New immutable fragment per write | ~100× read amplification at 1000 fragments vs 10 | `optimize()` merge + version pruning |

> **Key insight (LanceDB):** Write frequency is the dominant factor in read degradation. Batching writes directly improves read performance — not just throughput.

---

## 2. Architecture Overview

Four stages connected by bounded `crossbeam` channels:

```
FileScanner          Parser               Embed                DB Writer
(1 std::thread)  →  (rayon::ThreadPool)  →  (1 std::thread)  →  (1 std::thread)
walkdir + ignore     N = cpu_count           reqwest blocking     duckdb / lancedb
     |                                                                   |
     |  crossbeam       crossbeam              crossbeam               |
     |  bounded(500)    bounded(max(50,N×16))  bounded(100)            |
     ↓                                                                   ↓
reads cache.files                          reads bloom filter    no DB reads
emits FileEvent                            batches chunks        batch 100–500 records
drop Sender → shutdown                                           updates cache post-commit
```

**CacheSnapshot** (`Arc<RwLock<…>>`) — read by Scanner and Embed, written only by DB Writer post-commit:

- `files`: `Arc<RwLock<HashMap<PathBuf, FileEntry>>>` — FileScanner skips unchanged; cleared after scanner done (Opt 4)
- `embeddings`: `Arc<AtomicBloomFilter>` — ~25 MB at 10M entries, lock-free; Embed skips already-embedded chunks

### Key Properties

- **All four stages run simultaneously** — Embed overlaps Parser; Parser overlaps Scanner at all times
- **True parallel CPU parsing** — `rayon::ThreadPool`; no Python 3.14 required
- **`serial_executor.py` eliminated** — the `ThreadPoolExecutor(max_workers=1)` bottleneck is gone entirely
- **Single writer** — DB Writer is the only stage that writes to the DB or cache
- **Zero DB reads during indexing** — FileScanner consults `cache.files`; Embed consults the bloom filter; Parser makes no cache or DB reads
- **O(batches) transactions** — default boundary: 100–500 records or 30 seconds
- **Python unblocked during indexing** — GIL released on `run_pipeline` entry; re-acquired only to build the return dict

### Startup Sequence

Python still owns crash recovery. Rust owns everything after:

```python
# 1. Intent-file reconciliation (PR #240) — must complete before cache load
await reconcile_crash_recovery(db_path)

# 2. Rust pipeline — load_cache() happens inside Rust on the same DB connection
stats = chunkhound_core.run_pipeline(
    root=str(root),
    crash_recovery_done=True,
    embed_config={"provider": "openai", "api_key": "...", "model": "text-embedding-3-small"},
    db_config=db.config_dict(),
    pipeline_config=cfg.to_dict(),
)
```

> ❌ **Order is non-negotiable:** `reconcile_crash_recovery()` must complete before `run_pipeline()` is called. Rust asserts `crash_recovery_done=True` at entry. Passing `False` raises `PyRuntimeError` immediately.

### Python vs Rust Comparison

| Python design (superseded) | Rust design (this document) |
|---------------------------|----------------------------|
| `asyncio.Queue(maxsize=N)` | `crossbeam::channel::bounded(N)` |
| `ThreadPoolExecutor` — GIL-limited without Python 3.14 | `rayon::ThreadPool` — always parallel, any Python version |
| `asyncio.TaskGroup` structured concurrency | `std::thread::scope` structured concurrency |
| Sentinel `None` propagated through queues | Drop Sender to signal end — channel disconnect is shutdown |
| `sys.flags.nogil` check → ProcessPoolExecutor fallback | No runtime check needed — always parallel |
| Embed: N async coroutines, `asyncio.Semaphore` | Embed: 1 thread, blocking `reqwest` HTTP calls |
| Python 3.14 free-threaded build required | Any Python ≥ 3.10 supported |

---

## 3. Why Rust

| Constraint | Rust | Go | C++ |
|-----------|------|-----|-----|
| **Statically typed** | ✅ Full type inference, no nulls | ✅ | ✅ |
| **True multithreading** | ✅ Native threads — `rayon` + `std::thread` | ✅ goroutines | ✅ `std::thread` |
| **Native Python extension** | ✅ PyO3 + maturin — first-class, pip-installable | ⚠️ CGo shared lib — complex build | ✅ pybind11 — verbose, manual memory |
| **tree-sitter native** | ✅ tree-sitter IS Rust — Python pkg is a PyO3 wrapper | ⚠️ C bindings via go-tree-sitter | ✅ tree-sitter C API |
| **DuckDB support** | ✅ Official `duckdb` crate | ✅ go-duckdb | ✅ DuckDB C++ API |
| **LanceDB support** | ✅ Official `lancedb` Rust SDK | ❌ No official client | ❌ No official client |
| **Memory safety** | ✅ Compile-time, no GC pauses | ✅ GC (pause risk) | ⚠️ Manual (UB risk) |
| **Bounded channel primitives** | ✅ `crossbeam::channel::bounded` | ✅ `make(chan T, N)` | ⚠️ No stdlib equivalent |

> **The tree-sitter insight:** tree-sitter was written in Rust. The Python packages `tree-sitter`, `tree-sitter-python`, etc. are PyO3 wrappers around the same Rust crates. Moving ChunkHound's parser stage to Rust means using tree-sitter at its native layer — no serialization, no Python object allocation per parse node.

### What This Eliminates

| Problem in Python design | Rust solution |
|--------------------------|---------------|
| Python 3.14 free-threaded build required for true CPU parallelism in Parser | Rust uses native threads — always CPU-parallel, any Python ≥ 3.10 works |
| `ProcessPoolExecutor` fallback with IPC overhead on CPython ≤ 3.13 | Eliminated — `rayon::ThreadPool` is always CPU-parallel |
| `sys.flags.nogil` runtime check at startup | Eliminated — no conditional executor selection needed |
| GIL held during Python-layer tree-sitter parse calls | Eliminated — parser runs natively in Rust |
| Cancellation gap: `CancelledError` cannot propagate into running threads | Rust channels propagate disconnection naturally |
| `serial_executor.py` — `ThreadPoolExecutor(max_workers=1)` bottleneck | Eliminated — DB Writer is a dedicated `std::thread` |

---

## 4. Crate Inventory

| Rust Crate | Python Equivalent | Purpose | Notes |
|-----------|------------------|---------|-------|
| `tree-sitter` + 30+ grammar crates | `tree-sitter-*` pip packages | Parser stage — AST parsing | Native; Python packages wrap these |
| `crossbeam` | `asyncio.Queue` | Bounded MPSC channels between pipeline stages | Blocking send = backpressure; disconnect = shutdown signal |
| `rayon` | `ThreadPoolExecutor(N)` | Work-stealing thread pool for Parser | Always CPU-parallel; no free-threaded Python needed |
| `pyo3` | — | Python ↔ Rust FFI | GIL released on entry, re-acquired on return only |
| `walkdir` | `os.walk` / `pathlib` | FileScanner — recursive directory traversal | Single-threaded walk |
| `ignore` | Custom ignore logic | FileScanner — .gitignore / .ignore rules | Same crate used by ripgrep |
| `duckdb` | `duckdb` (Python) | DB Writer — DuckDB backends | Official crate; same C library underneath |
| `lancedb` | `lancedb` (Python) | DB Writer — LanceDB backend | Official Rust SDK from LanceDB team |
| `fastbloom` | `pybloom-live` | CacheSnapshot.embeddings — embedding dedup | ~25 MB at 10M entries, 1% FPR; `AtomicBloomFilter` is lock-free; serde persistence |
| `xxhash-rust` | `xxhash` (Python) | Content hashing for FileEntry and chunk dedup | Same algorithm, compatible hashes |
| `reqwest` | `aiohttp` | Embed stage — HTTP to OpenAI/VoyageAI | Blocking client; no Python callback involved |
| `tokio` | `asyncio` | Async runtime for `lancedb` Rust SDK (DB Writer thread only) | Isolated to DB Writer thread |
| `serde` + `serde_json` | dataclasses + json | Serialization at PyO3 boundary | |
| `thiserror` | custom exception classes | Structured error types; converted to `PyErr` at boundary | Each variant maps to a specific Python exception type |
| `maturin` | `hatchling` | Build toolchain — produces `.pyd`/`.so` wheel | `maturin develop` for dev; `maturin build --release` for CI |

---

## 5. Python Boundary (PyO3)

### 5.1 Public Surface — What Python Calls

```python
import chunkhound_native  # .pyd / .so compiled by maturin (module name from PR #303)

# Main entry point — blocks until pipeline completes; GIL released immediately on entry.
stats: dict = chunkhound_core.run_pipeline(
    root="/path/to/repo",
    crash_recovery_done=True,    # asserts reconcile_crash_recovery() already ran
    embed_config={...},          # provider, api_key, model, base_url, batch_size, retries
    db_config={...},             # backend, path, thresholds
    pipeline_config={...},       # batch sizes, worker counts, etc.
)

# Compaction — called post-pipeline by Python orchestrator
chunkhound_core.run_compaction(db_config={...})
```

> **Dict-based boundary:** Crossing the PyO3 boundary with plain Python dicts avoids converting Pydantic models to Rust structs. `serde_json::Value` handles conversion. Config validation stays in Python (Pydantic); Rust trusts the dict structure.

### 5.2 GIL Management

```rust
#[pyfunction]
fn run_pipeline(
    py: Python<'_>,
    root: &str,
    crash_recovery_done: bool,
    embed_config: &PyDict,
    db_config: &PyDict,
    pipeline_config: &PyDict,
) -> PyResult<PyObject> {
    if !crash_recovery_done {
        return Err(PyRuntimeError::new_err(
            "crash_recovery_done must be True — call reconcile_crash_recovery() first"
        ));
    }
    // Convert Python dicts to Rust structs while holding GIL
    let config    = PipelineConfig::from_pydict(py, pipeline_config)?;
    let db_cfg    = DbConfig::from_pydict(py, db_config)?;
    let embed_cfg = EmbedConfig::from_pydict(py, embed_config)?;

    // Release Python GIL — pipeline runs without holding it
    let stats = py.allow_threads(|| {
        run_pipeline_inner(root, embed_cfg, db_cfg, config)
    }).map_err(|e| PyRuntimeError::new_err(e.to_string()))?;

    // GIL re-acquired here only to build the return dict
    Ok(stats.to_pydict(py)?.into())
}
```

### 5.3 GIL Is Never Re-Acquired

Because the Embed stage calls `reqwest` directly and the DB Writer uses the native `duckdb`/`lancedb` crates, no pipeline stage ever calls back into Python. The GIL is released once on `run_pipeline` entry and re-acquired exactly once on return.

### 5.4 CacheSnapshot Transfer

```rust
pub struct CacheSnapshot {
    pub files:      Arc<RwLock<HashMap<PathBuf, FileEntry>>>,
    pub embeddings: Arc<AtomicBloomFilter>,  // lock-free: insert/contains take &self
}
```

---

## 6. Channel Design

### 6.1 Queue Mapping

| Stage boundary | Python (superseded) | Rust | Capacity | Rationale |
|---------------|---------------------|------|----------|-----------|
| Scanner → Parser | `asyncio.Queue(500)` | `crossbeam::channel::bounded(500)` | 500 | Scanner outruns Parser; large buffer lets it walk ahead |
| Parser → Embed | `asyncio.Queue(max(50, N×16))` | `crossbeam::channel::bounded(max(50, N×16))` | `max(50, N×16)` | Proportional to rayon pool size |
| Embed → DB Writer | `asyncio.Queue(100)` | `crossbeam::channel::bounded(100)` | 100 | Tight bound caps in-flight vectors before commit |

### 6.2 Backpressure

`channel.send(item)` blocks the sending thread when the channel is full. A slow DB Writer stalls Embed → Parser → Scanner. No explicit rate-limiting logic needed. `crossbeam` uses a lock-free ring buffer internally.

### 6.3 Shutdown — Drop-Sender Protocol

In Rust, the shutdown signal is dropping the `Sender` half of a channel. This replaces the Python sentinel `None` pattern entirely.

```rust
fn file_scanner(root: &Path, cache: &CacheSnapshot, tx: Sender<FileEvent>) {
    for entry in WalkDir::new(root) { /* tx.send(event) */ }
    drop(tx);   // Parser sees RecvError — pipeline drains forward
}

fn parser_stage(rx: Receiver<FileEvent>, tx: Sender<ParsedFile>, pool: &ThreadPool) {
    for event in rx.iter() {    // exits when all senders dropped
        let tx2 = tx.clone();
        pool.spawn(move || { let _ = tx2.send(parse_file(event)); });
    }
    pool.join();
    drop(tx);   // Embed sees RecvError
}

fn embed_stage(rx: Receiver<ParsedFile>, tx: Sender<EmbeddedFile>, ..) {
    let mut batch = Vec::new();
    for parsed in rx.iter() {
        batch.push(parsed);
        if batch.len() >= BATCH_MIN { flush_batch(&mut batch, &tx, embed); }
    }
    flush_batch(&mut batch, &tx, embed);  // final partial flush
    drop(tx);
}

fn db_writer_stage(rx: Receiver<EmbeddedFile>, db: &dyn DbBackend) {
    for embedded in rx.iter() { /* buffer and commit */ }
    // rx.iter() done — commit final batch, exit cleanly
}
```

### 6.4 Forced Cancellation (Ctrl+C)

```rust
let cancelled = Arc::new(AtomicBool::new(false));
// Each stage checks at top of loop:
if cancelled.load(Ordering::Relaxed) { break; }
```

---

## 7. Stage Contracts

| Stage | Reads from cache | Emits | Key invariant |
|-------|-----------------|-------|---------------|
| **FileScanner** | `cache.files.read()` | `FileEvent(path, file_id, kind=Added\|Modified\|Deleted)` | Never touches DB; skip is pure cache comparison; drops Sender on exit |
| **Parser** | None — stateless | `ParsedFile{path, file_id, chunks, kind}` | Runs in rayon thread pool; parse exceptions caught → emits `kind=Error`, does not abort pool |
| **Embed** | `cache.embeddings.contains()` bloom (lock-free) | `EmbeddedFile{path, file_id, chunks, vectors}` | Bloom false positive = safe idempotent skip; batches chunks; flushes partial batch on drain |
| **DB Writer** | Nothing from DB | — | DELETE chunks for modified files within same transaction; writes cache post-commit |

> **Delete event flow:** `FileEvent(kind=Deleted)` bypasses Parser compute and Embed. DB Writer handles it via `delete_files_batch()`, then removes the entry from `cache.files` post-commit.

> **Modified-file stale chunk cleanup:** When a file is modified, Parser emits all current chunks as Added — no chunk-level diff. DB Writer inspects each `EmbeddedFile`: those whose `file_id` was non-`None` on arrival are treated as modified. Before inserting new chunks, DB Writer issues `delete_chunks_by_file_ids(modified_file_ids)` within the same transaction. This is write-only — Invariant #4 (No Reads During Writes) is preserved.

> ❌ **Parse error isolation:** A `ParsedFile(kind=Error)` marker passes through Embed unchanged. DB Writer drops it — no DB write, no cache update, no transaction opened. Logged at WARN; counted in `PipelineStats.files_skipped_parse_error`.

---

## 8. CacheSnapshot in Rust

```rust
#[derive(Clone, Debug)]
pub struct FileEntry {
    pub id:    u64,
    pub size:  u64,
    pub mtime: f64,
    pub hash:  String,  // content_hash — bloom filter key component
}

pub struct CacheSnapshot {
    /// Path → FileEntry. Read by FileScanner; written by DB Writer post-commit.
    /// Cleared after FileScanner emits its last event (Opt 4).
    pub files: Arc<RwLock<HashMap<PathBuf, FileEntry>>>,

    /// Bloom filter: (content_hash, provider, model) → exists?
    /// AtomicBloomFilter is lock-free — insert/contains take &self, no RwLock needed.
    pub embeddings: Arc<AtomicBloomFilter>,
}

impl CacheSnapshot {
    pub fn release_files(&self) {
        let mut w = self.files.write().unwrap();
        w.clear();
        w.shrink_to_fit();
    }
}
```

### Memory Footprint

| Cache tier | Bytes/entry | At 1M entries | At 10M entries |
|-----------|-------------|---------------|----------------|
| `files` (path + size + mtime + hash) | ~150 B | ~150 MB | ~1.5 GB |
| `embeddings` bloom (1% FPR) | ~1.2 B | ~12 MB | **~25 MB** |
| **Total** | — | **~162 MB** | **~1.5 GB** |

### Key Optimizations

> **Opt 1 — Content-Hash Column:** Add `content_hash TEXT` column to `chunks` table. This is the bloom filter key `(content_hash, provider, model)`. Enables content-addressed dedup: identical chunk content across files shares one embedding record. Requires schema migration (Phase 1).

> **Opt 2 — Bloom Filter for Embedding Existence:** Replaces per-lookup DB reads with a probabilistic in-memory check at 1% FPR (~25 MB at 10M entries). False positives cause safe idempotent re-embed. Critical for incremental indexing.

> **Opt 3 — Lazy Per-Directory File Loading:** Activates when estimated `cache.files` size exceeds `max_cache_mb` (default: 2048). Load files lazily per directory with LRU eviction instead of full preload.

> **Opt 4 — Early `cache.files` Release:** `cache.files` is read only by FileScanner. Once FileScanner drops its Sender, `cache.release_files()` is called immediately, recovering 150 MB–1.5 GB mid-pipeline. The `embeddings` bloom must not be freed until after the Embed stage exits.

### Bloom Filter Implementation

| Decision | Choice | Rationale |
|---------|--------|-----------|
| Crate | `fastbloom` | `AtomicBloomFilter` is lock-free; 2–20× faster than alternatives; serde support for persistence |
| Initial capacity | `SELECT COUNT(*) FROM embeddings × 1.5` | Queried during `load_cache()`; 1.5× headroom; minimum 1,000,000 if DB is empty |
| Persistence | `.chunkhound/db/embeddings.bloom` | Serialized after each batch commit; rebuilt from DB if absent or corrupt |
| Overflow policy | Auto-rebuild when load factor > 0.9 | DB Writer schedules rebuild with capacity × 2; pipeline continues with stale filter (safe) |

---

## 9. DB Writer Deep-Dive

### 9.1 Responsibilities

1. **Consume** `EmbeddedFile` records from the Embed channel
2. **Buffer** records until batch boundary is reached
3. **Delete old chunks** for modified files within the transaction — `delete_chunks_by_file_ids(modified_ids)` before inserting new chunks
4. **Commit** chunks + embeddings atomically in one transaction per batch
5. **Update cache** post-commit: `cache.files.write()` and `cache.embeddings.write()`
6. **Signal compaction** via `needs_compaction |= db.trigger_compaction_if_needed()`
7. **Flush** remaining partial batch when the Embed channel drains, then exit

### 9.2 Batch Boundary Strategy

| Trigger | Default | Rationale |
|---------|---------|-----------|
| Record count | 100–500 records | Bounds memory usage and compaction debt |
| Time window | 30 seconds | Prevents stale records during slow/sparse scans |
| Channel drained | End of pipeline | Flushes final partial batch (any size ≥ 1) when Embed exits |

### 9.3 HNSW Drop/Recreate

For DuckDB HNSW batches ≥ 50 vectors, DB Writer drops HNSW indexes before insert and recreates them after. This is **unconditional** in the Rust design — the conditional at `indexing_coordinator.py:1747` is removed. Speedup: 10–20×.

### 9.5 Deferred Compaction Protocol

Each database backend owns both the *when* and the *how* of compaction. DB Writer calls `trigger_compaction_if_needed() → bool` and accumulates the result; it does not know what metric each backend uses. Compaction runs **after** all pipeline threads exit — avoiding connection-gating races that would stall DB Writer mid-run.

---

## 10. Error Propagation & Shutdown

### 10.1 Pipeline Error Type

```rust
#[derive(thiserror::Error, Debug)]
pub enum PipelineError {
    #[error("file scan error: {0}")]
    Scan(#[from] walkdir::Error),

    #[error("parse error in {path}: {source}")]
    Parse { path: PathBuf, source: Box<dyn std::error::Error + Send + Sync> },

    #[error("embedding provider error: {0}")]
    Embed(String),

    #[error("database error: {0}")]
    Db(String),

    #[error("cancelled")]
    Cancelled,
}

impl From<PipelineError> for PyErr {
    fn from(e: PipelineError) -> PyErr {
        match e {
            PipelineError::Cancelled => PyKeyboardInterrupt::new_err("pipeline cancelled"),
            other => PyRuntimeError::new_err(other.to_string()),
        }
    }
}
```

### 10.3 Normal vs Error Shutdown

| Scenario | Trigger | Outcome |
|---------|---------|---------|
| **Normal completion** | FileScanner drops Sender after last file | Drop-sender propagates through all channels; DB Writer flushes final batch; scope exits cleanly |
| **Parse error — single file** | Exception inside rayon task | Task emits `ParsedFile(kind=Error)`; pipeline continues. Does **not** set cancellation token. |
| **Parser stage failure** | Unhandled error in parser coordinator | Cancellation token set; all stages drain and exit; no DB commit for in-flight batch |
| **Embed failure** | Provider API error after retries exhausted | Cancellation token set; DB Writer does not commit; cache unchanged |
| **DB Writer failure** | Constraint violation, disk full, connection reset | Transaction rolled back; cancellation token set; upstream stages drain |

### 10.5 PipelineStats

```rust
pub struct PipelineStats {
    pub files_scanned:              u64,  // FileScanner: total paths visited
    pub files_skipped:              u64,  // FileScanner: cache-hit skips
    pub files_deleted:              u64,  // FileScanner: deletion events emitted
    pub files_skipped_parse_error:  u64,  // Parser: files that failed to parse (non-fatal)
    pub chunks_parsed:              u64,  // Parser: total chunks produced
    pub chunks_skipped:             u64,  // Embed: bloom-filter hits (already embedded)
    pub embeddings_sent:            u64,  // Embed: chunks sent to provider
    pub batches_written:            u64,  // DB Writer: committed batches
    pub records_written:            u64,  // DB Writer: total records committed
}
```

---

## 11. Embedding Provider Integration

### 11.1 EmbeddingProvider Trait

```rust
pub trait EmbeddingProvider: Send + Sync {
    /// Embed a batch of text chunks. Returns one vector per input, in order.
    fn embed_batch(&self, texts: &[&str]) -> Result<Vec<Vec<f32>>, EmbedError>;

    /// Maximum chunks per single API call.
    fn max_batch_size(&self) -> usize;

    /// Recommended concurrent in-flight batches.
    fn recommended_concurrency(&self) -> usize { 1 }
}

pub struct OpenAiProvider   { client: reqwest::blocking::Client, cfg: OpenAiConfig }
pub struct VoyageAiProvider { client: reqwest::blocking::Client, cfg: VoyageAiConfig }
```

> **Blocking vs async:** The Embed stage runs in a `std::thread`, not a tokio task. `reqwest::blocking::Client` is used so HTTP calls block the Embed thread directly — no secondary tokio runtime needed inside the pipeline. `tokio` is still a dependency for the `lancedb` Rust SDK (DB Writer), but the two runtimes are isolated to their respective threads.

### 11.3 Retry & Rate-Limit Policy

```rust
pub struct RetryPolicy {
    pub max_attempts: u32,      // default: 5
    pub base_delay:   Duration, // default: 1 s
    pub max_delay:    Duration, // default: 60 s
    pub jitter:       bool,     // default: true
}
```

### 11.5 Batch Size

`batch_size` defaults to `null` (auto-detect), resolved to `provider.max_batch_size()` at runtime. When a user cap is set, it is clamped: `min(user_value, provider.max_batch_size())`.

---

## 12. DB Backend Integration

### 12.1 Backend Trait

```rust
pub trait DbBackend: Send + Sync {
    fn load_cache(&self)                                    -> Result<CacheSnapshot, PipelineError>;
    fn write_batch(&mut self, batch: &Batch)                -> Result<BatchResult, PipelineError>;
    fn delete_chunks_by_file_ids(&mut self, ids: &[u64])    -> Result<(), PipelineError>;
    fn trigger_compaction_if_needed(&mut self)              -> Result<bool, PipelineError>;
    fn run_compaction(&mut self)                            -> Result<(), PipelineError>;
}

struct DuckDbHnswBackend    { conn: duckdb::Connection }
struct DuckDbUSearchBackend { conn: duckdb::Connection, shards: Vec<USearchShard> }
struct LanceDbBackend       { table: lancedb::Table }
```

### DuckDB HNSW — Transaction Strategy

```sql
BEGIN TRANSACTION
  upsert_files_batch(files)
  DELETE FROM chunks WHERE file_id IN (modified_file_ids)
  INSERT chunks (batch via temp table)
  DROP INDEX hnsw_index  -- if batch >= 50 vectors
  insert_embeddings_batch(embeddings)
  RECREATE INDEX hnsw_index
COMMIT
cache.update(batch)
trigger_compaction_if_needed()
```

**Compaction:** Triggered post-pipeline. Threshold: dead-row ratio exceeds `compaction_dead_row_threshold` (default: 0.30). Mechanism: `EXPORT/IMPORT DATABASE` cycle ([PR #240](https://github.com/chunkhound/chunkhound/pull/240)).

### DuckDB + USearch — Transaction Strategy

```sql
BEGIN TRANSACTION (DuckDB)
  upsert_files_batch(files)
  DELETE FROM chunks WHERE file_id IN (modified_file_ids)
  INSERT chunks (batch)
COMMIT (DuckDB)

FOR each target shard:
  batch_insert_vectors(shard, vectors)

BackgroundRebuildCoordinator.notify_post_commit()
cache.update(batch)
trigger_compaction_if_needed()
```

### LanceDB — Transaction Strategy

```
FOR batch:
  merge_insert(files + chunks + embeddings)  -- one call per batch boundary (MVCC)
cache.update(batch)
trigger_compaction_if_needed()
```

MVCC provides native isolation. Compaction threshold: fragment count exceeds 100 → `optimize()` merge + version pruning. Unlike DuckDB, no connection gating required during compaction — MVCC allows reads to proceed against prior versions.

---

## 13. Configuration

### New Fields

| Field | Default | Env var |
|-------|---------|---------|
| `batch_record_min` | 100 | `CHUNKHOUND_INDEXING__BATCH_RECORD_MIN` |
| `batch_record_max` | 500 | `CHUNKHOUND_INDEXING__BATCH_RECORD_MAX` |
| `batch_time_window_seconds` | 30.0 | `CHUNKHOUND_INDEXING__BATCH_TIME_WINDOW_SECONDS` |
| `max_cache_mb` | 2048 | `CHUNKHOUND_INDEXING__MAX_CACHE_MB` |

### Deprecations

| Config | Action |
|--------|--------|
| `CHUNKHOUND_MP_START_METHOD` | Warn and ignore on next startup — spawn/fork distinction is no longer relevant |
| `--batch-size` (already deprecated) | Complete migration: wire `--embedding-batch-size` as the replacement |

### Net `.chunkhound.json` Diff

```json
{
  "indexing": {
    "max_concurrent": 8,
    "batch_record_min": 100,
    "batch_record_max": 500,
    "batch_time_window_seconds": 30.0,
    "max_cache_mb": 2048
  },
  "embedding": {
    "batch_size": null
  }
}
```

---

## 14. Provider Interface Diff

### Removed Methods

```python
# Replaced by upsert_files_batch
- insert_file(file: File) -> int
- insert_file_async(file: File) -> Coroutine[int]
- update_file(file: File) -> None

# Never used in main path — enforce batch contract
- insert_chunk(chunk: Chunk) -> int
- insert_embedding(embedding: Embedding) -> None

# Replaced by cache lookup
- get_file_by_path(path: str) -> Optional[File]
- get_chunks_by_file_id(file_id: int) -> list[Chunk]

# Transaction boundaries internalized to Rust DB Writer
- begin_transaction() -> None
- commit_transaction() -> None
- rollback_transaction() -> None
```

### New Methods (Python MCP / read path)

```python
+ def load_cache() -> CacheSnapshot:
      """Single bulk read at startup. Called after crash-recovery reconciliation."""

+ def trigger_compaction_if_needed() -> bool:
      """Each backend evaluates its own threshold. Returns True if compaction is needed."""

+ def get_compaction_status() -> CompactionStatus:
      """Returns current compaction metrics for observability."""
```

> **Python MCP search read path is unchanged.** Python's `DatabaseProvider` subclasses are retained for the read path (MCP search, regex search). The write path moves entirely to Rust. Phase 2 removes only the write-path Python code.

### Deleted Module

```
- chunkhound/services/serial_executor.py
  # ThreadPoolExecutor(max_workers=1) replaced by Rust DB Writer thread.
  # All callers migrated in Phase 1.
```

---

## 15. Failure & Recovery

### DuckDB HNSW Batch Failure

1. Entire batch rolls back (chunks + embeddings in same transaction)
2. If HNSW indexes were dropped, rollback handler recreates them
3. Cache unchanged
4. DB Writer retries with smaller batch via bisection to isolate problematic file
5. If retries exhausted: Err propagates, cancellation token set, pipeline exits

### DuckDB + USearch Batch Failure

- **DuckDB failure:** No shard writes attempted; no orphaned chunks. Cache unchanged.
- **Shard write failure after DuckDB commit:** `BackgroundRebuildCoordinator` reconciles on next maintenance cycle. Cache embeddings entry deferred until reconciliation confirms.

### LanceDB Batch Failure

MVCC rollback — no partial writes visible. Fragment not created. Cache unchanged. Retry safe and unconditional.

### Delete Batch Failure

1. Entire delete batch rolls back — no partial deletes visible in DB
2. Cache entries are *not* removed (cache update happens only on successful commit)
3. DB Writer retries with bisected batch
4. If retries exhausted: ghost entries remain in DB and cache until next successful run

> ❌ **Critical ordering:** `reconcile_crash_recovery()` MUST complete before `run_pipeline()` is called. The `crash_recovery_done=True` flag in the Rust boundary enforces this at runtime.

---

## 16. System Invariants

| # | Invariant | Violation consequence |
|---|-----------|----------------------|
| 1 | **Monotonic Cache** — Entries only added/updated on DB commit; never deleted mid-pipeline | FileScanner skips files deleted from cache but not from DB; ghost entries persist in search results |
| 2 | **Content-Addressed Dedup** — Chunks keyed by `content_hash`; identical content across files shares one embedding record | Duplicate embeddings bloat the DB and waste provider API calls |
| 3 | **Atomic Cache Consistency** — A record is either fully committed (chunks + embeddings + cache) or absent from all three | Search returns chunks with missing embedding vectors; semantic search quality degrades |
| 4 | **No Reads During Writes** — DB Writer holds only write operations; reads served from cache by upstream stages | Re-introduces serialization; parse workers queue on DB |
| 5 | **Batch Contract** — Every DB operation is a set operation; no single-row inserts or reads in the hot path | O(files) transactions instead of O(batches); compaction debt at per-file rate |
| 6 | **Write Batching Minimizes Read Degradation** — Pipeline never commits single-row writes | LanceDB fragment explosion; DuckDB dead-row accumulation; read latency degrades unboundedly |
| 7 | **Compaction Maintains Read Performance** — Three triggers: post-pipeline threshold, `repack` CLI, MCP idle period | Unbounded read latency degradation; HNSW indexes traverse dead nodes |
| 8 | **Writes and Reads Share a Budget** — Batch size, commit frequency, and compaction trigger threshold form a closed system | Tuning one parameter without adjusting others breaks the performance contract |
| 9 | **Parser Threads Are Cache-Free** — Rayon tasks do not read or write `CacheSnapshot` | Data races cause corrupt skip decisions or double-indexed chunks |
| 10 | **Sender Dropped Before Thread Exit** — Each stage drops its output `Sender` before returning; Embed flushes its in-progress batch first | Downstream stage blocks on `recv()`; pipeline deadlocks |
| 11 | **CacheSnapshot Is Worktree-Scoped** — One `CacheSnapshot` per `run_pipeline()` call; never shared across different root paths | Path collisions across worktrees; FileScanner mis-identifies files |
| 12 | **Parse Errors Are Non-Fatal** — A parse exception for one file must not abort the pipeline | A single malformed file cancels the entire pipeline — a strict resilience regression |

---

## 17. Build & Packaging

### pyproject.toml Changes

```toml
[build-system]
requires = ["maturin>=1.5,<2.0"]
build-backend = "maturin"

[tool.maturin]
features = ["pyo3/extension-module"]
python-source = "python"
module-name = "chunkhound_core"
```

### Cargo.toml (chunkhound-core crate)

```toml
[package]
name = "chunkhound-core"
version = "0.1.0"
edition = "2021"

[lib]
name = "chunkhound_core"
crate-type = ["cdylib", "rlib"]   # rlib required for `cargo test` — cdylib alone cannot produce a test binary

[dependencies]
pyo3        = { version = "0.21", features = ["extension-module", "abi3-py310"] }
crossbeam   = "0.8"
rayon       = "1.10"
tree-sitter = "0.24"
walkdir     = "2"
ignore      = "0.4"
fastbloom   = { version = "0.7", features = ["serde"] }
xxhash-rust = { version = "0.8", features = ["xxh3"] }
thiserror   = "1"
serde       = { version = "1", features = ["derive"] }
serde_json  = "1"
duckdb      = { version = "1", features = ["bundled"] }
lancedb     = "0.14"
tokio       = { version = "1", features = ["rt-multi-thread"] }
reqwest     = { version = "0.12", features = ["blocking", "json"] }

tree-sitter-python     = "0.25"
tree-sitter-javascript = "0.25"
tree-sitter-typescript = "0.23"
tree-sitter-rust       = "0.24"
tree-sitter-go         = "0.25"
tree-sitter-java       = "0.23"
tree-sitter-cpp        = "0.23"
tree-sitter-c          = "0.24"
# … (remaining 20+ grammars follow the same pattern)
```

### CI Changes

| Step | Change |
|------|--------|
| Install Rust toolchain | Add `rustup toolchain install stable` to CI setup |
| Build | Replace `uv build` with `maturin build --release` |
| Dev install | `maturin develop` instead of `pip install -e .` |
| Lint | Add `cargo clippy -- -D warnings` |
| Tests | Add `cargo test` before `uv run pytest` |
| Cross-compile | Use `maturin build --target x86_64-pc-windows-msvc` for Windows wheels |

maturin produces platform-specific wheels. The `abi3-py310` stable ABI produces a single wheel for all Python ≥ 3.10.

---

## 18. Migration Phases

### Phase 0 — DB Writer Only (lowest-risk entry point)

Python remains the orchestrator (file scanning, parsing, embedding unchanged). After assembling a batch, it calls into the Rust DB Writer via a PyO3 `#[pyclass]` object instead of `SerialDatabaseProvider`.

**What Phase 0 delivers without touching the pipeline:**

- Temp-table bulk chunk insert (250× vs row-by-row)
- Unconditional HNSW drop/recreate for large batches (10–20× speedup)
- WAL checkpoint management via Rust connection ownership
- PR #240 3-phase compaction protocol in Rust
- Two-signal fragmentation detection (`free_ratio` + `row_waste_ratio`)

```python
import chunkhound_native
self._rust_writer = chunkhound_native.RustDbWriter(db_config.to_dict())
self._rust_writer.open()

result = self._rust_writer.write_batch({
    "files": [
        {
            "existing_file_id": file.id,         # None if new
            "path":             str(file.path),
            "mtime":            file.modified_time.timestamp(),
            "size_bytes":       file.size,
            "content_hash":     file.content_hash,
            "language":         file.language,
            "chunks": [
                {
                    "chunk_type":   chunk.chunk_type,
                    "symbol":       chunk.symbol,
                    "language":     chunk.language,
                    "code":         chunk.code,
                    "content_hash": chunk.content_hash,
                    "start_line":   chunk.start_line,
                    "end_line":     chunk.end_line,
                    "vector":       embedding_vectors.get(chunk.id),  # list[float] or None
                    "provider":     embed_config.provider,
                    "model":        embed_config.model,
                }
                for chunk in file_chunks
            ],
        }
    ],
    "delete_paths": list(deleted_paths),
})
# Update Python file cache with returned IDs
for file_rec, file_id in zip(batch_items, result["file_ids"]):
    self._file_cache[file_rec.path] = FileEntry(id=file_id, ...)

# End of session
needs_compact = self._rust_writer.needs_compaction()
self._rust_writer.close()
if needs_compact:
    self._gate_mcp_connections()          # PR #240 connection gate
    self._rust_writer.run_compaction()    # 3-phase swap
    self._restore_mcp_connections()
```

### Phase 1 — Full Rust Pipeline

> **Scope:**
> - Add `content_hash TEXT` (nullable) column to `chunks` table — migration script backfills existing chunks
> - Build `chunkhound-core/` Rust crate: all four stages, `EmbeddingProvider` trait + OpenAI/VoyageAI impls, `DbBackend` trait + all backend impls
> - Wire `maturin` into `pyproject.toml`; implement PyO3 boundary (`run_pipeline`, `run_compaction`)
> - Feature-flagged via `CHUNKHOUND_USE_RUST_PIPELINE=1`; Python pipeline stays as fallback during validation
> - Parallel validation available via `CHUNKHOUND_VALIDATE_PARALLEL=1`
> - Delete `serial_executor.py` and all callers in the Python path
>
> **Rollback:** Unset `CHUNKHOUND_USE_RUST_PIPELINE`; Python pipeline runs unchanged.

**Phase 1 is the complete deliverable.** Both embedding and DB are native Rust from day one — no callbacks, no Python 3.14 requirement. Phase 2 is cleanup only.

### Phase 2 — Retire Python Pipeline & Provider Code

> **Scope:**
> - Remove the `CHUNKHOUND_USE_RUST_PIPELINE` feature flag — Rust pipeline is the only path
> - Delete Python pipeline code: `indexing_coordinator.py`, `openai_provider.py`, `voyageai_provider.py` (write-path copies)
> - Remove `ProcessPoolExecutor` / `ThreadPoolExecutor` parsing code
> - Remove single-op provider methods from `DatabaseProvider` and all implementations
> - Python `DatabaseProvider` protocol retains only read methods: `search_semantic`, `search_regex`, `search_text`, `get_stats`, `get_file_by_path`, `health_check`

---

## 19. Testing Strategy

### Rust Unit Tests

```rust
#[cfg(test)]
mod tests {
    #[test] fn channel_backpressure() { /* bounded channel blocks at capacity */ }
    #[test] fn scanner_emits_deletes() { /* paths in cache but absent from walk → Deleted */ }
    #[test] fn parser_isolates_errors() { /* bad file → Error marker, other files continue */ }
    #[test] fn bloom_filter_round_trip() { /* serialize, deserialize, no false negatives */ }
    #[test] fn drop_sender_propagates_shutdown() { /* all downstream stages exit cleanly */ }
    #[test] fn cache_files_released_after_scanner() { /* Opt 4 — no concurrent reader */ }
}
```

### Python Integration Tests

| Test file | Coverage |
|-----------|----------|
| `tests/test_smoke.py` | Full index + search round trip — **MANDATORY before every commit** (unchanged) |
| `tests/test_pipeline.py` (new) | Pipeline parity: compare Rust and Python pipeline outputs on the same fixture repo |
| `tests/test_rust_boundary.py` (new) | PyO3 boundary: correct error propagation, stats dict schema, `crash_recovery_done` enforcement |
| `tests/test_rust_db_writer.py` (new) | `RustDbWriter` Python API, error propagation, Rust-writes-Python-reads smoke |

### Mandatory Checks

```bash
cargo test                                     # Rust unit tests
cargo clippy -- -D warnings                    # Rust lint
uv run pytest tests/test_smoke.py -v -n auto   # smoke — MANDATORY before commits
uv run pytest tests/ -v                        # full suite — MANDATORY before PR push
```

### DB Backend Contract Tests (Macro)

```rust
macro_rules! db_backend_contract_tests {
    ($mod_name:ident, $create:expr) => {
        mod $mod_name {
            use super::*;
            fn backend() -> Box<dyn DbBackend> { $create }

            #[test] fn open_close_idempotent() { /* open() twice must not corrupt schema */ }
            #[test] fn write_batch_assigns_sequential_ids() { /* file_ids.len() == files.len() */ }
            #[test] fn write_batch_upserts_on_conflict() { /* same path → same file_id */ }
            #[test] fn delete_chunks_cascades_to_embeddings() { /* 5 chunks → 0 after delete */ }
            #[test] fn ensure_embedding_table_is_idempotent() { /* calling twice must not error */ }
            #[test] fn needs_compaction_false_on_fresh_db() { /* empty DB must not trigger */ }
            #[test] fn delete_files_removes_record() { /* n == 1 */ }
        }
    };
}

db_backend_contract_tests!(
    duckdb_hnsw,
    { Box::new(DuckDbHnswBackend::new_in_memory(&DuckDbConfig::for_testing())) }
);
```

---

## 20. Module Structure

```
chunkhound/              # existing Python package — unchanged for MCP / CLI / config
├── parsers/             # stays — used for MCP, non-indexing paths
├── services/
│   ├── indexing_coordinator.py  # feature-flagged; retired in Phase 2
│   ├── serial_executor.py       # DELETED in Phase 1
│   └── pipeline_bridge.py      # NEW — Python shim: feature flag + crash_recovery check
├── providers/           # embedding providers — retained as reference until Phase 2
└── …

chunkhound-core/         # NEW Rust crate
├── Cargo.toml
└── src/
    ├── lib.rs           # PyO3 module entry — #[pymodule], #[pyfunction] exports
    ├── pipeline.rs      # run_pipeline_inner, std::thread::scope orchestration
    ├── scanner.rs       # FileScanner — walkdir + ignore crate
    ├── parser.rs        # Parser stage — rayon + tree-sitter dispatch
    ├── embed/
    │   ├── mod.rs       # embed_stage() — batching, bloom check, retry loop
    │   ├── provider.rs  # EmbeddingProvider trait
    │   ├── openai.rs    # OpenAiProvider (reqwest blocking)
    │   ├── voyageai.rs  # VoyageAiProvider (reqwest blocking)
    │   └── retry.rs     # embed_with_retry(), RetryPolicy, backoff()
    ├── writer.rs        # DB Writer stage — batching + DbBackend dispatch
    ├── cache.rs         # CacheSnapshot, FileEntry, early-release logic
    ├── db/
    │   ├── mod.rs       # DbBackend trait + create_backend() factory
    │   ├── duckdb.rs    # DuckDbHnswBackend + DuckDbUSearchBackend
    │   └── lancedb.rs   # LanceDbBackend (tokio runtime scoped to this thread)
    ├── types.rs         # FileEvent, ParsedFile, EmbeddedFile, PipelineStats
    └── error.rs         # PipelineError, PyErr conversions
```

---

## 21. Future: Worktree Support

Git worktrees allow multiple working directories attached to the same repository object store. Two indexing models:

| Model | Description | Stoppers in current design |
|-------|-------------|---------------------------|
| **Option A — Independent DB per worktree** | Each worktree has its own `.chunkhound/db/`. ChunkHound treats each worktree as an independent project. | **None.** `run_pipeline(root=worktree_path, ...)` already parameterises the root. No design changes needed. |
| **Option B — Shared DB, cross-worktree search** | All worktrees feed one index. Queries can be scoped to a worktree or span all. | Two design decisions create friction (see below). |

### Friction Points for Option B

1. **Schema lacks a worktree dimension** — The `files` table stores paths with no `worktree_id`. In a shared DB the same repo-relative path (e.g. `src/main.py`) collides across worktrees. *Mitigation now:* reserve `worktree_id` as a nullable column from day one (`NULL` = "main worktree"). Zero cost to current implementation.

2. **`cache.files` is keyed by bare path** — In a shared-cache, multi-worktree model the key would need to be `(worktree_root, path)`. *Mitigation now:* document and enforce that `CacheSnapshot` is worktree-scoped (Invariant #11).

3. **DuckDB single-writer constraint** — Concurrent indexing of two worktrees into a shared DuckDB would serialize at the connection level. Not a correctness issue — pipelines queue. LanceDB (MVCC) is immune.

4. ✅ **Bloom filter is already worktree-agnostic** — Keyed on `(content_hash, provider, model)` — no path, no worktree. Shared chunk content across worktrees reuses embeddings automatically.

> **Option A (independent DBs) is free today.** Option B (shared DB) requires two low-cost guards now to avoid painful migrations later: (1) reserve `worktree_id` as a nullable column, (2) enforce `CacheSnapshot` as worktree-scoped.

---

## 22. DB Writer Refactor to Rust — Extended Design

### 22.1 The DbBackend Trait (Full)

```rust
/// Fully abstract — every backend must implement every method.
/// Object-safe: no associated types, no generic methods.
/// All methods are synchronous; async SDKs bridge via rt.block_on() internally.
pub trait DbBackend: Send {
    fn open(&mut self)  -> Result<(), DbError>;
    fn close(&mut self) -> Result<(), DbError>;

    fn load_cache_data(&mut self)
        -> Result<(HashMap<PathBuf, FileEntry>, u64), DbError>;

    fn write_batch(&mut self, batch: &DbWriterBatch)
        -> Result<BatchResult, DbError>;

    fn delete_chunks_by_file_ids(&mut self, file_ids: &[u64])
        -> Result<u64, DbError>;

    fn delete_files(&mut self, paths: &[&str])
        -> Result<u64, DbError>;

    fn needs_compaction(&mut self) -> Result<bool, DbError>;
    fn run_compaction(&mut self)   -> Result<CompactionResult, DbError>;

    fn ensure_embedding_table(&mut self, dims: u32) -> Result<(), DbError>;
}
```

The trait is deliberately **object-safe**: no associated types, no generic methods. This allows the pipeline to hold a `Box<dyn DbBackend>` and swap backends at runtime without touching any other code. All methods are synchronous — async SDKs bridge via `rt.block_on()` internally.

### 22.2 Backend Factory

```rust
pub fn create_backend(cfg: &DbConfig) -> Box<dyn DbBackend> {
    match cfg.backend.as_str() {
        "duckdb" | "duckdb_hnsw" => Box::new(DuckDbHnswBackend::new(cfg)),
        "lancedb"                => Box::new(LanceDbBackend::new(cfg)),
        // "postgres"            => Box::new(PostgresBackend::new(cfg)),  ← future
        other => panic!("Unknown DB backend: {other}"),
    }
}
```

> **Why not an enum?** An enum requires adding a variant and a match arm to every method whenever a new backend is introduced. With `Box<dyn DbBackend>`, a new backend is fully self-contained in its own file. The ~3 ns vtable overhead per batch commit is unmeasurable against a commit that takes tens of milliseconds.

### 22.3 Method Reference

| Method | Called when | DuckDB note | LanceDB note |
|--------|-------------|-------------|--------------|
| `open` | Once, before pipeline starts | Loads VSS extension, runs `CREATE TABLE IF NOT EXISTS` for all tables | Opens Arrow connection; tables created lazily on first write |
| `close` | Once, after all threads exit | Forces WAL `CHECKPOINT` before dropping connection | No explicit checkpoint needed (MVCC) |
| `load_cache_data` | Once, before pipeline starts | Single bulk `SELECT` over `files`; sums embedding counts | Reads files and chunks tables |
| `write_batch` | Each batch flush (100–500 records or 30 s) | Upserts files → bulk-inserts chunks via temp table → upserts embeddings; drops/recreates HNSW for ≥50 vectors | Single `merge_insert` upsert on `(file_id, start_line, end_line)` |
| `delete_chunks_by_file_ids` | Before `write_batch` for modified files | Deletes from `chunks` and all `embeddings_N` tables within same transaction | Two sequential `merge_insert` deletes (MVCC safe) |
| `delete_files` | When Scanner sees a deleted path | Cascade-deletes file → chunks → embeddings | Deletes from files and chunks tables |
| `needs_compaction` | After every batch commit | Checks `effective_waste = max(free_ratio, row_waste_ratio)` ≥ threshold AND reclaimable ≥ `compaction_min_size_mb` | Counts write batches since last compaction; returns `true` when count ≥ fragment threshold (default 100) |
| `run_compaction` | Post-pipeline (never mid-run) | 3-phase atomic swap with intent-file crash recovery | Calls `table.optimize(OptimizeAction::All)` |
| `ensure_embedding_table` | Lazily on first batch with a new vector dimension | Creates `embeddings_{dims}` table + HNSW index; idempotent; cached in `HashSet<u32>` | **No-op.** Arrow schema encodes dims at table creation time |

### 22.4 The Batch Accumulator

```rust
pub struct DbWriterBatch {
    pub files:        Vec<BatchFileRecord>,
    pub delete_paths: Vec<String>,
    /// Running total of chunks — maintained incrementally for O(1) should_flush()
    pub record_count: usize,
    /// Running total of embedding vectors — kept separately because HNSW drop/recreate
    /// decision (Invariant 14) depends on vector count alone, not total chunk count
    pub vector_count: usize,
    /// Wall-clock time when first record was added — required for 30-second time-window flush
    pub started_at: std::time::Instant,
}

pub struct BatchResult {
    /// Database-assigned IDs for each file, in the same order as batch.files.
    pub file_ids: Vec<u64>,
    /// Number of embedding rows inserted or upserted across all embeddings_N tables.
    pub embeddings_written: u64,
}
```

### 22.5 DuckDB Backend — HNSW Index Lifecycle

DuckDB's VSS HNSW index cannot be updated inside an open transaction. Required protocol (unconditional for batches ≥ 50 vectors):

1. Discover all HNSW indexes via `duckdb_indexes()` and save their `CREATE INDEX` DDL
2. Drop all HNSW indexes (*before* opening the transaction)
3. `BEGIN TRANSACTION` — delete old chunks, upsert files, insert chunks, upsert embeddings → `COMMIT`
4. Recreate HNSW indexes from saved DDL (*after* the commit)
5. `CHECKPOINT` to flush the WAL

> ⚠️ **Invariant 14:** HNSW drop happens *before* `BEGIN TRANSACTION`. HNSW recreate happens *after* `COMMIT`. Placing either step inside the transaction causes a DuckDB assertion failure.

### 22.5 DuckDB Compaction — Two-Signal Detection + 3-Phase Atomic Swap

DuckDB accumulates two independent kinds of wasted space:

- **WAL/checkpoint bloat** (`free_ratio`): blocks freed by `CHECKPOINT` but not yet reused
- **Deletion bloat** (`row_waste_ratio`): partially-deleted row groups still occupy their full block

`needs_compaction()` triggers only when `effective_waste = max(free_ratio, row_waste_ratio)` exceeds `compaction_threshold` *and* reclaimable bytes exceed `compaction_min_size_mb`.

`run_compaction()` 3-phase atomic swap:

1. Preflight: verify ≥ 3× DB size free disk space
2. Snapshot HNSW DDL from `duckdb_indexes()`
3. `CHECKPOINT` on live connection; close connection
4. Write `"pre-swap"` intent file (fsync'd) → rename live DB to `.duckdb.old`
5. `EXPORT DATABASE` to Parquet in temp directory
6. Write `"phase1"` intent → `IMPORT DATABASE` from Parquet; rebuild HNSW; `CHECKPOINT`
7. Write `"phase2"` intent → rename new file to active DB path
8. Remove intent file; delete `.duckdb.old`

> ⚠️ **Invariant 17 — Crash recovery:** On `open()`, if a `.swap_intent` file exists, the backend reads it and recovers before accepting any writes: `"pre-swap"` → original untouched, delete intent; `"phase1"` → rename `.duckdb.old` back; `"phase2"` → new DB already in place, delete `.duckdb.old` and intent. Without this guard, a crash mid-rename silently discards the entire index.

### 22.6 LanceDB Backend

LanceDB's Rust SDK is fully async. The LanceDB backend encapsulates a `tokio::runtime::Runtime` constructed in `LanceDbBackend::new()` and scoped to the DB Writer thread. Every SDK call is wrapped in `rt.block_on(...)`.

```rust
pub struct LanceDbBackend {
    rt:           tokio::runtime::Runtime,   // isolated to DB Writer thread
    conn:         Option<lancedb::Connection>,
    chunks_table: Option<lancedb::Table>,
    db_path:      PathBuf,
    cfg:          LanceDbConfig,
    write_count:  u64,
}
```

> **Invariant 16:** `LanceDbBackend` holds its own `tokio::runtime::Runtime`, constructed with `Runtime::new()`. It is never shared with the Embed stage or the Python event loop. This isolation ensures the blocking bridge (`rt.block_on`) cannot deadlock a shared runtime.

### 22.10 New Invariants (13–17)

| # | Invariant | Violation consequence |
|---|-----------|----------------------|
| 13 | **`ensure_embedding_table` runs outside the batch transaction** — DuckDB DDL commits implicitly | Unintended mid-transaction commit |
| 14 | **HNSW drop before `BEGIN`; recreate after `COMMIT`** — unconditional for batches ≥ 50 vectors | Assertion failure inside DuckDB VSS extension; DB Writer thread panics |
| 15 | **Concrete backends are `pub(crate)` only** — only trait + factory + shared types exported from `db/mod.rs` | Enforced by Rust visibility rules |
| 16 | **`LanceDbBackend` owns its own `tokio::Runtime`** — never shared with Embed or Python event loop | `block_on` deadlocks when called from within an async context |
| 17 | **Compaction crash recovery via intent file** — `open()` checks for `.swap_intent` before accepting writes | Crash mid-rename creates empty database, silently discarding entire index |

### 22.11 Testing

#### Frameworks

No external Rust test framework is needed — built-in `#[test]` and `#[cfg(test)]` cover everything. Two dev-only crates are added (not shipped in the wheel):

| Crate | Purpose |
|-------|---------|
| `tempfile = "3"` | Temp directories for compaction intent-file tests (real file renames) |
| `rstest = "0.21"` *(optional)* | Parameterised tests, e.g. multiple `(vector_count, expect_drop)` inputs |

Python boundary tests use the existing `pytest` setup — no new Python framework.

#### What PR #303 Already Provides

PR #303 (*feat/rust-native-scanner*) lands before DB Writer work starts and gives:

- `Cargo.toml` + `Cargo.lock` committed at repo root
- `dtolnay/rust-toolchain@stable` in the `tests` CI job
- `actions/cache@v4` for Cargo artifacts (keyed on `Cargo.lock`)
- `maturin develop` running before `pytest` — so `import chunkhound_native` works in tests
- `Makefile` targets: `make dev` runs `maturin develop` + smoke tests

**Still needed on top of PR #303:**

1. Add `"rlib"` to `crate-type` — already fixed above; `cargo test` cannot link a `cdylib`
2. Add `duckdb = { version = "1", features = ["bundled"] }`, `thiserror`, `tempfile` to `Cargo.toml`
3. Add a new `rust-tests` CI job that runs `cargo clippy` + `cargo test`

#### Cargo.toml Changes (on top of PR #303)

```toml
[lib]
name       = "chunkhound_native"
crate-type = ["cdylib", "rlib"]    # was ["cdylib"] — rlib needed for cargo test

[dependencies]
# existing:
pyo3   = { version = "0.22", features = ["extension-module", "abi3-py310"] }
ignore = "0.4"
# new:
duckdb    = { version = "1", features = ["bundled"] }
thiserror = "2"

[dev-dependencies]
tempfile = "3"
rstest   = "0.21"   # optional
```

> **Note:** `duckdb` with `features = ["bundled"]` compiles DuckDB from C source (~2–3 min cold, ~20 s cached via `actions/cache@v4`). No additional caching config required — PR #303 already caches `target/`.

#### CI Changes (on top of PR #303)

```yaml
# New job — runs in parallel with existing `tests` job
rust-tests:
  runs-on: ubuntu-latest
  timeout-minutes: 20
  steps:
    - uses: actions/checkout@v6
    - uses: dtolnay/rust-toolchain@stable
      with:
        components: clippy
    - uses: actions/cache@v4
      with:
        path: |
          ~/.cargo/registry
          ~/.cargo/git
          target/
        key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}
    - name: Cargo clippy (zero warnings)
      run: cargo clippy --all-targets -- -D warnings
    - name: Cargo test
      run: cargo test   # ~3 min cold; ~20 s cached
```

The existing `tests` job already has Rust toolchain + `maturin develop` from PR #303. One extra step added after `maturin develop`:

```yaml
- name: Verify Rust extension exports RustDbWriter
  run: uv run python -c "from chunkhound_native import RustDbWriter"
```

| CI job | Runs on | Time |
|--------|---------|------|
| `rust-tests` *(new)* | ubuntu-latest | Cold ~3 min · Cached ~30 s |
| `tests` *(PR #303 already modified)* | ubuntu, macos, windows | +20 s vs today (cached) |

#### Test Locations

| Location | Covers | Run command |
|----------|---------|-------------|
| `db/tests.rs` — contract macro | All 9 `DbBackend` methods per backend | `cargo test db::` |
| `db/duckdb_tests.rs` — DuckDB-specific | HNSW lifecycle (Inv 13, 14), compaction, intent-file crash recovery (Inv 17) | `cargo test duckdb::` |
| `writer.rs` | `DbWriterBatch::should_flush`, `needs_hnsw_drop_recreate`, `clear()` | `cargo test writer::` |
| `tests/test_rust_db_writer.py` — PyO3 boundary | `RustDbWriter` API, error propagation, Rust-writes-Python-reads smoke | `uv run pytest tests/test_rust_db_writer.py -v` |

> **Most important test:** `test_smoke_index_and_query` — writes via `RustDbWriter`, reads via Python `DuckDBProvider`. Catches schema drift between the Rust write path and Python read path.

#### Local Dev Workflow

```bash
# First-time setup
uv sync --locked
make dev                             # maturin develop + smoke (Makefile from PR #303)

# Rust-only iteration (fast)
cargo test db::duckdb_hnsw
cargo test writer::
cargo clippy -- -D warnings

# Python boundary tests
uv run pytest tests/test_rust_db_writer.py -v

# Full smoke before every commit touching the Rust DB layer
cargo test
uv run pytest tests/test_smoke.py tests/test_rust_db_writer.py -v -n auto

# Full suite before pushing to PR
cargo test
uv run pytest tests/ -v
```

---

## References

| Resource | Path / Link |
|----------|-------------|
| Source doc 1: Indexing Pipeline Architecture Plan (2026-05-04) | `docs/superpowers/specs/Indexing_Pipeline_Architecture_Plan.html` |
| Source doc 2: Rust + PyO3 Indexing Pipeline (2026-05-12) | `docs/superpowers/specs/2026-05-12-rust-pyo3-pipeline-design.html` |
| GitHub Issue #262 (high-level design) | [chunkhound/chunkhound#262](https://github.com/chunkhound/chunkhound/issues/262) |
| PR #240 — compaction / intent-file crash recovery | [chunkhound/chunkhound#240](https://github.com/chunkhound/chunkhound/pull/240) |
| `serial_executor.py:93` — root cause (to be deleted) | `chunkhound/services/serial_executor.py` |
| `indexing_coordinator.py` — primary refactor target | `chunkhound/services/indexing_coordinator.py` |
| `duckdb_provider.py:457–472` — chunks schema (content_hash migration) | `chunkhound/providers/database/duckdb_provider.py` |
| `database_provider.py` — interface to be updated | `chunkhound/interfaces/database_provider.py` |
| PyO3 documentation | [pyo3.rs](https://pyo3.rs) |
| maturin documentation | [maturin.rs](https://www.maturin.rs) |

---

*Unified design 2026-05-13 · Supersedes Indexing_Pipeline_Architecture_Plan.html (2026-05-04) and 2026-05-12-rust-pyo3-pipeline-design.html · Do not modify source documents.*
