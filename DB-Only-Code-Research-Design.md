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

## Security consequence

This design changes what the database *is*, not just what it stores: after this change an index contains the repository's source text.

For local, single-machine use that is equivalent to having the repo on disk. For the **distributed/shared** driver it is a new exposure worth stating explicitly in the spec and in user documentation:

- Anyone who obtains the `.db` obtains the source it was built from.
- Skipped files (binary, unknown language, oversized config) are not stored — `blob_state='absent'` — so the usual exclusion rules still bound what lands in the index.
- Secrets committed in ordinary source *are* stored, exactly as they are in git history today.
- Redaction, access control, and per-tenant index scoping are out of scope for this design, but this design is the point at which they become meaningful.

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

#### Decoding rule

Storing bytes defers the bytes→text decision to read time, so it has to be pinned:

> **Research decodes with the same codec the parser used at index time.**

That is what keeps `chunks.code` — written during indexing — in agreement with the text research reads from the blob. A mismatch (e.g. indexing with `utf-8` which keeps a BOM, research with `utf-8-sig` which strips it) would make line 1 differ from the chunk that was embedded and cited. `encoding` is therefore a **recorded fact**, never a guess made at query time.

| Rule | `café` in Latin-1 (`63 61 66 E9`) | Verdict |
|---|---|---|
| strict | raises | unusable |
| `ignore` | `"caf"` | today's behaviour — silently deletes bytes |
| `replace` | `"caf�"` | **chosen** — honest, API-safe |
| `surrogateescape` | `"caf\udce9"` | lossless in memory, but a lone surrogate cannot be encoded back to UTF-8, so the LLM request fails |

- **Decide once:** bytes are stored raw; `encoding` records the codec the parser used; decoding for prompts uses `errors="replace"`; never `ignore`, never `surrogateescape`.
- **Line numbers are not at risk.** `line_starts` splits at `\n` on the *bytes*, before any decoding, so line N → byte range → slice is exact under every rule. The rule only decides what appears *inside* a line, and only for files that are not valid UTF-8.
- **Blast radius is a corner case.** For valid UTF-8 — effectively all source — all rules produce identical results.
- **Accepted cosmetic difference:** non-UTF-8 files render `�` where a byte used to vanish, shifting token counts negligibly.
- **Non-goal:** this design does not fix lossy text. It preserves agreement between what was indexed and what research reads; encoding correctness is a separate problem.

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

## Reading the diagrams

| Marker | Meaning |
|---|---|
| 🆕 **green** | **New block** — does not exist today |
| ✏️ **amber** | **Changed block** — exists today, behaviour or contract changes |
| ⬜ **grey** | **Unchanged** — no design change |
| ❌ **red, dashed** | **Removed** — deleted by this design |

## Flow: indexing

The handoff to the Python parse callback grows by two fields. The bytes returned are the ones the worker already read to parse, so there is no extra IO and the stored text is guaranteed to be exactly what produced the chunks.

```mermaid
flowchart TD
    X["Python IndexingCoordinator"]:::removed
    A["Rust indexing entry"]:::changed
    X -.->|replaced by| A
    A --> B["diff — differ.rs"]:::same
    B -->|changed files| C["parse thread"]:::same
    C --> D["Python parse_batch_callback<br/>process pool · tree-sitter<br/>+ symbols<br/>+ source_bytes"]:::changed
    D -->|language, chunks, symbols,<br/>source_bytes, error, skip_reason| E["line_starts computed in Rust<br/>no IPC"]:::new
    E --> F["embed — rayon"]:::same
    F --> G["write.rs<br/>one batch per file,<br/>same transaction as chunks"]:::changed
    G --> H[("files<br/>+ byte_size<br/>+ line_count<br/>+ encoding<br/>+ blob_state")]:::changed
    G --> I[("chunks")]:::same
    G --> J[("file_contents<br/>content BLOB<br/>line_starts")]:::new
    G --> K[("code_symbols<br/>extents · parents<br/>imports")]:::new
    G --> L[("embeddings_dims")]:::same
    H --> M["compaction / HNSW<br/>MUST rebuild the 2 new tables"]:::changed
    I --> M
    J --> M
    K --> M
    L --> M
    classDef new fill:#d7f5dd,stroke:#1b7f3b,stroke-width:2px,color:#000
    classDef changed fill:#fff3c4,stroke:#a87800,stroke-width:2px,color:#000
    classDef same fill:#f4f4f4,stroke:#9e9e9e,stroke-width:1px,color:#000
    classDef removed fill:#ffdcdc,stroke:#c62828,stroke-width:2px,stroke-dasharray:5 4,color:#000
```

