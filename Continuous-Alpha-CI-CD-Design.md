# Continuous Alpha CI/CD — Design

Status: **Proposed**

## Goal

Publish a public PyPI alpha for every successful push to protected `main`, while keeping beta, release candidate, and stable releases deliberate maintainer actions.

## Architecture

```text
push to protected main
  -> ci.yml validates the exact commit
     -> documentation deployment (independent downstream path)
     -> prepare-alpha creates/reuses an alpha tag for github.sha using GITHUB_TOKEN
        -> release-alpha directly calls release-packages.yml with tag and SHA
           -> build and validate artifacts
           -> PyPI: chunkhound-native first, then chunkhound

manual alpha/beta/RC tag push -> release-rc.yml wrapper -> release-packages.yml
published GitHub Release     -> release.yml wrapper    -> release-packages.yml
```

Responsibilities stay separate:

| Component | Responsibility |
|---|---|
| `ci.yml` | Validates code and coordinates alpha deployment after successful main pushes. Documentation is an independent downstream path. |
| `ci.yml / prepare-alpha` | Creates or reuses an annotated alpha tag for the tested SHA with `GITHUB_TOKEN`, and exposes tag/SHA outputs. |
| `ci.yml / release-alpha` | Directly calls the reusable release workflow using those outputs. |
| `release-packages.yml` (new) | Single shared `workflow_call` implementation for distribution builds, install/metadata validation, native-first publication, and failure alerts. |
| `release-rc.yml` | Thin wrapper for manually pushed alpha/beta/RC tags; validates/resolves the tag and calls the shared workflow. |
| `release.yml` | Thin wrapper for published GitHub Releases; resolves the release tag and calls the shared workflow. |

There is **no separate alpha workflow, `workflow_run` handoff, or GitHub App**. The automatically pushed tag does not need to trigger a workflow: CI invokes publication directly. Existing stable/RC release jobs are extracted into one reusable implementation instead of duplicated.

## Alpha version allocation

Track the intended alpha release line in a reviewed repository file:

```toml
# .github/release-channel.toml
[alpha]
base_version = "6.2.0"
```

The coordinator lists existing tags for this line and selects the next unused version:

```text
existing: v6.2.0a1, v6.2.0a2
next:     v6.2.0a3
```

It creates an **annotated** `vX.Y.ZaN` tag on `github.sha` from the push-triggered CI run—the commit CI actually tested, not a newer moving `main` head. Git tags remain the source of truth for Hatch VCS, package metadata, the Rust native-wheel version patch, and artifact traceability.

Reruns are idempotent: if the tested SHA already has an alpha tag, return that tag as an output instead of allocating another version. CI directly invokes the reusable release workflow again, and `skip-existing` handles already published files. No fresh tag-push event is needed.

### Every-push concurrency requirement

The existing shared main CI concurrency group is **not a durable queue**: default Actions concurrency can replace pending runs even with `cancel-in-progress: false`. It cannot guarantee an alpha for every push during bursts of merges.

Before rollout, use reliable queuing where supported, or let main CI runs execute independently and make allocation collision-safe: fetch remote tags, choose the next free number, push without force, and refetch/retry if another run claimed the number. Do not silently drop intermediate successful pushes. Coordinate Pages deployment separately so older runs do not overwrite newer site deployments.

This is an implementation requirement for the every-successful-push goal, not a switch to a latest-main-only channel.

Channel convention:

| Channel | Creator | Example | Trigger |
|---|---|---|---|
| Continuous alpha | `ci.yml / prepare-alpha` | `v6.2.0a43` | Successful push CI on `main` |
| Beta | Maintainer | `v6.2.0b1` | Tag push |
| RC | Maintainer | `v6.2.0rc1` | Tag push |
| Stable | Maintainer | `v6.2.0` | Published GitHub Release |

Before the next alpha after a stable release, update `base_version` in a normal reviewed PR, choosing the intended patch, minor, or major line.

## Explicit reusable release contract

