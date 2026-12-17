# DB-Only Code Research — Design

> ## ⚠️ WORK IN PROGRESS — NOT READY FOR IMPLEMENTATION
>
> This page records an **in-progress design discussion**, not an approved
> plan. Sections are still moving, the open questions below are unresolved,
> and the failure-detection / testing / rollout plan is not written yet.
> **Do not implement from this page.** Wait for an approved spec.

Status: **Draft** — last updated 2026-12-16

## Why

Today `code_research` assembles its evidence by **reading source files from disk**. Every retrieval hit is turned back into text through `resolve_source_text()` (`chunkhound/services/research/shared/file_reader.py:30`), which resolves a path against `provider.get_base_directory()` and calls `Path.read_text()`. Chunk positions are then re-guessed by `expand_to_natural_boundaries()` (`chunk_range.py:22`), and imports are re-extracted at query time by `ImportContextService`, which runs tree-sitter during synthesis.

That works only while the repository sits next to the database. The primary driver for this design is **distributed/shared indexes**: a `chunks.db` shipped, downloaded, or mounted on a machine that never had the repository (CI artifacts, shared team indexes, multi-repo agents). In that setting the working tree is absent, so the research pipeline has no evidence at all.

This design makes the database self-sufficient: **indexing persists everything research needs, and research never opens a file.**

## Goals

- `code_research` runs with **no source code present** — DB only, for every consumer, in every mode.
- Answers reproduce code **literally**: snippets match the indexed revision byte-for-byte, with correct line ranges.
- No re-embedding and no extra parse pass at index time.
- Behaviour is identical whether or not the repository happens to sit next to the database.

## Non-goals