ASCII equivalent (renders everywhere):

```
BEFORE
  [DELETED] Python: IndexingCoordinator -> run_rust_pipeline
  [UNCHANGED] Rust: diff -> parse thread -> Python parse_batch_callback (process pool)
                    <- (language, chunks, error, skip_reason)
  [UNCHANGED]     -> embed (rayon)
  [CHANGED]       -> write.rs -> DuckDB { files, chunks, embeddings_<dims> }
  [CHANGED]       -> HNSW / compaction

AFTER
  Rust entry                                     [CHANGED: Rust is now the entry point]
    -> diff                                      [UNCHANGED]
    -> parse thread                              [UNCHANGED]
    -> Python parse_batch_callback               [CHANGED: also returns
       <- (language, chunks, SYMBOLS,               symbols + source_bytes
           SOURCE_BYTES, error, skip_reason)]
    -> line_starts(source_bytes)   Rust, no IPC  [NEW]
    -> embed (rayon)                             [UNCHANGED]
    -> write.rs  1 batch/file, same txn          [CHANGED: also writes 2 new tables]
         DuckDB
           files          + byte_size, line_count, [CHANGED: 4 new columns]
                            encoding, blob_state
           chunks                                [UNCHANGED]
           file_contents  content BLOB,          [NEW]
                          line_starts
           code_symbols   extents, parents,      [NEW]
                          imports
           embeddings_<dims>                     [UNCHANGED]
    -> compaction / HNSW                         [CHANGED: must rebuild the 2 new tables
                                                            or it silently drops them]
```

### Indexing notes

- **Types** (`src/pipeline/types.rs`): `ParsedFile` gains `source: Option<Vec<u8>>` and `symbols: Vec<NewSymbol>`; `NewSymbol { parent_index, symbol, kind, start_line, end_line, depth }`. `parent_index` points into the same flat list so Rust inserts in order and resolves `parent_id` positionally — no recursive insert, no N+1 writes.
- **Consistency assertion:** `line_starts.len()` must equal the parser's final line number, or the batch fails. A mismatch means bytes and parse disagree, which is precisely the bug class this feature exists to prevent.
- **Write path:** `build_db_batch` / `store_batches` (`pipeline.rs`) and `write.rs` write both new tables in the same batch as that file's chunks. A file can never hold chunks without a blob.
- **Skip states:** skipped files (binary / unknown / large config) get `blob_state='absent'` and no manifest. A parse error stores the bytes with an empty manifest — text truthful, manifest honestly empty.
- **Schema DDL** lives in `src/db/duckdb_backend/schema.rs` (`FILE_CONTENTS_COLUMNS_DDL`, `CODE_SYMBOLS_COLUMNS_DDL`, plus `ALTER TABLE files ADD COLUMN IF NOT EXISTS` mirrors for the four new columns).
- **Compaction is the highest-risk item.** `run_attach_copy_compaction` (`compaction.rs`) rebuilds the database by attach-copy; any table not explicitly added there is **silently destroyed on the next compaction**. The new tables must land together with their DDL and be covered by compaction tests from day one.
- **Mandatory re-index:** `INDEX_FORMAT_VERSION 1 → 2` in `src/db/duckdb_backend/format.rs` and `chunkhound/core/index_format.py` (a contract test pins them equal). Old indexes then fail with the existing message: *"Unsupported index format; upgrade ChunkHound or rebuild"*.

### What the format bump costs

Refusing a v1 database means the rebuild starts empty, so every chunk is re-embedded. This is a real cost and it is **accepted**, not engineered away, because it is bounded:

