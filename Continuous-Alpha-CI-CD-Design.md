# Continuous Alpha CI/CD — Design

Status: **Proposed**

## Goal

Publish a public PyPI alpha for every successful push to protected `main`, while keeping beta, release candidate, and stable releases deliberate maintainer actions.

## Architecture

```text
push to protected main
  -> ci.yml validates the exact commit
     -> documentation deployment (independent downstream path)
     -> alpha-tag job allocates and pushes an alpha tag for github.sha
  -> release-rc.yml builds, validates, and publishes the tag
  -> PyPI: chunkhound-native first, then chunkhound
```

Responsibilities stay separate:

| Component | Responsibility |
|---|---|
| `ci.yml` | Validation and alpha coordination in separate jobs: Python/Rust tests, native-wheel and Watchman checks, old-Linux checks, docs build/deploy, and downstream alpha tagging. It never uploads packages. |
| `ci.yml / alpha-tag` (new job) | After required validation jobs succeed for a push to `main`, creates one alpha tag. It does not build or publish packages. |
| `release-rc.yml` | Existing deployment workflow for alpha, beta, and RC tags. Builds artifacts, validates installations, and publishes to PyPI. |

This deliberately reuses the established release implementation rather than creating a second build/publish path. There is **no separate `alpha-tag.yml` workflow or `workflow_run` trigger**. Keeping alpha coordination in CI removes cross-workflow completion handling and makes the tested SHA directly available.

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

Reruns are idempotent: if the tested SHA already has an alpha tag, report and reuse that tag instead of allocating another version. Recover failed release jobs separately; an existing tag does not generate a new push event.

### Every-push concurrency requirement

The existing shared main CI concurrency group is **not a durable queue**: default Actions concurrency can replace pending runs even with `cancel-in-progress: false`. It cannot guarantee an alpha for every push during bursts of merges.

Before rollout, use reliable queuing where supported, or let main CI runs execute independently and make allocation collision-safe: fetch remote tags, choose the next free number, push without force, and refetch/retry if another run claimed the number. Do not silently drop intermediate successful pushes. Coordinate Pages deployment separately so older runs do not overwrite newer site deployments.

This is an implementation requirement for the every-successful-push goal, not a switch to a latest-main-only channel.

Channel convention:

| Channel | Creator | Example | Trigger |
|---|---|---|---|
| Continuous alpha | `ci.yml / alpha-tag` | `v6.2.0a43` | Successful push CI on `main` |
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

Each `alpha-tag` job in `ci.yml` uses `actions/create-github-app-token` to mint a short-lived installation token, then uses that token only to push the allocated tag. The App has no PyPI authority. Publishing remains controlled by GitHub environments and PyPI OIDC trusted publishing.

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

## Job guard and failure behavior

Add the alpha coordinator as a downstream job in `ci.yml`:

```yaml
alpha-tag:
  needs:
    - tests
    - rust-checks
    - site-build-validation
    - watchman-rollout-gate
    - native-wheel-smoke-arm64
    - old-linux-wheel-smoke
    - native-dev-macos
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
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
2. Add an `alpha-tag` job inside `ci.yml` plus a small allocation/tagging script using `github.sha`.
3. Resolve main CI queue behavior for every-push delivery; make allocation collision-safe and reruns idempotent. Coordinate Pages deployment separately.
4. Create, install, and authorize the GitHub App; save its App ID and private key as Actions secrets.
5. Keep `release-rc.yml` as the only alpha build/publish workflow and configure environments for automatic alpha publication.
6. Inject and validate the exact `chunkhound-native` dependency in release artifacts.
7. Document the channel policy and recovery steps in `RELEASING.md`.
