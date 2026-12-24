# Hub Client Epic: overview and split plan

Status as of 2026-12-23. Umbrella PR: [#442](https://github.com/chunkhound/chunkhound/pull/442) (stays open as reference, closes when the last stage merges). Reviewers asked for it to be split; this page is the map. Remaining work is tracked in **[#&lt;00&gt; Hub Client epic: remaining work tracker](https://github.com/chunkhound/chunkhound/issues/<00>)**, one GitHub issue per PR.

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

| Layer | What it is | Stage |
|---|---|---|
| CI and release | equal-count test shards; official wheels pin `chunkhound-native` exactly | PR1, PR1b ✅ |
| Index format | one definition of the on-disk format version shared by Python and Rust, plus a preflight that refuses unsupported or WAL-from-HNSW databases | PR2 ✅, PR5d |
| Native coordination (Rust) | database leases, transactional install with rollback, cancellation token | PR3 ✅ |
| Native pipeline (Rust) | Ctrl-C drains already-admitted work; embed retry change | PR6 ✅ |
| Python DB lifecycle | provider protocol, one composition root, readiness, ownership leases, bounded drain, pipeline cancellation | PR4, PR5a–e |
| Hub library | transport policy, manifest and config, artifact extraction limits, trust store, install and client | PR7a–e |
| CLI and docs | `pull`, `--trust`, `--forget-trust`, cold-only bootstrap on `index`, README/config docs, changelog | PR8a–c |

## 2. Changes upstream since the split was planned

The remaining stages must be ported onto today's `main`, not copied from #442:

- LanceDB was removed ([#677](https://github.com/chunkhound/chunkhound/pull/677)); every LanceDB hunk and test in #442 is dropped.
- The configured DuckDB file is indexed whatever its name ([#687](https://github.com/chunkhound/chunkhound/pull/687)).
- The Python bulk-index path was deleted ([#703](https://github.com/chunkhound/chunkhound/pull/703)); see [Remove LanceDB and the Python bulk-index path](Remove-LanceDB-And-Python-Bulk-Index-Path-Design).
- Phase C decided that `:memory:` databases are not user-reachable, so #442's `:memory:` guard in `Config` is not ported.
- The autodoc command was unregistered ([#700](https://github.com/chunkhound/chunkhound/pull/700)).
- `chunkhound-native` 6.3.0 and 7.0.0 are released with the lease API, so the native floor no longer waits on an alpha.
- `chunkhound/utils/ssrf.py` is the shared SSRF validator; the hub transport reuses it instead of adding `http_redirects.py`.
- Config and CLI reference docs are generated from code and templates.

## 3. Progress

Legend: ✅ merged, 🟡 PR open, ⬜ not started (issue filed). Issue links point to the tracker's child issues.

### Merged

| Stage | Scope | PR |
|---|---|---|
| **PR0a** | LanceDB batched chunk deletion (later superseded by the LanceDB removal) | [#596](https://github.com/chunkhound/chunkhound/pull/596) |
| **PR0b** | Parser pools pinned to `spawn`; `CHUNKHOUND_MP_START_METHOD` retired with a one-time warning | [#597](https://github.com/chunkhound/chunkhound/pull/597) |
| **PR1** | CI: tests sharded by equal count, shard membership contract | [#599](https://github.com/chunkhound/chunkhound/pull/599) |
| **PR1b** | Release: every official wheel and the sdist pin `chunkhound-native==<version>` | [#601](https://github.com/chunkhound/chunkhound/pull/601) |
| **PR2** | Index format, standalone part: shared constants and stamps, Rust format/WAL/VSS preflight, parity test | [#602](https://github.com/chunkhound/chunkhound/pull/602) |
| **PR3** | Native coordination: leases, interruption-safe install transaction, cancellation token | [#609](https://github.com/chunkhound/chunkhound/pull/609) |
| **PR6** | Native pipeline cancellation and embed retry | [#612](https://github.com/chunkhound/chunkhound/pull/612) |

### Remaining

The remaining work is organized as **the epic tracker → 5 parent issues → sub-issues** (GitHub sub-issues). Each sub-issue is one small PR to `main`.

| Parent | Scope | Can start |
|---|---|---|
| [#&lt;P1&gt;](https://github.com/chunkhound/chunkhound/issues/<P1>) | Provider protocol (#618) and small leftovers: 01, 03 | now |
| [#&lt;P2&gt;](https://github.com/chunkhound/chunkhound/issues/<P2>) | Native pipeline follow-ups from the #612 review: 04.1–04.7 | now, independent |
| [#&lt;P3&gt;](https://github.com/chunkhound/chunkhound/issues/<P3>) | Database lifecycle (PR5): 05–09 | after 01 |
| [#&lt;P4&gt;](https://github.com/chunkhound/chunkhound/issues/<P4>) | Hub library (PR7): 10–14 | after 01; 14 also needs 06 and 08 |
| [#&lt;P5&gt;](https://github.com/chunkhound/chunkhound/issues/<P5>) | Hub CLI, end-to-end test, docs and release (PR8): 15, 16, 18, 17 | after P3 and P4 |

| Issue | Parent | Stage | Scope | Depends on | Level | Size | Status |
|---|---|---|---|---|---|---|---|
| [#&lt;01&gt;](https://github.com/chunkhound/chunkhound/issues/<01>) | P1 | **PR4** | Rebase [#618](https://github.com/chunkhound/chunkhound/pull/618) (provider protocol, one composition root) onto `main`, apply the review fixes | – | intermediate | M | 🟡 [#618](https://github.com/chunkhound/chunkhound/pull/618) |
| [#&lt;03&gt;](https://github.com/chunkhound/chunkhound/issues/<03>) | P1 | leftover | Stop logging embedding model names; isolate HOME in a test | – | beginner | S | ⬜ |
| [#&lt;04.1&gt;](https://github.com/chunkhound/chunkhound/issues/<04.1>) | P2 | PR6 follow-up | Typed pipeline errors instead of `DbError::Other(String)` | – | intermediate | S | ⬜ |
| [#&lt;04.2&gt;](https://github.com/chunkhound/chunkhound/issues/<04.2>) | P2 | PR6 follow-up | Blocked channel `send` waits a full poll period (measure first) | – | intermediate | S | ⬜ |
| [#&lt;04.3&gt;](https://github.com/chunkhound/chunkhound/issues/<04.3>) | P2 | PR6 follow-up | Split `run()`, bundle run state into `RunControl`, move `store_batches` | – | intermediate | M | ⬜ |
| [#&lt;04.4&gt;](https://github.com/chunkhound/chunkhound/issues/<04.4>) | P2 | PR6 follow-up | Rust tests: stop pinning event order; add three missing cases | – | intermediate | S | ⬜ |
| [#&lt;04.5&gt;](https://github.com/chunkhound/chunkhound/issues/<04.5>) | P2 | PR6 follow-up | Cancellation contract tests reuse the shared harness | – | beginner | S | ⬜ |
| [#&lt;04.6&gt;](https://github.com/chunkhound/chunkhound/issues/<04.6>) | P2 | PR6 follow-up | Small cleanups from the #612 review | – | beginner | S | ⬜ |
| [#&lt;04.7&gt;](https://github.com/chunkhound/chunkhound/issues/<04.7>) | P2 | PR6 follow-up | Cancel-path reporting (verify, then fix) | – | intermediate | S | ⬜ |
| [#&lt;05&gt;](https://github.com/chunkhound/chunkhound/issues/<05>) | P3 | **PR5a** | Provider readiness (`ensure_ready*`), deferred connect, close replaced and failed providers | 01 | advanced | M | ⬜ |
| [#&lt;06&gt;](https://github.com/chunkhound/chunkhound/issues/<06>) | P3 | **PR5b** | Database ownership on native leases; `chunkhound-native>=7.0.0` (closes [#575](https://github.com/chunkhound/chunkhound/issues/575)) | 05 | advanced | M | ⬜ |
| [#&lt;07&gt;](https://github.com/chunkhound/chunkhound/issues/<07>) | P3 | **PR5c** | Bounded drain on shutdown and cancel, second Ctrl-C exits (closes [#581](https://github.com/chunkhound/chunkhound/issues/581)) | 05 | advanced | M | ⬜ |
| [#&lt;08&gt;](https://github.com/chunkhound/chunkhound/issues/<08>) | P3 | **PR5d** | Python index-format inspection and preflight on provider open | 06 | intermediate | M | ⬜ |
| [#&lt;09&gt;](https://github.com/chunkhound/chunkhound/issues/<09>) | P3 | **PR5e** | Python side of pipeline cancellation; MCP lifecycle on the new provider | 06, 07 | advanced | M | ⬜ |
| [#&lt;10&gt;](https://github.com/chunkhound/chunkhound/issues/<10>) | P4 | **PR7a** | Hub HTTP transport policy (manifest, artifact, redirects) on `ssrf.py` | 01 (11 for errors/config) | intermediate | M | ⬜ |
| [#&lt;11&gt;](https://github.com/chunkhound/chunkhound/issues/<11>) | P4 | **PR7b** | Hub manifest model, hub errors, `HubConfig` | 01 | intermediate | M | ⬜ |
| [#&lt;12&gt;](https://github.com/chunkhound/chunkhound/issues/<12>) | P4 | **PR7c** | Artifact extraction with archive limits (`extract` only) | 11 | advanced | L | ⬜ |
| [#&lt;13&gt;](https://github.com/chunkhound/chunkhound/issues/<13>) | P4 | **PR7d** | Hub trust store | 11 | intermediate | M | ⬜ |
| [#&lt;14&gt;](https://github.com/chunkhound/chunkhound/issues/<14>) | P4 | **PR7e** | Hub install, cold-target inspection, `pull()` client | 06, 08, 10, 11, 12, 13 | advanced | L | ⬜ |
| [#&lt;15&gt;](https://github.com/chunkhound/chunkhound/issues/<15>) | P5 | **PR8a** | `chunkhound pull` with `--trust` / `--forget-trust` | 14 | intermediate | M | ⬜ |
| [#&lt;16&gt;](https://github.com/chunkhound/chunkhound/issues/<16>) | P5 | **PR8b** | Cold-only hub bootstrap on `chunkhound index` | 14 (15 first recommended) | intermediate | M | ⬜ |
| [#&lt;18&gt;](https://github.com/chunkhound/chunkhound/issues/<18>) | P5 | **PR8d** | End-to-end hub test through the CLI; alpha release checklist | 15, 16 | intermediate | M | ⬜ |
| [#&lt;17&gt;](https://github.com/chunkhound/chunkhound/issues/<17>) | P5 | **PR8c** | Hub docs, changelog, close #442 | 15, 16, 18 | beginner | S | ⬜ |

Size: S < 300 changed lines, M 300–1000, L > 1000 (tests included). Each issue lists the files it changes and a per-file estimate.

### Dependencies

```mermaid
flowchart LR
  subgraph done[Merged]
    PR2[PR2 #602 ✅]
    PR3[PR3 #609 ✅]
    PR6[PR6 #612 ✅]
  end
  subgraph anytime[Start any time]
    I03[03 log + test HOME]
    I04[04.1–04.7 PR6 follow-ups]
  end
  I01[01 PR4 rebase #618]
  subgraph db[Database lane: PR5]
    I05[05 readiness]
    I06[06 leases + native floor]
    I07[07 bounded drain]
    I08[08 format preflight]
    I09[09 pipeline + MCP cancel]
  end
  subgraph hub[Hub library lane: PR7]
    I10[10 transport]
    I11[11 manifest + config]
    I12[12 artifact]
    I13[13 trust]
  end
  I14[14 install + client]
  subgraph cli[CLI: PR8]
    I15[15 pull CLI]
    I16[16 index bootstrap]
    I18[18 end-to-end test]
    I17[17 docs + close]
  end
  PR3 --> I06
  PR6 --> I04
  PR6 --> I09
  PR2 --> I08
  I01 --> I05
  I05 --> I06
  I05 --> I07
  I06 --> I08
  I06 --> I09
  I07 --> I09
  I01 --> I10
  I01 --> I11
  I11 --> I12
  I11 --> I13
  I11 -.-> I10
  I06 --> I14
  I08 --> I14
  I10 --> I14
  I12 --> I14
  I13 --> I14
  I14 --> I15
  I14 --> I16
  I15 -.-> I16
  I15 --> I18
  I16 --> I18
  I18 --> I17
```

Dashed arrows are "merge first if possible", not hard dependencies.

Critical path: 01 → 05 → 06 → 08 → 14 → 16 → 18 → 17. After 01 merges there are two parallel lanes (database and hub library) that join at 14. Issues 03 and 04.x are independent and good entry points.

## 4. Review items and where they land

| Item from the #442 review | Issue |
|---|---|
| Two composition roots, provider reaching up into the global registry | 01 |
| Replaced or failed-connect provider left open; `getattr` copies of `ensure_ready` | 05 |
| Native floor: no published native had the lease API | 06 (closes #575) |
| Unbounded drains, removed 10 s embed-close bound | 07 (closes #581) |
| Python index-format inspection and preflight (moved from PR2) | 08 |
| Private-attribute coupling between services, provider and executor | 05, 07, 09 |
| HTTP/SSRF: cleartext, unconstrained artifact URL, cross-host redirects | 10 |
| `hub.url` precedence, embedding-dimension helper private to the registry | 11 |
| Archive extraction overriding private `TarInfo` members; path traversal and size limits | 12 |
| Trust persisted before layout selection; trust file permissions | 13 |
| Cold inventory duplicated in Python and Rust; `pull()` outcome; trust enforced at the client | 14 |
| Trust UX: origin shown before `--trust`, `--forget-trust` offline | 15 |
| Cold-only bootstrap, race winner, non-zero exit on failure | 16 |
| Install rollback failures (restore rename, marker, backup deletion) | PR3 ✅ |
| Index-format constants parity, stamp writes current version | PR2 ✅ |
| Hub tests 13k lines, mock-heavy ([#584](https://github.com/chunkhound/chunkhound/issues/584)) | rewritten as contract tests inside 10–16, plus one end-to-end test (14, 18) |

## 5. Decisions (approved 2026-12-23)

1. **HTTP policy for the hub** (issue 10): manifest and artifact over https only, http allowed only to loopback. The artifact may be on any https origin that passes the shared SSRF check; integrity comes from the manifest's sha256. Redirects never go from https to http and every hop is re-checked; manifest redirects stay on the manifest's origin. Internal http or private-address hubs need the `hub.allow_insecure_http` opt-in, which covers the configured hub origin only.
2. **Bounded drain** (issue 07, [#581](https://github.com/chunkhound/chunkhound/issues/581)): wait up to N seconds (configurable, default 10 s) for queued database work, then warn and exit; a second Ctrl-C exits immediately.
3. **Test diet** ([#584](https://github.com/chunkhound/chunkhound/issues/584)): #442's hub tests are not copied; each issue writes the contract tests it lists.
4. **Native floor** (issue 06, [#575](https://github.com/chunkhound/chunkhound/issues/575)): `chunkhound-native>=7.0.0`.

## 6. Working agreements

- Every PR closes one sub-issue ("Closes #<sub-issue>", "Part of #<parent>"), links #442, and carries the `epic: hub-client` label.
- Issues carry `skill:`, `level:`, `area:` and `size:` labels so contributors can pick work that fits; `blocked` is removed when every **Depends on** item has merged.
- Port hunks from #442 onto current `main`; never copy whole files (`git fetch https://github.com/chunkhound/chunkhound.git pull/442/head:pr-442`).
- Each PR ships only contract tests (see AGENTS.md); smoke tests before every commit, full suite before pushing, compared against `main`.
- The full definition of done is in the tracker issue.
- Tracked follow-ups outside the split: [#580](https://github.com/chunkhound/chunkhound/issues/580) read-only lock file location.

## 7. How we integrate and test

There's no long-lived integration branch and no single big PR at the end. Every sub-issue merges to `main` as a small PR, and the feature stays unreachable until P5:

- P1–P3 are refactors and hardening that keep current behavior.
- The hub library (P4) lands in `main`, but nothing in the CLI calls it.
- Issues 15 and 16 turn it on, and only for users who configure `hub.url`.

The whole feature is checked in four layers:

1. contract tests in every sub-issue;
2. a library-level end-to-end test in 14: a real index, packed, served by a local hub, pulled into a cold target, opened and searched;
3. a CLI end-to-end test in 18: `chunkhound pull` and `chunkhound index` in subprocesses, including a corrupted artifact and an install killed halfway. It runs in normal CI;
4. an alpha release check: CI publishes an automatic alpha from `main`, and someone other than the authors runs 18's checklist against a real https hub on Linux, macOS and Windows before the stable release.