- **One-time, per format bump** — not per release. The bump lands only when the on-disk format changes incompatibly.
- **Bounded within a format version** — normal re-runs and ordinary upgrades are cheap. The differ (`differ.rs`) classifies files by size/mtime/hash and only changed files reach the parse thread, so unchanged files are never parsed or re-embedded.
- **Once per index, not per machine** — ten repositories with ten indexes means ten rebuilds at that moment.
- **CI caches miss once** — a pipeline caching `.chunkhound` re-embeds on the first run after the bump, then returns to normal.
- **Paid by the builder, not the consumer** — for the distributed-index driver this is the key property: the index is built (and paid for) once, then downloaded by any number of consumers at no embedding cost.
- **Orthogonal to model changes** — switching embedding provider or dims re-embeds regardless.

What we deliberately did **not** build: a migration or vector-reuse path. It would remove the one-time hit at the cost of a second, permanent code path between index formats.

## Flow: code research

Retrieval does not change. Only the **evidence assembly** stage changes: it reads the DB instead of the filesystem, and looks up symbol extents instead of re-deriving them.

```mermaid
flowchart TD
    Q["query"]:::same --> R["UnifiedSearch<br/>semantic + regex"]:::same
    R --> S["chunks: path · lines · symbol"]:::same
    S --> T["elbow filter / dedup"]:::same
    T --> U["SourceStore<br/>DB only"]:::new
    U --> V{"fits token budget?<br/>byte_size"}:::changed
    V -->|yes| W["whole file bytes"]:::changed
    V -->|no| X["resolve_symbol_extent<br/>code_symbols lookup"]:::new
    X --> Y["line_starts → byte slice"]:::new
    W --> Z["synthesis"]:::same
    Y --> Z
    U --> AA["imports<br/>code_symbols kind=import"]:::changed
    AA --> Z
    Z --> AB["answer + line-range citations"]:::same
    T -.-> AC["Path.read_text<br/>get_base_directory"]:::removed
    T -.-> AD["expand_to_natural_boundaries<br/>indentation guessing"]:::removed
    T -.-> AE["ImportContextService<br/>tree-sitter at query time"]:::removed
    classDef new fill:#d7f5dd,stroke:#1b7f3b,stroke-width:2px,color:#000
    classDef changed fill:#fff3c4,stroke:#a87800,stroke-width:2px,color:#000
    classDef same fill:#f4f4f4,stroke:#9e9e9e,stroke-width:1px,color:#000
    classDef removed fill:#ffdcdc,stroke:#c62828,stroke-width:2px,stroke-dasharray:5 4,color:#000
```

ASCII equivalent:

```
BEFORE
  query -> UnifiedSearch -> chunks
        -> FileReader.resolve_source_text
             transient store -> Path.read_text          [DELETED]
        -> chunk_range.expand_to_natural_boundaries     [DELETED]
        -> ImportContextService -> tree-sitter re-parse [DELETED]
        -> synthesis -> answer + citations

AFTER
  query -> UnifiedSearch -> chunks                      [UNCHANGED]
        -> elbow filter / dedup                         [UNCHANGED]
        -> SourceStore  (DB only)                       [NEW]
             get_file_meta      -> byte_size,
                                   line_count, blob_state   [CHANGED: budget pre-check
                                                             no longer stats the file]
             get_file_bytes     -> revision-exact bytes      [CHANGED: was Path.read_text]
             get_file_line_starts                            [NEW]
             get_file_symbols   -> extents + imports         [NEW]
        -> FileReader
             fits budget -> whole file                   [CHANGED: source is the blob]
             too large   -> resolve_symbol_extent(chunk)  [NEW: replaces the
                            -> line_starts byte slice         indentation/brace
                                                              guessing]
        -> imports from code_symbols(kind='import')      [CHANGED: was tree-sitter
                                                                   at query time]
        -> synthesis -> answer + citations               [UNCHANGED]
  (no Path, no get_base_directory, no tree-sitter)       [DELETED]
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

```mermaid
flowchart LR
    Q["query"]:::same --> E["embed query"]:::same
    E --> H["HNSW over<br/>embeddings_dims"]:::same
    H --> C["chunks.code<br/>returned as-is"]:::same
    classDef same fill:#f4f4f4,stroke:#9e9e9e,stroke-width:1px,color:#000