```yaml
# .github/workflows/release-packages.yml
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

Validate the tag format and verify that the tag resolves to `source_sha`. Every build checks out that tag with full history, preserving Hatch VCS version derivation.

**Reusable workflows inherit the caller's event context.** For a main CI call, `github.ref_name` is still the branch—not the new alpha tag. Refactor the native-wheel action to take an explicit `release_tag` input instead of reading `GITHUB_REF_NAME`. Likewise, pass the tag explicitly to native-version validation and failure alerts. Event wrappers resolve their tag/SHA before calling the shared workflow.

## Credentials and permissions: no GitHub App

- `prepare-alpha` uses built-in `GITHUB_TOKEN` with job-scoped `contents: write` to create the tag. Suppression of tag-push workflow triggers is intentional; direct invocation replaces the event handoff.
- Tag rules must allow the Actions identity to create alpha tags. `contents: write` alone cannot bypass restrictive rulesets.
- No GitHub App, private key, installation token, or personal access token is required.
- Release callers grant `contents: read`, `id-token: write`, and `issues: write`. Called jobs narrow permissions where possible; reusable workflows cannot elevate permissions granted by the caller.
- PyPI publication uses GitHub environments and OIDC. Verify trusted-publisher entries for the calling workflows (`ci.yml`, `release-rc.yml`, and `release.yml`) and their publishing environments. Do not assume trust in the old RC workflow or the reusable filename alone covers CI-initiated publication.

## Publishing and package contract

`release-packages.yml` becomes the sole shared publishing implementation, called by CI and the stable/RC wrappers. It validates the tag, builds source/runtime/native artifacts, validates clean installations, and publishes:

1. `chunkhound-native` first;
2. `chunkhound` only after native publication succeeds.

A native build, validation, or publish failure blocks the main package. Existing failure-alert and `skip-existing` retry behavior remains in place.

The built main package must require the **exact matching** native package version. For example:

```text
chunkhound==6.2.0a43
Requires-Dist: chunkhound-native == 6.2.0a43
```

Inject this constraint at build time from the Git-derived version; do not manually edit `pyproject.toml` for every release. Add release validation that inspects built main-wheel metadata for the exact dependency. This makes normal PyPI installation resolve the same matching native package CI tested.

## Job guard and failure behavior

Add the alpha coordinator as a downstream job in `ci.yml`:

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

Failed validation dependencies skip tagging automatically. PRs, merge-queue runs, and manual CI runs never tag. The `needs` graph also waits transitively for the site build and Watchman runtime validation.

Documentation deployment and alpha tagging are independent downstream paths. A Pages deployment outage must not block a validated package release.

For continuous deployment, publishing environments must allow alpha uploads without manual approval. If stable uploads require different controls, configure dedicated alpha environments with matching PyPI OIDC trusted-publisher entries.

| Situation | Result |
|---|---|
| CI fails | No alpha tag and no package publication. |
| Tag allocation/push fails | No release begins; fix and rerun the coordinator. |
| Native build/validation/publish fails | Main package is not published; native failure alert is created. |
| Main package publish fails after native succeeds | Rerun downstream publishing; `skip-existing` makes retries safe. |
| `main` advances while coordinator waits | The alpha still tags the already tested SHA. |

## Implementation checklist

1. Add `.github/release-channel.toml`.
2. Add `prepare-alpha` and `release-alpha` jobs inside `ci.yml` with tag/SHA outputs and `GITHUB_TOKEN` tag creation.
3. Resolve main CI queue behavior for every-push delivery; make allocation collision-safe and reruns idempotent. Coordinate Pages deployment separately.
4. Extract release builds, validation, publication, and alerts into `release-packages.yml`; convert stable/RC workflows into thin callers.
5. Refactor native-wheel actions, version checks, and alerts to accept explicit release tags; verify tag/SHA agreement before building.
6. Permit Actions-created alpha tags, verify caller-aware PyPI OIDC trust, and configure environments for automatic alpha publication.
7. Inject and validate the exact `chunkhound-native` dependency in release artifacts.
8. Document the channel policy and recovery steps in `RELEASING.md`.