- **Git-history research** (`commit_range`, `commit_hash`, `last_n_commits`) keeps reading git object blobs. Its storage is bounded by history size, not repo size, and deserves its own spec. The contract below is written so it can be layered on later.
- **Web/transient sources** (`fetchurl`, `websearch`) are unchanged — they already store their own corpus and take the `BudgetedSourceExcerpt` path.
- **Semantic search is unchanged.** See [Semantic search](#semantic-search-unchanged).
- Backward compatibility. This ships with a mandatory re-index.

## The contract

**New invariant:** research never reads the filesystem. No `Path.read_text`, no `get_base_directory()`, no parser invocation at query time. The database is the sole source of truth for one indexed revision.

Four seams leak source today; each gets exactly one replacement:

| Seam | Today | After |
|---|---|---|
| `resolve_source_text` (`file_reader.py:30`) | transient store → `Path.read_text` | `SourceStore` (DB only) |
| `expand_to_natural_boundaries` (`chunk_range.py:22`) | indentation/brace heuristics at query time | stored symbol extents |
| `ImportContextService.get_file_imports` | tree-sitter re-parse during synthesis | stored `kind='import'` rows |
| `provider.get_base_directory()` | filesystem root | deleted |

**Scope of the change:** the **Rust indexing flow only**. The Python indexing flow is deleted before this work starts; Rust owns diff, scheduling, embedding, and all writes. Parsing stays in Python (see [Decisions](#decisions)).

## Data model

Four columns on `files`, two new tables. `chunks` and the `embeddings_<dims>` tables are **not modified**, so no re-embedding is involved.

### `files` — new columns

| Column | Type | Why |
|---|---|---|
| `byte_size` | INTEGER | budget pre-check without loading the blob |
| `line_count` | INTEGER | bounds-check every line range |
| `encoding` | TEXT | `utf-8` / `utf-8-sig` / `utf-16` |
| `blob_state` | TEXT | `complete` / `absent` — makes an incomplete index detectable instead of silent |

### Why the source lives in its own table (not on `files`)

It is technically possible to put `content` on `files` instead of adding a second table. It is not advisable, and the reason is **write amplification**, not query cost.

DuckDB has no partial-row update: an `UPDATE` writes a new row version of the **whole row**. If `content` lived on `files`, every metadata-only touch would rewrite that file's source text. And `files` is touched constantly:

| Path | What it does | Frequency |
|---|---|---|
| `write.rs:61,81` | `UPDATE files SET size, modified_time, content_hash, language, skip_reason, updated_at WHERE id` | every successful file write |
| `write.rs:440,469` | `UPDATE files SET modified_time = NULL, content_hash = NULL WHERE id/path IN (...)` | every changed/deleted file |
| `refresh_file_mtimes` (`rust_incremental_precheck.py:154`) | bulk `UPDATE files SET modified_time` for files **confirmed unchanged by hash** | every incremental run, for essentially every file |

That third path is decisive. Its purpose is *"store the current mtime of files whose bytes were just confirmed unchanged by hash, so the next run does not hash them again."* It is a no-op-shaped run — and with the blob inlined, a no-op re-index of this repository would rewrite all 14.4 MB of source text. That cost scales with corpus size and is paid on runs that today write almost nothing.

**What does not save it:** *"DuckDB is columnar, so scanning `files` will not read the blob."* True — but that is a **read** argument. Reads are already fine; writes are the problem.

**Where the split line is drawn:** *columns the differ reads every run* vs *bytes that change only when the file changes*.

- `byte_size`, `line_count`, `encoding`, `blob_state` → on **`files`**. Cheap metadata; the differ and the budget pre-check genuinely need it in the hot row.
- `content` (BLOB), `line_starts`, `content_hash` → in **`file_contents`**. Written exactly once per parse, then untouched until the file changes.

**Honest counterpoints:**

- A file row *can* exist without a blob row. That is why `blob_state` exists — but with inlining, a `NULL content` would be equally detectable, so **atomicity is a wash, not a win** for the separate table.
- It costs one extra lookup per file in research. `file_id` is already known from `chunks`, so it is a primary-key probe, not a join.
- One fewer table would mean simpler compaction and cascade — and `compaction.rs` is already the highest-risk part of this change.
- **LanceDB:** `files` is a fixed PyArrow schema with a `select ... from files` shim (`lancedb_provider.py:2459`) that parses the requested column list. Adding a BLOB to `files` would touch that translation path as well; a separate table leaves `files`'s schema untouched for every existing reader.


### `file_contents` — revision-exact source

```
file_id      INTEGER PRIMARY KEY REFERENCES files(id) ON DELETE CASCADE
content      BLOB NOT NULL        -- raw bytes, exactly as parsed
line_starts  INTEGER[] NOT NULL   -- byte offset of each line start
content_hash TEXT NOT NULL        -- must equal files.content_hash
```

Bytes plus a line-offset index, rather than a decoded `TEXT` column, is what makes literal reproduction honest: line *N* maps to a byte range deterministically, so a slice cannot drift on `\r\n`, BOMs, or undecodable bytes — the three things a fresh disk read gets to decide differently today. The denormalised `content_hash` makes a mismatch against `files` detectable as corruption.

### `code_symbols` — the structural manifest

```
id          INTEGER PRIMARY KEY
file_id     INTEGER REFERENCES files(id) ON DELETE CASCADE
parent_id   INTEGER REFERENCES code_symbols(id)  -- enclosing symbol, NULL at top level
symbol      TEXT
kind        TEXT      -- function | method | class | import | module_constant | ...
start_line  INTEGER   -- true AST extent, may start above the chunk (decorators/docstring)
end_line    INTEGER
depth       INTEGER
```

This table is what replaces the guessing. It is **not** derivable from `chunks`: chunks are embedding-granularity slices that may begin mid-function and are size-capped, while `code_symbols` records the parser's actual node extents — including decorator lines above a definition and the enclosing class.

Imports live here too, as `kind='import'` rows carrying the statement text. One manifest, one cascade, one migration.

**Query-time resolution:** smallest `code_symbols` row that fully contains the chunk range → widen to parent if the chunk covers most of it → expand the top edge over decorators.

**Index-size impact** (measured on this repository): text 14.4 MB, manifest ≈ 2–4 MB, against a 532 MB index already dominated by vectors — **under 4% growth at zero embedding cost.**

## Flow: indexing

The handoff to the Python parse callback grows by two fields. The bytes returned are the ones the worker already read to parse, so there is no extra IO and the stored text is guaranteed to be exactly what produced the chunks.

```mermaid
flowchart TD
    A[Rust indexing entry] --> B[diff<br/>differ.rs]
    B -->|changed files| C[parse thread]
    C --> D[Python parse_batch_callback<br/>process pool, tree-sitter]
    D -->|language, chunks,<br/>symbols, source_bytes,<br/>error, skip_reason| E[line_starts computed in Rust]
    E --> F[embed<br/>rayon]
    F --> G[write.rs]
    G --> H[(files + 4 cols)]
    G --> I[(chunks)]
    G --> J[(file_contents)]
    G --> K[(code_symbols)]
    G --> L[(embeddings_dims)]
    H --> M[compaction / HNSW]
    I --> M
    J --> M
    K --> M
    L --> M
```

ASCII equivalent (renders everywhere):

```
BEFORE
  Python: IndexingCoordinator -> run_rust_pipeline
  Rust:   diff -> parse thread -> Python parse_batch_callback (process pool)
            <- (language, chunks, error, skip_reason)
          -> embed (rayon) -> write.rs -> DuckDB { files, chunks, embeddings_<dims> }
          -> HNSW / compaction

AFTER
  Rust entry (Python indexing flow deleted)
          -> diff -> parse thread -> Python parse_batch_callback
            <- (language, chunks, SYMBOLS, SOURCE_BYTES, error, skip_reason)
          -> line_starts(source_bytes)            [Rust, no IPC]
          -> embed (rayon)
          -> write.rs  (one batch per file, same transaction as chunks)
               DuckDB { files(+byte_size,line_count,encoding,blob_state),
                        chunks,
                        file_contents,     <- NEW
                        code_symbols,      <- NEW
                        embeddings_<dims> }
```

### Indexing notes

- **Types** (`src/pipeline/types.rs`): `ParsedFile` gains `source: Option<Vec<u8>>` and `symbols: Vec<NewSymbol>`; `NewSymbol { parent_index, symbol, kind, start_line, end_line, depth }`. `parent_index` points into the same flat list so Rust inserts in order and resolves `parent_id` positionally — no recursive insert, no N+1 writes.
- **Consistency assertion:** `line_starts.len()` must equal the parser's final line number, or the batch fails. A mismatch means bytes and parse disagree, which is precisely the bug class this feature exists to prevent.
- **Write path:** `build_db_batch` / `store_batches` (`pipeline.rs`) and `write.rs` write both new tables in the same batch as that file's chunks. A file can never hold chunks without a blob.
- **Skip states:** skipped files (binary / unknown / large config) get `blob_state='absent'` and no manifest. A parse error stores the bytes with an empty manifest — text truthful, manifest honestly empty.
- **Schema DDL** lives in `src/db/duckdb_backend/schema.rs` (`FILE_CONTENTS_COLUMNS_DDL`, `CODE_SYMBOLS_COLUMNS_DDL`, plus `ALTER TABLE files ADD COLUMN IF NOT EXISTS` mirrors for the four new columns).
- **Compaction is the highest-risk item.** `run_attach_copy_compaction` (`compaction.rs`) rebuilds the database by attach-copy; any table not explicitly added there is **silently destroyed on the next compaction**. The new tables must land together with their DDL and be covered by compaction tests from day one.
- **Mandatory re-index:** `INDEX_FORMAT_VERSION 1 → 2` in `src/db/duckdb_backend/format.rs` and `chunkhound/core/index_format.py` (a contract test pins them equal). Old indexes then fail with the existing message: *"Unsupported index format; upgrade ChunkHound or rebuild"*.

## Flow: code research

Retrieval does not change. Only the **evidence assembly** stage changes: it reads the DB instead of the filesystem, and looks up symbol extents instead of re-deriving them.

```mermaid
flowchart TD
    Q[query] --> R[UnifiedSearch<br/>semantic + regex<br/>UNCHANGED]
    R --> S[chunks: file_path, lines, symbol]
    S --> T[elbow filter / dedup<br/>UNCHANGED]
    T --> U[SourceStore<br/>DB ONLY]
    U --> V{file fits token budget?}
    V -->|yes| W[whole file bytes]
    V -->|no| X[resolve_symbol_extent<br/>code_symbols lookup]
    X --> Y[line_starts -> byte slice]
    W --> Z[synthesis]
    Y --> Z
    U --> AA[imports from<br/>code_symbols kind=import]
    AA --> Z
    Z --> AB[answer + line-range citations]
    T -.->|REMOVED| AC[Path.read_text<br/>get_base_directory]
    T -.->|REMOVED| AD[expand_to_natural_boundaries<br/>indentation guessing]
    T -.->|REMOVED| AE[ImportContextService<br/>tree-sitter at query time]
```

ASCII equivalent:

```
BEFORE
  query -> UnifiedSearch -> chunks
        -> FileReader.resolve_source_text
             transient store -> Path.read_text          <-- FILESYSTEM LEAK
        -> chunk_range.expand_to_natural_boundaries     <-- guesses structure
        -> ImportContextService -> tree-sitter re-parse <-- parser at query time
        -> synthesis -> answer + citations

AFTER
  query -> UnifiedSearch -> chunks                      (unchanged)
        -> SourceStore  (DB only)
             get_file_meta      -> byte_size, line_count, blob_state
             get_file_bytes     -> revision-exact bytes
             get_file_line_starts
             get_file_symbols   -> extents + imports
        -> FileReader
             fits budget  -> whole file
             too large    -> resolve_symbol_extent(chunk) -> line_starts slice
        -> imports from code_symbols(kind='import')      (no parser)
        -> synthesis -> answer + citations
  (no Path, no get_base_directory, no tree-sitter)
```

### Research notes

- **`SourceStore`** is a thin Python layer over `DatabaseProvider`, so a later port of the reader to Rust swaps the implementation, not the callers. Four new async read methods on the interface, implemented in `duckdb_provider` + `serial_database_provider`.
- **`FileReader.read_files_with_budget`** keeps its exact public shape and budget math (`TOKEN_BUDGET_PER_FILE * num_chunks`, capped at `FILE_CONTENT_TOKENS_MAX`). Only the source changes.
- **`expand_to_natural_boundaries` leaves the query path** entirely, replaced by `resolve_symbol_extent`.
- **`ImportContextService` loses `parser_factory`**, removing tree-sitter from the research runtime.
- **Async discipline:** all store reads go through the async serial-executor methods; nothing synchronous on the event loop.
- **Failure is loud:** missing or `absent` blob → `RuntimeError: INDEX INCOMPLETE — re-index required`. There is no filesystem fallback to degrade into by construction.
- **Unchanged:** budgets, elbow filtering, clustering, fact extraction, evidence ledger, citation numbering, `# Lines X-Y` markers, `(full file)` annotation. Markers stay honest because `line_starts` is derived from the same bytes the parser chunked.

## Semantic search (unchanged)

Semantic search needs no change, and this is deliberate: it already reads only the database.

```
query -> embed query -> HNSW over embeddings_<dims> -> chunks.code returned
```

- The `search` MCP tool returns `chunk.code` straight from `chunks`; nothing about it depends on the filesystem today.
- `chunks` and `embeddings_<dims>` are untouched by this design — no re-embedding, no index rebuild, no change to ranking, reranking, or `page_size`/`offset` semantics.
- Semantic search is an **input** to code research (`UnifiedSearch`), and that edge is unchanged. Only what happens *after* retrieval changes.
- The one indirect touch: `files` gains four columns. Read paths that select `*` see extra columns and must stay tolerant; everything else is additive.

## Decisions

| Decision | Rationale |
|---|---|
| Store **raw bytes + `line_starts`** rather than decoded `TEXT` | Byte-exact reproduction; line ranges cannot drift on CRLF, BOM, or undecodable bytes. |
| Source text in a separate **`file_contents`** table, not a column on `files` | DuckDB `UPDATE` rewrites the whole row version, so inlining the blob would rewrite every file's text on metadata-only updates — including `refresh_file_mtimes`, which runs for every unchanged file on every incremental run. Cheap columns (`byte_size`, `line_count`, `encoding`, `blob_state`) stay inline because the differ reads them hot. |
| Store a **structural manifest** rather than re-deriving extents at query time | Re-derivation is indentation/brace guessing. In a distributed index nobody can cross-check a wrong guess against the parser. Record the fact once instead. |
| Manifest and imports in one `code_symbols` table | One cascade, one migration, one query. |
| Single path — **no filesystem fallback ever** | A dual path lets distributed-only bugs hide behind local files, and `content_hash` verification would require this storage anyway. |
| **Rust indexing only** | The Python indexing flow is deleted before this work begins; Rust is the sole writer, so the artifact write covers every trigger (CLI, watchman, MCP) by construction. |
| Manifest/bytes produced by the **Python parse callback** for now | Parsing is still tree-sitter-in-Python (`parse_batch_callback`, process pool). The manifest shape is identical when the parser ports to Rust, so that becomes an internal swap with no schema change. |
| Python database **reader stays** for now | Research and search are Python. `SourceStore` is the seam; a later Rust reader swaps it. |
| **Mandatory re-index**, no migration path | Bytes cannot be back-filled from an index that never stored them. Bumping `INDEX_FORMAT_VERSION` reuses an existing, tested refusal path. |
| Git-history research **out of scope** | Its storage is bounded by history size, not repo size; it needs its own retention policy. |

## Risks

| Risk | Mitigation |
|---|---|
| Compaction silently drops the new tables (`run_attach_copy_compaction`) | Add tables to the rebuild list in the same commit as the DDL; cover with compaction tests. |
| Blob written but chunks not (or vice versa) | Single batched write per file, same transaction. |
| Bytes disagree with the parse (encoding / EOL drift) | Batch fails when `line_starts.len() != parser line count`; `content_hash` stored in both tables and asserted equal. |
| Manifest extents wrong for a language | Extents come from the same AST the chunker already walks; contract test compares sliced text against the recorded extent per language fixture. |
| Index size regression | Text + manifest estimate < 4% of an existing vector-dominated index; assert in a size regression test. |
| Hidden filesystem dependency remains somewhere in research | Test that fails if `open` / `Path.read_text` is called during a research run. |

## Open questions

1. **Where the manifest is computed** — currently the Python parse callback (option C), with a later port to Rust. Confirm the manifest contract is owned by the parser layer, not the storage layer.
2. **Schema authority inversion** — once Rust is the only writer, `chunkhound/providers/database/duckdb/schema_constants.py` stops being the canonical schema and becomes a stale mirror. Demote it to read-only, or delete it and invert `tests/contracts/test_schema_parity.py`?
3. **Untested languages** — what is the minimum guarantee when a language's parser yields no manifest? Proposed: store bytes, empty manifest, and let research fall back to whole-file context only (never to guessing).
4. **Files with no chunks** — store bytes for every indexed file, or only for files that produced chunks? Storing all is cheap and makes the DB self-sufficient for future features.
5. **Failure detection and tests** — the detailed plan for failure modes, contract tests, and rollout is still to be written (section 5 of the design).
