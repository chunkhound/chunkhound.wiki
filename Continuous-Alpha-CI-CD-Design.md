# Continuous Alpha CI/CD — Design

Status: **Proposed**

## Goal

Publish a public PyPI alpha for every successful push to protected `main`, while keeping beta, release candidate, and stable releases deliberate maintainer actions.

## Architecture

```text
push to protected main
  -> ci.yml validates the exact commit
  -> alpha-tag.yml allocates and pushes an alpha tag for that tested SHA
  -> release-rc.yml builds, validates, and publishes the tag
  -> PyPI: chunkhound-native first, then chunkhound
```

Responsibilities stay separate:

| Component | Responsibility |
|---|---|
| `ci.yml` | Validation only: Python/Rust tests, native-wheel and Watchman checks, old-Linux checks, docs build/deploy. It never publishes packages. |
| `alpha-tag.yml` (new) | Release coordinator only. After successful push-triggered `main` CI, creates one alpha tag. It does not build or publish packages. |
| `release-rc.yml` | Existing deployment workflow for alpha, beta, and RC tags. Builds artifacts, validates installations, and publishes to PyPI. |

This deliberately reuses the established release implementation rather than creating a second build/publish path.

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

It creates an **annotated** `vX.Y.ZaN` tag on `github.event.workflow_run.head_sha`—the commit CI actually tested, not a newer moving `main` head. Git tags remain the source of truth for Hatch VCS, package metadata, the Rust native-wheel version patch, and artifact traceability.

Use a workflow-wide concurrency group for alpha allocation. This prevents close-together successful `main` commits from choosing the same `aN` value.

Channel convention:

| Channel | Creator | Example | Trigger |
|---|---|---|---|
| Continuous alpha | `alpha-tag.yml` | `v6.2.0a43` | Successful push CI on `main` |
| Beta | Maintainer | `v6.2.0b1` | Tag push |
| RC | Maintainer | `v6.2.0rc1` | Tag push |
| Stable | Maintainer | `v6.2.0` | Published GitHub Release |

Before the next alpha after a stable release, update `base_version` in a normal reviewed PR, choosing the intended patch, minor, or major line.

## GitHub App for tag creation

Use a repository-scoped GitHub App, for example `chunkhound-alpha-release-bot`, because tags pushed with the built-in `GITHUB_TOKEN` do not trigger `release-rc.yml`.

One-time administrator setup:

1. Create the GitHub App with **Contents: read and write** only; webhooks are not required.
2. Install it only on `chunkhound/chunkhound`.
3. Permit the App in the `v*` tag ruleset.
4. Store `ALPHA_RELEASE_APP_ID` and `ALPHA_RELEASE_APP_PRIVATE_KEY` as Actions secrets.

Each `alpha-tag.yml` run uses `actions/create-github-app-token` to mint a short-lived installation token, then uses that token only to push the allocated tag. The App has no PyPI authority. Publishing remains controlled by GitHub environments and PyPI OIDC trusted publishing.

## Publishing and package contract

`release-rc.yml` remains the sole publishing implementation. It validates the tag, builds source/runtime/native artifacts, validates clean installations, and publishes:

1. `chunkhound-native` first;
2. `chunkhound` only after native publication succeeds.

A native build, validation, or publish failure blocks the main package. Existing failure-alert and `skip-existing` retry behavior remains in place.

The built main package must require the **exact matching** native package version. For example:

```text
chunkhound==6.2.0a43
Requires-Dist: chunkhound-native == 6.2.0a43
```

Inject this constraint at build time from the Git-derived version; do not manually edit `pyproject.toml` for every release. Add release validation that inspects built main-wheel metadata for the exact dependency. This makes normal PyPI installation resolve the same matching native package CI tested.

## Trigger guard and failure behavior

`alpha-tag.yml` is triggered from completed `CI` workflow runs and must proceed only when both conditions are true:

- CI concluded successfully;
- the CI run was caused by a `push` to `main`, not a pull request or manual workflow run.

| Situation | Result |
|---|---|
| CI fails | No alpha tag and no package publication. |
| Tag allocation/push fails | No release begins; fix and rerun the coordinator. |
| Native build/validation/publish fails | Main package is not published; native failure alert is created. |
| Main package publish fails after native succeeds | Rerun downstream publishing; `skip-existing` makes retries safe. |
| `main` advances while coordinator waits | The alpha still tags the already tested SHA. |

## Implementation checklist

1. Add `.github/release-channel.toml`.
2. Add `alpha-tag.yml` plus a small alpha allocation/tagging script.
3. Create, install, and authorize the GitHub App; save its App ID and private key as Actions secrets.
4. Keep `release-rc.yml` as the only alpha build/publish workflow.
5. Inject and validate the exact `chunkhound-native` dependency in release artifacts.
6. Document the channel policy and recovery steps in `RELEASING.md`.
