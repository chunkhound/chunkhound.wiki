# Native cAST Chunking — Design (Phase 1)

Status: **Planned** (design agreed, implementation not started)

## Why

The cAST algorithm (split, merge, greedy merge, dedup, normalize, token estimate) runs in Python under the GIL, one file at a time, inside `parse_file_callback()` (`pipeline_bridge.py`). The Rust pipeline calls it for every changed file, so chunking is a serial bottleneck. Phase 1 moves the algorithm into `chunkhound_native` as a pure Rust function. Story 2 then builds the native parser on it.

## Goals (user story)

As a ChunkHound maintainer, I want the cAST algorithm in Rust behind a pure function, so that chunking logic has one fast, GIL-free implementation the native parser can use, with unchanged chunk output (one intentional exception: byte offsets, see Decisions).

## Current flow

```
Python: A. preprocess_for_ast  B. tree-sitter parse  C. ConceptExtractor -> UniversalChunks
Python: _apply_cast_and_convert:
        normalize -> dedup -> per-concept split/merge -> greedy merge -> _convert_to_chunks
        (+ embedded SQL detection) -> c.to_dict()
```

## Scope

**In** (ported to `src/chunking/`):
- `chunk_splitter.py` (split logic)
- `utils/chunk_deduplication.py` (`UniversalChunk` path only)
- merge logic in `UniversalParser`: `_can_merge_chunks`, `_greedy_merge_pass`, `_merge_chunk_group`
- `normalize_content`, `estimate_tokens_chunking`
- concept to `ChunkType` mapping and byte-offset computation (`_convert_to_chunks`)

**Out:** tree-sitter extraction (A–C), language mappings, embedded SQL detection, special parsers (Vue, Svelte, YAML, TwinCAT, PDF, text, Makefile), `validate_and_convert_text` (text/PDF path).

## Design

```
Python: A-C -> list[UniversalChunk]
   |  cast_chunk(universal_chunks, source, config)      (PyO3)
   v
Rust:  normalize -> dedup -> split/merge per concept -> greedy merge
       -> concept->ChunkType -> token estimate -> offsets
   v
Python: embedded SQL detection (H) on the result -> c.to_dict()
```

- **Layout:** `src/chunking/` with `normalize`, `tokens`, `dedup`, `splitter`, `merge`, `types`, and a thin `bridge` for PyO3. The core has no `pyo3` types, so the native parser (Story 2) can call it directly.
- **Rust rules:** no `unsafe`, no `.unwrap()` at the boundary, owned `String`/`Vec` crossing `py.allow_threads`.
- **Config:** `CASTConfig` is always passed from Python (`max_chunk_size`, `min_chunk_size`, `merge_threshold`, `greedy_merge`, `safe_token_limit`). Rust has no defaults and rejects `min_chunk_size < 1`.
- **Metadata:** `UniversalChunk.metadata` is a free-form dict. Rust uses typed fields for the keys the chunker reads (`kind`, the prevent-merge key, `chunk_type_hint`) and writes (`merged_from`, `chunk_count`), plus an order-preserving generic bag passed through unchanged.
- **Splitter core** does not depend on `UniversalChunk`, so Story 2 can add the text/PDF entry point without a rewrite.
- **Test-only flag:** `UniversalParser(use_native_cast: bool = False)`. No env var, no config key. If `True` and the native module lacks `cast_chunk`, it raises (a stale build must not pass a parity test by running Python). The feature ships **without** the flag: native is the production path on merge, and the Python cAST code stays only as the reference oracle until Story 2 deletes it.

## Decisions