```

```
query -> embed query -> HNSW over embeddings_<dims> -> chunks.code returned
  [UNCHANGED]  [UNCHANGED]      [UNCHANGED]                  [UNCHANGED]
```

**Every block in this flow is unchanged.** No new block, no changed block.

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
| **Bytes stored, codec recorded, decode with `errors="replace"`** at the prompt boundary | Keeps `chunks.code` and the text research reads in agreement (`encoding` is a recorded fact, not a query-time guess). `ignore` silently deletes bytes as today; `surrogateescape` cannot be sent to an LLM API. Line offsets stay byte-based, so citations are unaffected by the rule. |
| Single path — **no filesystem fallback ever** | A dual path lets distributed-only bugs hide behind local files, and `content_hash` verification would require this storage anyway. |
| **Rust indexing only** | The Python indexing flow is deleted before this work begins; Rust is the sole writer, so the artifact write covers every trigger (CLI, watchman, MCP) by construction. |
| Manifest/bytes produced by the **Python parse callback** for now | Parsing is still tree-sitter-in-Python (`parse_batch_callback`, process pool). The manifest shape is identical when the parser ports to Rust, so that becomes an internal swap with no schema change. |
| Python database **reader stays** for now | Research and search are Python. `SourceStore` is the seam; a later Rust reader swaps it. |
| **Mandatory re-index**, no migration path | Bytes cannot be back-filled from an index that never stored them. Bumping `INDEX_FORMAT_VERSION` reuses an existing, tested refusal path. |
| The one-time re-embedding hit of the format bump is **accepted**, with no vector-reuse tool | The cost lands once per index on the builder, and only when the format changes — never on downloads. Within a format version the differ skips unchanged files, so ordinary upgrades re-embed nothing. A reuse tool would remove that one-time hit at the cost of a permanent second code path between formats. |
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

### Resolved during design discussion

| Question | Resolution |
|---|---|
| Where the manifest is computed | The Python parse callback for now — parsing is still tree-sitter-in-Python behind `parse_batch_callback`. Porting to Rust later produces the same manifest shape, so it is an internal swap with no schema change. **The parser layer owns the manifest; storage persists it unchanged.** |
| Cost of the mandatory re-index | Accepted. The re-embedding hit is one-time and only on a format bump — see [What the format bump costs](#what-the-format-bump-costs). |
| Decode rule | Bytes stored raw; `encoding` records the codec the parser used; prompts decode with `errors="replace"`; line offsets stay byte-based. See [Decoding rule](#decoding-rule). |

### Still open

1. **Schema authority inversion** — once Rust is the only writer, `chunkhound/providers/database/duckdb/schema_constants.py` stops being the canonical schema and becomes a stale mirror. Demote it to read-only, or delete it and invert `tests/contracts/test_schema_parity.py`?
2. **Languages with no manifest** — what is the minimum guarantee when a language's parser yields no extents? Proposed: store bytes, empty manifest, and fall back to whole-file context only (never to guessing). Needs a per-language inventory of which parsers can produce extents and imports.
3. **Files with no chunks** — store bytes for every indexed file, or only for files that produced chunks? Storing all is cheap and makes the DB self-sufficient for future features.
4. **`vector_source='both'`** — it merges historical diff chunks with DB chunks. Git history is out of scope, but the "current" side now comes from the blob, so the two revisions must stay distinctly labelled or synthesis can conflate them.
5. **Incremental write path** — "covered by construction" is currently asserted, not verified. Confirm the watchman/realtime path writes blob + symbols through the same Rust write function as batch indexing.
6. **Blob lifecycle transitions** — a file that parsed successfully and later becomes skipped (e.g. grows past the size limit) must drop its stale blob, or research can cite content that is no longer indexed.
7. **`files` additive-only guarantee** — read paths using `SELECT *` must tolerate the four new columns, including the LanceDB `from files` shim (`lancedb_provider.py:2459`).
8. **Failure detection, tests, rollout** — the detailed plan for failure modes, contract tests, and rollout is still to be written (section 5 of the design).
