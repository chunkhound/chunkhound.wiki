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
published GitHub Release     -> existing release.yml (unchanged independent path)
```

Responsibilities stay separate:

| Component | Responsibility |
|---|---|
| `ci.yml` | Validates code and coordinates alpha deployment after successful main pushes. Documentation is an independent downstream path. |
| `ci.yml / prepare-alpha` | Creates or reuses an annotated alpha tag for the tested SHA with `GITHUB_TOKEN`, and exposes tag/SHA outputs. |
| `ci.yml / release-alpha` | Directly calls the reusable release workflow using those outputs. |
| `release-packages.yml` (new) | Reusable prerelease-only `workflow_call` implementation for builds, validation, native-first publication, and alerts. Used by CI and the RC wrapper, not stable releases. |
| `release-rc.yml` | Thin wrapper for manually pushed alpha/beta/RC tags; validates/resolves the tag and calls the shared workflow. |
| `release.yml` | Official stable-release workflow, left completely unchanged with its existing jobs and dependencies. |

There is **no separate alpha workflow, `workflow_run` handoff, or GitHub App**. The automatically pushed tag does not need to trigger a workflow: CI invokes publication directly. Only the prerelease path is refactored. The stable release implementation remains independent; some duplication is intentional to isolate risk.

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

**Reusable workflows inherit the caller's event context.** For a main CI call, `github.ref_name` is still the branch—not the new alpha tag. Add a prerelease-specific native-wheel adapter/action that takes `release_tag` rather than reading `GITHUB_REF_NAME`. Pass the tag explicitly to prerelease version checks and alerts. Do not modify actions or scripts consumed by the stable workflow. The prerelease wrapper resolves tag/SHA before calling the reusable workflow.

## Credentials and permissions: no GitHub App

- `prepare-alpha` uses built-in `GITHUB_TOKEN` with job-scoped `contents: write` to create the tag. Suppression of tag-push workflow triggers is intentional; direct invocation replaces the event handoff.
- Tag rules must allow the Actions identity to create alpha tags. `contents: write` alone cannot bypass restrictive rulesets.
- No GitHub App, private key, installation token, or personal access token is required.
- Release callers grant `contents: read`, `id-token: write`, and `issues: write`. Called jobs narrow permissions where possible; reusable workflows cannot elevate permissions granted by the caller.
- PyPI prerelease publication uses dedicated GitHub environments and additive OIDC trusted-publisher entries for `ci.yml` and `release-rc.yml`. Preserve stable trusted-publisher entries and existing environments. Do not assume the reusable filename alone establishes caller trust.

## Hard constraint: official release stays unchanged

Do not modify `release.yml` or any of its dependencies:

- published-GitHub-Release trigger, jobs, dependency graph, and runner matrices;
- distribution builds, install/version validation, native-first publication, and failure alerts;
- existing composite actions and release scripts;
- shared package/build configuration, version derivation, and stable artifact metadata;
- stable permissions, OIDC trusted-publisher entries, and existing `pypi` / `pypi-native` environments and approval rules.

Create the reusable prerelease implementation alongside the stable path. Use isolated prerelease adapters or artifact preparation where behavior must differ; do not alter shared stable helpers. Some duplication is an intentional trade-off to protect the official release.

Create dedicated prerelease environments, for example `pypi-prerelease` and `pypi-prerelease-native`, with new trusted-publisher entries. Permit Actions-created alpha tags without weakening protections on beta/RC/stable tags.

## Publishing and package contract

`release-packages.yml` becomes the shared **prerelease** publishing implementation, called by CI and the RC wrapper only. It validates the tag, builds source/runtime/native artifacts, validates clean installations, and publishes:

1. `chunkhound-native` first;
2. `chunkhound` only after native publication succeeds.

A native build, validation, or publish failure blocks the main package. Existing failure-alert and `skip-existing` retry behavior remains in place.

The built main package must require the **exact matching** native package version. For example:

```text
chunkhound==6.2.0a43
Requires-Dist: chunkhound-native == 6.2.0a43
```

Inject this constraint only during isolated prerelease artifact preparation from the Git-derived version. Do not change shared `pyproject.toml`, build hooks, or stable metadata. Validate the prerelease main-wheel dependency before upload. Stable artifacts retain their current dependency contract.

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

For continuous deployment, dedicated prerelease environments must allow alpha uploads without manual approval. Leave existing stable environments, approval rules, and trusted-publisher entries untouched.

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
4. Create reusable prerelease builds, validation, publication, and alerts in `release-packages.yml`; convert only `release-rc.yml` into a thin caller. Keep `release.yml` unchanged.
5. Add prerelease-specific native-wheel adapters for explicit tags; verify tag/SHA agreement. Do not modify stable actions or scripts.
6. Permit Actions-created alpha tags without weakening stable-tag protections; add dedicated prerelease environments and caller-aware OIDC entries without changing stable settings.
7. Inject and validate the exact native dependency only in prerelease artifacts, keeping shared configuration and stable metadata unchanged.
8. Document the channel policy and recovery steps in `RELEASING.md`.