| Decision | Rationale |
|---|---|
| Fix byte offsets in this work: true UTF-8 offsets into the original source (`source_bytes[start:end]` is the chunk span) | Today `start_byte` counts characters (`len(line) + 1`) while `end_byte` uses UTF-8 bytes of the **normalized** content, so both are wrong on non-ASCII and CRLF files. Offsets are stored in the DB but are not used for chunk reuse (`ChunkCacheService.diff_chunks` compares normalized content only), so correcting them causes no re-embedding. |
| Port only the `UniversalChunk` path of dedup | Python dedup remains for `rapid_yaml_parser`, embedded SQL and as the reference. |
| Preserve existing quirks that affect output | e.g. STRUCTURE has specificity 0 and so never absorbs blocks; dedup is skipped for `vue`, `vue_template`, `haskell`. |
| Test-only flag, no kill switch | The flag is a development aid. Safety comes from the golden corpus and parity tests. |

### Dedup behavior to reproduce exactly

1. Skip for `vue`, `vue_template`, `haskell`.
2. Group by normalized content (drop empty). Keep the highest specificity, ties go to the smaller line span, then first seen. Output follows first-seen group order.
3. Specificity: DEFINITION 4, IMPORT 3, COMMENT 2, BLOCK 1, STRUCTURE 0, unknown -1.
4. Buckets: `== 1` blocks, `>= 3` definitions, the rest "other". Output is `other + definitions (stable sort by start_line) + surviving blocks`. A block is dropped if it is a strictly shorter substring (by character count) of an overlapping definition.

## Porting hazards

- **Characters vs bytes:** Python `len()` counts code points; token estimate is `max(1, chars // 3)`. Use `chars().count()`, never `.len()`, for size checks.
- **Whitespace semantics:** Python `strip()`/`splitlines()` differ from Rust `trim()`/`lines()` (e.g. U+001C–U+001F, `\x0b`, `\x0c`, U+2028).
- **CRLF/CR:** content is normalized to LF for sizing, offsets refer to the original source.
- **Ordering:** concept groups follow dict insertion order. Use an ordered map and stable sorts, not `HashMap`.
- **Name/metadata rules** in `_create_split_chunk` and `_merge_chunk_group` must be ported line by line.

## Acceptance criteria

- A golden corpus captures current Python output (chunk type, name, line offsets, content hash) for at least 8 languages, plus edge files: empty, whitespace-only, CRLF, lone CR, emoji/CJK/combining marks, one oversized function, many small adjacent statements. The corpus also includes this repository's own sources.
- With `use_native_cast=True`, output equals the goldens byte for byte, **except byte offsets**, which are asserted by the independent rule above. Goldens record both legacy and corrected offsets.
- Content hashes and chunk reuse behavior are unchanged, so existing indexes do not re-embed.
- `make rust-check`, `make rust-test`, smoke tests, ruff and mypy pass.
- `CHANGELOG.md` notes the corrected byte offsets.

## Plan

1. **Golden harness** (first task, no Rust): generator script, goldens, and a JSON snapshot of the `UniversalChunk` lists entering `_apply_cast_and_convert` so Rust tests run without Python or tree-sitter.
2. **Rust port** in order: normalize and tokens, dedup, splitter, merge, orchestration, each with unit tests.
3. **PyO3 binding** `cast_chunk` and the constructor kwarg.
4. **Parity tests:** goldens plus random Unicode/CRLF inputs, native vs Python.
5. **Gates:** `make rust-check`, `make rust-test`, smoke tests, ruff, mypy.
6. **Independent review** of the port against the Python source.

## Risks

- No kill switch: a native bug can only be rolled back by a revert. Mitigation: larger corpus, including the repo's own sources, and full parity runs.
- Offset correction reaches users on merge, and existing indexes keep old offsets for unchanged chunks (mixed index). Harmless while nothing reads them.

## Open questions

- Exact set of metadata keys set by the language mappings (to be listed from `mappings/*.py`).
- Whether anything outside `chunkhound/` and `src/` (tests, scripts, MCP output) reads `start_byte`/`end_byte`.
- `indexing_coordinator.py` builds its own `CASTConfig()` for chunk validation. Confirm it stays consistent with Rust output.
