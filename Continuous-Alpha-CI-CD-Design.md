# Continuous Alpha CI/CD — Design

Status: **Agreed design; implementation pending**

## Goal and decisions

- Publish to real **PyPI**, not TestPyPI.
- **Each successful main build gets the next available alpha tag.** Numbers follow allocation order, not source commit order.
- The explicitly requested, immutable **release tag is the single source of truth** for the release version and source commit.
- CI calls a reusable release workflow directly; **no GitHub App is needed**.
- Stable-release **behavior stays unchanged**. Code may be refactored, and OIDC may be reconfigured.
- Keep existing manual GitHub Actions reruns and `skip-existing`; add no automatic publication-retry or special artifact-storage system.

## Architecture

```text
push to protected main
  -> ci.yml validates the exact commit
     -> documentation deployment (independent downstream path)
     -> prepare-alpha creates/reuses a tag for github.sha using GITHUB_TOKEN
        -> release-alpha directly calls release-packages.yml with tag and SHA
           -> build and validate distributions
           -> publish chunkhound-native first, then chunkhound

manual alpha/beta/RC tag push -> release-rc.yml wrapper -> release-packages.yml
published GitHub Release     -> release.yml wrapper    -> release-packages.yml
```

| Component | Responsibility |
|---|---|
| `ci.yml` | Existing validation and documentation deployment, plus alpha preparation and a direct reusable release call after successful main pushes. |
| `prepare-alpha` | Allocate/create or reuse an annotated tag for the tested SHA; output `release_tag` and `source_sha`. |
| `release-alpha` | Call the reusable release workflow with those outputs. |
| `release-packages.yml` (new) | Shared `workflow_call` implementation for builds, artifact validation, native-first publication, and alerts. |
| `release-rc.yml` | Thin wrapper for manual alpha/beta/RC tags. |
| `release.yml` | Thin wrapper for published GitHub Releases, preserving current stable-release behavior. |

The automatically pushed tag does not need to trigger another workflow: CI calls publication directly. This avoids an App credential and removes duplicate stable/RC release implementations.

## Alpha allocation

Track the intended next release line in a reviewed file:

```toml
# .github/release-channel.toml
[alpha]
base_version = "6.2.0"
```

Inspect remote tags for that line and choose the next available number:

```text
existing: v6.2.0a1, v6.2.0a2
next:     v6.2.0a3
```

Tag `github.sha` from the push-triggered CI run, never a newer moving main tip. The configuration guides tag creation only; after creation, the tag controls the release.

**Allocation order is intentional.** An older commit may finish CI later and receive a higher alpha number. The highest alpha means the latest allocated release, not necessarily the newest source commit. No commit-order queue is required.

Handle concurrent allocation by fetching remote tags, pushing without force, and refetching/retrying a version-name collision. A retry of the same main build reuses its existing tag rather than creating another alpha. Ensure simultaneous reruns do not assign multiple tags to the same build.

The existing main CI concurrency group can replace pending runs even with `cancel-in-progress: false`. Change it so main builds are not silently discarded—for example, allow independent main runs with collision-safe allocation. Coordinate Pages deployment separately so older runs do not overwrite newer documentation.

| Channel | Creator | Example | Trigger |
|---|---|---|---|
| Continuous alpha | CI | `v6.2.0a43` | Successful main push build |
| Beta | Maintainer | `v6.2.0b1` | Tag push |
| RC | Maintainer | `v6.2.0rc1` | Tag push |
| Stable | Maintainer | `v6.2.0` | Published GitHub Release |

Update `base_version` by reviewed PR when moving to the next intended release line. Within the same base, alphas sort below beta, RC, and stable versions; users testing a particular alpha can install its exact version.

## Tag is the version source of truth

The reusable workflow accepts explicit inputs:

```yaml
on:
  workflow_call:
    inputs:
      release_tag:
        required: true
        type: string
      source_sha:
        required: true
        type: string
```

1. Validate the tag format and verify that it resolves to `source_sha`.
2. Check out that source with full history.
3. Strip the leading `v` once to derive the exact package version.
4. Pass that version explicitly to both package builds; never let Git select among multiple tags on the same commit.

For the main package, override Hatch VCS discovery during building:

```yaml
- name: Build main distributions
  env:
    SETUPTOOLS_SCM_PRETEND_VERSION: ${{ needs.prepare.outputs.version }}
  run: uv build
```

For the native package, pass the explicit version to the existing Cargo patching logic, converting PEP 440 to Cargo SemVer:

```text
release tag:    v6.2.0a43
main version:  6.2.0a43
Cargo version: 6.2.0-a43
native wheel:  6.2.0a43
```

Verify all main/native artifact versions against the requested tag, including embedded main version and sdist rebuild behavior. Protect tags against moving or overwriting.

