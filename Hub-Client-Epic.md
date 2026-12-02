# Hub Client Epic: overview and split plan

Status as of 2026-12-02. Umbrella PR: [#442](https://github.com/chunkhound/chunkhound/pull/442) (stays open as reference, closes when the last stage merges). Reviewers (ofriw, HananKavitzAmat) asked for it to be split; this page is the map. Every stage links its PR once opened.

## 1. What the epic delivers

A **hub** is a published, prebuilt ChunkHound index ("base") for a repository. With the epic, a fresh checkout can start from the hub base instead of indexing from scratch, then index only local changes.

Policy the final CLI enforces:

- `chunkhound index` may install a hub base only when the source is **trusted** and the destination is **genuinely cold** (no database, marker, WAL, compaction or recovery state). It never replaces an existing database.
- `chunkhound pull` is the only command that replaces an existing database, and only for a trusted source.
- A configured `hub.url` is a declaration, not permission. `--trust` validates the manifest and grants trust for the exact checkout and exact manifest URL. `--forget-trust` removes it offline.
- Once a pull has started, any failure stops the command with a non-zero exit. There is no silent fallback to local indexing.

```mermaid
flowchart TD
  I[chunkhound index .] --> E{DB exists?}
  E -- yes --> L[local index + model drift<br/>no hub request]
  E -- no --> T{source trusted<br/>checkout + exact URL?}
  T -- no, interactive --> P[show origin, offer local or cancel]
  T -- no, non-interactive --> L
  T -- yes --> C{still cold under<br/>exclusive lease?}
  C -- yes --> D[download, verify sha256, install]
  C -- race winner --> L
  D -- ok --> L
  D -- any failure --> X[stop nonzero + guidance]
```

### Building blocks

| Layer | What it is |
|---|---|
| CI and release | equal-count test shards; official wheels pin `chunkhound-native` exactly |
| Index format | one definition of the on-disk format version shared by Python and Rust, plus a preflight that refuses unsupported or WAL-from-HNSW databases |
| Native coordination (Rust) | database leases, transactional install with rollback, cancellation token |
| Native pipeline (Rust) | Ctrl-C drains already-admitted work; embed retry change |
| Python DB lifecycle | provider protocol, one composition root, ownership leases, bounded drain, pipeline bridge |
| Hub library | manifest, transport policy, artifact extraction limits, trust store, install |
| CLI and docs | `pull`, `--trust`, `--forget-trust`, cold-only bootstrap on `index`, README/config docs, changelog |

## 2. Progress

Legend: ✅ merged, 🔵 PR open, ⬜ not started.

| Stage | Scope | Status | PR |
|---|---|---|---|
| **PR0a** | LanceDB batched chunk deletion (chunks of 1000, dedup) | ✅ merged 2026-11-29 | [#596](https://github.com/chunkhound/chunkhound/pull/596) |
| **PR0b** | Parser pools pinned to `spawn`; `CHUNKHOUND_MP_START_METHOD` retired with a one-time warning | ✅ merged 2026-11-29 | [#597](https://github.com/chunkhound/chunkhound/pull/597) |
| **PR1** | CI: tests sharded by equal count, shard membership contract | ✅ merged 2026-11-29 | [#599](https://github.com/chunkhound/chunkhound/pull/599) |
| **PR1b** | Release: every official wheel and the sdist pin `chunkhound-native==<version>`; publication gate verifies it | ✅ merged 2026-11-30 | [#601](https://github.com/chunkhound/chunkhound/pull/601) |
| **PR2** | Index format, standalone part: shared constants and stamps (Python), Rust format/WAL/VSS preflight, Python/Rust parity test. The Python inspection/preflight and provider wiring moved to PR5 (they need ownership leases) | ✅ merged | [#602](https://github.com/chunkhound/chunkhound/pull/602) |
| **PR3** | Native coordination: leases, interruption-safe install transaction (fault-injection tested), cancellation token, shared lease in native DuckDB open/read (additive Rust API; nothing in Python calls it yet) | ✅ merged 2026-12-01 | [#609](https://github.com/chunkhound/chunkhound/pull/609) |
| **PR6** | Native pipeline cancellation and embed retry (mechanical reindent commit separate from logic commit) | ✅ merged 2026-12-02 | [#612](https://github.com/chunkhound/chunkhound/pull/612) |
| **Native release** | Not a gate. CI builds native from the checkout and alphas publish both packages from main; PR5 sets the `chunkhound-native` floor to the 6.3.0 alpha line carrying the lease API, stable pins it exactly. | ✅ decided 2026-12-02 | – |
| **PR4** | Provider protocol and one composition root: `DatabaseProvider.bind_services()`, registry composes one service graph (`configure(embedding_manager=)`, `configure_existing`), `create_services(registry=)`. `ensure_ready*` moves to PR5 with the readiness code | 🟡 open | [#618](https://github.com/chunkhound/chunkhound/pull/618) |
| **PR5** | DB lifecycle, ownership, bounded drain; raises the `chunkhound-native` floor | ⬜ | – |
| **PR7** | Hub library (manifest, trust, archive limits, transport policy), not wired to CLI | ⬜ | – |
| **PR8** | CLI wiring and docs | ⬜ | – |

Small independent leftovers from #442 not yet extracted (optional PRs): `:memory:` guard in config, embedding factory debug logs no longer print model names, `embedding_dimensions.py` (goes with PR7).

### Merge order

```mermaid
flowchart LR
  subgraph indep[Independent]
    PR0[PR0a #596 / PR0b #597 ✅]
    PR1[PR1 CI sharding #599 ✅]
    PR1b[PR1b release pinning #601 ✅]
  end
  PR2[PR2 index format #602 ✅]
  PR3[PR3 native coordination #609 ✅]
  PR6[PR6 native pipeline cancel #612 ✅]
  REL{{native floor: alpha, not a gate}}
  PR4[PR4 provider protocol #618]
  PR5[PR5 DB lifecycle]
  PR7[PR7 hub library]
  PR8[PR8 CLI + docs]
  PR0 -.-> PR4
  PR2 --> PR3
  PR3 --> PR6
  PR6 --> REL
  PR1b --> REL
  REL --> PR5
  PR4 --> PR5
  PR5 --> PR7
  PR2 --> PR7
  PR7 --> PR8
```

Order: PR0/PR1/PR1b/PR2 → PR3 → PR6 (merged) → PR4 → PR5 → PR7 → PR8. The native release is no longer a gate.

## 3. Per-stage detail

| Stage | Main files | ~Lines | User-visible change |
|---|---|---|---|
| PR1b | `hatch_build.py`, `scripts/validate_release_artifacts.py`, `release-packages.yml`, `RELEASING.md`, release contract tests | 550 | Official wheels install only with the matching native. Ordinary and editable builds unchanged |
| PR2 | `core/index_format.py`, stamp helpers, Rust `schema.rs`/`mod.rs` preflight, parity test | 1.0k | Unsupported format or WAL-from-HNSW DB refused with guidance instead of replayed |
| PR3 | `src/database_coordination/*`, `cancellation.rs`, `chunkhound_native/__init__.py` | 2.0k | None (additive) |
| PR6 | `src/pipeline/*`, `src/embed/*` | 2.2k | Ctrl-C waits for admitted native work |
| PR4 | `interfaces/database_provider.py`, registry, `database_factory.py`, `search.py` | 1.0k | `create_services` owns the registry |
| PR5 | `ownership.py`, `lifecycle.py`, serial executor, DuckDB provider, MCP base, plus Python index-format inspection/preflight and provider wiring moved from PR2 | 7.5k | Failed `connect()` no longer closes the provider; lock file next to DB |
| PR7 | `hub/*`, `hub_config.py`, `http_redirects.py` | 5k | None, importable only |
| PR8 | `pull.py`, `run.py` hub flow, README, configuration docs, CHANGELOG | 3k | `pull`, `--trust`, `--forget-trust`, cold bootstrap |

## 4. Review items and where they land

| Item | Stage |
|---|---|
| Native floor: no published native has the lease API | native release, then PR5 raises the floor |
| HTTP/SSRF: cleartext, unconstrained artifact URL, cross-host redirects | PR7 |
| Unbounded drains, removed 10 s embed-close bound | PR5 |
| Install rollback failures (restore rename, marker, backup deletion) | PR3 (fault-injection tests) |
| Trust UX: origin before `--trust`, trust persisted before layout selection | PR8 |
| Two composition roots, provider reaching up into the global registry | PR4 |
| getattr copies of `ensure_ready` (exist only in the hub branch) | PR5 (with `ensure_ready*`) |
| Cold inventory duplicated in Python and Rust | PR3 + PR7 (one list, parity test) |
| Index-format constants parity, stamp writes current version | PR2 |
| Hub tests 13k lines, mock-heavy | rewritten as contract tests inside each PR |
| Release contradiction in RELEASING.md | PR1b |
| CI sharding, `--store-durations` | PR1 ✅ |

## 5. Open decisions

1. Native floor value for PR5: agree with maintainers on the exact 6.3.0 alpha the floor names (resolved: no stable release is required first).
2. HTTP policy for hub manifest and artifacts (recommended: https only, loopback http allowed, same-origin or https artifacts, opt-in for internal http).
3. Bounded drain: warn after N seconds, or second Ctrl-C hard exit ([#581](https://github.com/chunkhound/chunkhound/issues/581)).
4. Release pinning of stable/beta/rc wheels (PR1b) needs maintainer confirmation.

## 6. Working agreements

- Every PR carries the `epic` label and a line linking this page.
- Each PR ships only contract tests (see AGENTS.md); #442's hub tests are rewritten, not copied.
- CI must be green and the unit+contract suite compared against `main` before opening.
- Tracked follow-ups outside the split: [#575](https://github.com/chunkhound/chunkhound/issues/575) native floor, [#580](https://github.com/chunkhound/chunkhound/issues/580) read-only lock file, [#581](https://github.com/chunkhound/chunkhound/issues/581) unbounded drain, [#582](https://github.com/chunkhound/chunkhound/issues/582) WAL override, [#584](https://github.com/chunkhound/chunkhound/issues/584) test size.