**Reusable workflows inherit caller event context.** A main caller still has `github.ref_name == main`. Refactor shared actions, version gates, and alerts to consume the explicit tag/version rather than infer them from `GITHUB_REF_NAME`. Manual wrappers resolve the tag and source SHA before calling.

## Stable behavior must remain unchanged

Refactoring `release.yml`, shared actions/scripts, and OIDC configuration is allowed. Preserve the externally visible stable contract:

- publishing a GitHub Release remains the stable trigger;
- main and native versions match the requested release tag;
- the same distribution types and supported platform matrix are produced;
- stable dependency semantics remain unchanged;
- existing validation gates, native-first publication, approval controls, failure alerts, and manual rerun behavior remain equivalent.

Use regression checks to verify this contract, including multiple tags on the same SHA. Sharing implementation does not require changing stable behavior. Any exact-native pairing change is alpha-specific, not a silent stable dependency change.

## Permissions and OIDC

- `prepare-alpha` uses built-in `GITHUB_TOKEN` with job-scoped `contents: write`. Its tag push intentionally does not trigger `release-rc.yml`.
- Tag rules must allow Actions to create alpha tags without weakening stable-tag protection. Token permission alone does not bypass a ruleset.
- No App ID, private key, installation token, or PAT is required.
- Release callers grant the required `contents: read`, `id-token: write`, and `issues: write`; called jobs narrow permissions. A reusable workflow cannot elevate caller permissions.
- Reconfigure production PyPI Trusted Publishing for the actual callers (`ci.yml`, `release-rc.yml`, `release.yml`) and publishing environments. Verify caller-aware OIDC trust rather than assuming the reusable filename alone is sufficient.
- Alpha publication must not require manual approval. Separate alpha environments can provide this while preserving existing stable approval controls.

## Publication and validation

The shared workflow builds and validates main source/runtime distributions and the native wheel matrix before publication. Preserve current clean-install checks and native failure alerts.

Publish `chunkhound-native` first; publish `chunkhound` only after native publication succeeds.

For alpha artifacts, the proposed dependency contract is exact pairing:

```text
chunkhound==6.2.0a43
Requires-Dist: chunkhound-native == 6.2.0a43
```

Make alpha artifact preparation preserve this pin in both wheels and the final sdist, and check that a wheel rebuilt from that sdist retains it. Stable artifacts keep their current dependency semantics.

## CI guard

```yaml
prepare-alpha:
  needs:
    - tests
    - rust-checks
    - site-build-validation
    - watchman-rollout-gate
    - native-wheel-smoke-arm64
    - old-linux-wheel-smoke
    - native-dev-macos
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  permissions:
    contents: write
  # Create/reuse tag; output release_tag and source_sha.

release-alpha:
  needs: prepare-alpha
  permissions:
    contents: read
    id-token: write
    issues: write
  uses: ./.github/workflows/release-packages.yml
  with:
    release_tag: ${{ needs.prepare-alpha.outputs.release_tag }}
    source_sha: ${{ needs.prepare-alpha.outputs.source_sha }}
```

Failed validation skips alpha preparation. PR, merge-queue, and manual CI runs do not allocate alphas. Pages deployment is not a prerequisite for package publication.

## Failures and manual reruns

Keep the existing recovery model; **no new automatic release-retry flow**:

| Failure | Response |
|---|---|
| CI validation fails | No alpha tag or publication. |
| Tag creation fails | Fix and manually rerun; reuse a previously created tag if present. |
| Native build/validation/publication fails | Main publication stays blocked; use existing failure alert and manually rerun failed jobs. |
| Main publication fails after native succeeds | Manually rerun failed publication jobs. |

Use existing Actions artifacts and `skip-existing: true` on PyPI uploads. Prefer rerunning failed publication jobs, which normally reuse the built artifacts. Full workflow reruns may rebuild and overwrite Actions artifacts, as today. A partially published version may then retain earlier files on PyPI; accept this existing limitation for the first step rather than adding a checksum registry, durable artifact store, or custom recovery system.

## Implementation checklist

1. Add the alpha base-version file.
2. Add `prepare-alpha` and `release-alpha` to CI with collision-safe allocation and idempotent reruns.
3. Ensure main concurrency does not discard builds; coordinate Pages independently.
4. Extract shared release jobs into `release-packages.yml`; make stable/RC workflows thin callers while preserving stable behavior.
5. Pass explicit tag/version/SHA inputs and verify all artifact versions.
6. Configure tag permissions, OIDC trust, and approval environments.
7. Validate alpha native pairing through wheels and sdist rebuilds without changing stable dependency semantics.
8. Update `RELEASING.md` with channel rules and existing manual recovery procedures. Add no automatic publication retries or special storage.
