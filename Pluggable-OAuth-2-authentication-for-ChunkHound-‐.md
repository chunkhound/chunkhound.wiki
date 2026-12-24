## Contents

1. [Summary](#1-summary)
2. [TrueFoundry protocol](#2-truefoundry-protocol)
3. [Architecture](#3-architecture)
4. [Configuration](#4-configuration)
5. [Provider wiring](#5-provider-wiring)
6. [Login experience](#6-login-experience)
7. [Security notes](#7-security-notes)
8. [Tests](#8-tests-contract-level)
9. [Files](#9-files)
10. [Development plan](#10-development-plan)
11. [Documentation](#11-documentation-public-website)
12. [Open items](#12-open-items)

## 1. Summary

Today ChunkHound authenticates with a static `api_key` string captured when a provider is built. A TrueFoundry gateway behind enterprise SSO requires single sign-on, so a static key does not work: tokens last about 7 days and the refresh token rotates on every use.

| Topic | Design |
|---|---|
| **Two modes** | `api_key` (default, unchanged) and `oauth` (new). Chosen per role. LLM now; embedding and rerank can adopt it later. |
| **Extensible** | An `AuthProvider` interface plus a registry. Third parties add their own OAuth 2 provider through a Python entry point, with no change to ChunkHound. |
| **Library, not hand-rolled** | **Authlib** handles HTTP transport, token objects and expiry. TrueFoundry's device flow is a thin plugin on top. |
| **Explicit login** | `chunkhound auth login`. Index and MCP never prompt; they refresh silently or fail with a clear message. |

> **Scope for this phase.** TrueFoundry OAuth is wired for the **LLM** role only, because the TrueFoundry gateway in use has no embedding or rerank endpoints. The framework is role-agnostic and auth is configured per role, so adding embedding or rerank later (for TrueFoundry or any other OAuth provider) is a config and wiring change, not a redesign.

> **Backward compatible.** `auth_method` defaults to `api_key`, so existing configs behave exactly as before.

## 2. TrueFoundry protocol

TrueFoundry sign-in uses an OAuth 2.0 device-code flow over its own JSON endpoints.

```mermaid
sequenceDiagram
    participant CLI as ChunkHound CLI
    participant B as User's browser
    participant CP as TrueFoundry control plane
    participant GW as LLM gateway

    CLI->>CP: 1. POST /oauth2/device-authorize {tenantName}
    CP-->>CLI: deviceCode, userCode, verificationURIComplete
    CLI->>B: 2. open verification URL (https, allow-listed host)
    B->>CP: 3. user signs in with enterprise SSO and approves
    loop every interval seconds
        CLI->>CP: 4. POST /oauth2/token {grantType: device_code, deviceCode}
        CP-->>CLI: HTTP 202 pending
    end
    CLI->>CP: 5. POST /oauth2/token (poll again after approval)
    CP-->>CLI: accessToken (JWT, ~7 days) + refreshToken
    CLI->>GW: 6. Authorization: Bearer accessToken (chat completions)
    Note over CLI,CP: Renewal: grantType=refresh_token returns a NEW access token<br/>and a NEW refresh token. The old refresh token is then rejected.
```

| Item | Value |
|---|---|
| Device authorize | `POST {control_plane}/api/svc/v1/oauth2/device-authorize` with `{tenantName}` |
| Token / refresh | `POST {control_plane}/api/svc/v1/oauth2/token` with `grantType` = `device_code` or `refresh_token`, `returnJWT: true` |
| Gateway | OpenAI-compatible, `.../api/llm`. Models are named `<virtual-account>/<model>`. |
| Token lifetime | ~7 days. Refresh 5 minutes before expiry. |
| Refresh token | **One-time use**, so concurrent refreshes must be serialized. |

> **Note:** the control-plane URL, gateway URL and tenant observed in the existing setup are **dev** values. They are configuration here, never constants.

## 3. Architecture

```mermaid
flowchart LR
    classDef new fill:#effaf3,stroke:#1a7f4b,stroke-width:1.5px,color:#1f2933
    classDef chg fill:#fff7ed,stroke:#b45309,stroke-width:1.5px,color:#1f2933
    classDef del fill:#fef2f2,stroke:#b91c1c,stroke-width:1.5px,stroke-dasharray:5 4,color:#1f2933
    classDef lat fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,stroke-dasharray:5 4,color:#1f2933

    subgraph Consumers
        LLM["CHANGED<br/>OpenAI-compatible LLM<br/>api_key = auth.get_token"]:::chg
        EMB["LATER<br/>OpenAI-compatible embeddings<br/>same one-line change"]:::lat
        RR["LATER<br/>Rerank (httpx) / VoyageAI SDK<br/>per-request header, rebuild client"]:::lat
        OLD["DELETED<br/>Static api_key capture"]:::del
    end

    subgraph Config
        LC["CHANGED<br/>LLMConfig<br/>+ auth_method, oauth_provider, oauth_options"]:::chg
        EC["LATER<br/>EmbeddingConfig<br/>same fields"]:::lat
    end

    subgraph Auth["New package chunkhound/auth"]
        AP["NEW<br/>AuthProvider (interface)<br/>get_token, login, logout, status"]:::new
        REG["NEW<br/>Registry<br/>register_auth_provider<br/>entry points: chunkhound.auth_providers"]:::new
        RES["NEW<br/>resolve_auth(config)"]:::new
        AK["NEW<br/>ApiKeyAuth<br/>static key, today's behavior"]:::new
        DF["NEW<br/>DeviceFlowOAuthProvider (abstract)<br/>request_device_code, poll_token, refresh"]:::new
        TF["NEW<br/>TrueFoundryAuth<br/>built-in plugin"]:::new
        TP["NEW<br/>Third-party provider<br/>external, via entry point"]:::new
        TS["NEW<br/>Token store<br/>~/.chunkhound/auth/provider.json (0600)"]:::new
        FL["NEW<br/>File lock<br/>serializes refresh"]:::new
        AL["NEW<br/>Authlib<br/>new dependency"]:::new
    end

    LLM -. uses .-> AP
    EMB -. uses .-> AP
    RR -. uses .-> AP
    OLD -. replaced by .-> AP
    LC -. read by .-> RES
    EC -. read by .-> RES
    RES -. looks up .-> REG
    AK -- implements --> AP
    DF -- implements --> AP
    TF -- extends --> DF
    TP -- extends --> DF
    DF -. uses .-> TS
    TS -. guarded by .-> FL
    DF -. uses .-> AL
```

**Reading the diagram.** `AuthProvider` is the interface. `ApiKeyAuth` and the abstract `DeviceFlowOAuthProvider` implement it. `TrueFoundryAuth` and any third-party provider extend `DeviceFlowOAuthProvider` and supply only the three protocol hooks. Consumers depend on the interface, never on a concrete class. The only deletion is the static `api_key` capture, which the interface replaces.

Providers depend only on the `AuthProvider` interface. A single `resolve_auth(config)` helper, shared by the embedding factory and the LLM manager, returns `ApiKeyAuth` or the registered OAuth provider.

### New package `chunkhound/auth/`

| Module | Responsibility |
|---|---|
| `base.py` | `AuthProvider` ABC and `AuthRequiredError` (message says *run `chunkhound auth login <provider>`*) |
| `static.py` | `ApiKeyAuth`: today's behavior behind the same interface |
| `token_store.py` | Mode 0600 JSON file, atomic write, cross-process lock; re-reads after taking the lock |
| `oauth.py` | `DeviceFlowOAuthProvider`: expiry buffer, locking, Authlib token handling. Subclasses implement three hooks. |
| `registry.py` | `register_auth_provider`, `get_auth_provider`, entry-point discovery |
| `truefoundry.py` | Built-in `"truefoundry"` plugin |

### How another provider plugs in

```python
class MyIdpAuth(DeviceFlowOAuthProvider):
    name = "my-idp"
    async def request_device_code(self): ...   # start the flow
    async def poll_token(self, device): ...    # exchange the device code
    async def refresh(self, refresh_token): ...# renew tokens
```

```toml
# In the plugin's own package, never in ChunkHound: its pyproject.toml
[project.entry-points."chunkhound.auth_providers"]
my-idp = "my_pkg.auth:MyIdpAuth"
```

Providers that are not device-flow based can implement `AuthProvider` directly.

## 4. Configuration

New fields on `LLMConfig` now, and on `EmbeddingConfig` when embedding and rerank gain OAuth support. Both use the same shape:

| Field | Meaning |
|---|---|
| `auth_method` | `"api_key"` (default) or `"oauth"` |
| `oauth_provider` | Registered name, for example `"truefoundry"`. Required when `auth_method="oauth"`. |
| `oauth_options` | Provider-specific: `control_plane_url`, `tenant`, `verification_hosts`, and so on |

### Mutual exclusion: `api_key` and OAuth never mix

Contradictory settings are a **config error**, raised when the config loads and before any network call, so CLI, index and MCP all fail the same way. The check runs on the **final merged config**, so it also catches conflicts across layers.

| Configuration | Result |
|---|---|
| `auth_method="oauth"` and an `api_key` set (file, env var or CLI flag) | Error |
| `auth_method="api_key"` (the default) and `oauth_provider` or `oauth_options` set | Error: set `auth_method: "oauth"` or remove the OAuth settings. Never guessed. |
| `auth_method="oauth"` without `oauth_provider`, or with an unregistered provider | Error: lists the registered provider names |
| Exactly one method configured | OK |

Example message: *Conflicting authentication settings for llm: auth_method is "oauth" but an api_key is also set (from CHUNKHOUND_LLM_API_KEY). Use one: remove the api_key, or set auth_method to "api_key".* The message names the fields, the source when known, and the fix. It never prints a key value.

- **Cross-layer conflicts are caught.** A stray `CHUNKHOUND_LLM_API_KEY` or `--llm-api-key` combined with `auth_method: "oauth"` from a config file is an error, not a silent override.
- **One shared check.** A single helper, used by a `model_validator` on the config (the same pattern as the existing rerank validation). `resolve_auth` repeats it, so configs built outside the normal loader cannot bypass it.
- **Phase 1 limit:** the rule applies to the whole `llm` section. Roles in one section that need different methods (for example `utility_provider` on an API-key provider and `synthesis_provider` on TrueFoundry OAuth) are rejected with a clear message rather than guessed at.

Environment variables follow the existing pattern, for example `CHUNKHOUND_EMBEDDING__AUTH_METHOD=oauth`.

**Mode 1: API key (unchanged)**

```json
{
  "embedding": {
    "provider": "openai",
    "base_url": "https://gw.example/api/llm",
    "api_key": "sk-...",
    "model": "text-embedding-3-small"
  }
}
```

**Mode 2: OAuth (TrueFoundry)**

```json
{
  "llm": {
    "provider": "truefoundry",
    "base_url": "https://<gateway>/api/llm",
    "auth_method": "oauth",
    "oauth_provider": "truefoundry",
    "oauth_options": {
      "control_plane_url": "https://<ctrl>",
      "tenant": "<tenant>"
    },
    "model": "<account>/<model>"
  }
}
```

## 5. Provider wiring

| Consumer | Today | With auth providers | Phase |
|---|---|---|---|
| OpenAI-compatible LLM | `AsyncOpenAI(api_key="…")` built once | Pass `api_key=auth.get_token`. The installed openai 2.2.0 accepts an async callable and calls it per request, so token rotation works with no client rebuild. | **Now** |
| OpenAI-compatible embeddings | Same pattern | Same one-line change. Not wired to TrueFoundry now, because that gateway has no embedding endpoint. | Later (no redesign) |
| Rerank (raw httpx) | Static `Authorization` header | Header built per request from `await auth.get_token()` | Later (no redesign) |
| VoyageAI SDK | `voyageai.Client(api_key: str)` | The SDK accepts only a static string, so rebuild the client when the token changes. Only needed if a Voyage service adopts OAuth. | Later (no redesign) |
| LLM provider `truefoundry` | n/a | New `OpenAICompatibleSpec` following the registry checklist, with an overridable base URL and no baked-in model names | **Now** |
| Sync availability checks | Check the key string | Check that a stored credential exists. They never trigger a network refresh. | **Now** |

## 6. Login experience

```text
chunkhound auth login truefoundry     # opens browser, prints user code, stores tokens
chunkhound auth status                # who is signed in, expiry
chunkhound auth logout truefoundry
```

This follows the common pattern (`gh auth login`, `gcloud auth login`, `codex login`): login is an explicit interactive command.

| Situation | Behavior |
|---|---|
| `chunkhound index` / `chunkhound mcp`, token valid | Uses it |
| Token within 5 minutes of expiry | Silent refresh under the file lock |
| Refresh token expired or revoked | Fails with `AuthRequiredError`: "run `chunkhound auth login truefoundry`". Never prompts, so a stdio MCP server is never blocked. |

## 7. Security notes

- Token file mode 0600, written atomically (temp file then rename).
- **Refresh serialization:** a cross-process lock, then re-read the file, because another process may have rotated the token already.
- The verification URL comes from the network and is untrusted: only https, only allow-listed hosts, opened without a shell.
- TLS errors abort immediately. A corporate CA is honored through the existing `ssl_verify` or `SSL_CERT_FILE` settings.
- Tokens are `SecretStr`, never logged or shown in `repr`.
- No `print()` in MCP code paths.

## 8. Tests (contract level)

Only the TrueFoundry server is faked (`httpx.MockTransport`).

- Default `api_key` mode behaves as before.
- Contradictory config raises a clear error (parametrized): `api_key` plus `oauth` in one file; `api_key` from env or CLI plus `oauth` from a file; OAuth settings while `auth_method` is `api_key`; `oauth` without a provider; unknown provider. The message names the fields and the fix and never contains the key value.
- Device flow: authorize, pending (202), token; the stored file is 0600.
- Refresh rotation: the old refresh token is rejected after use; concurrent refreshes happen exactly once.
- Expired refresh token gives `AuthRequiredError` with the login hint and no prompt.
- A provider registered via the registry or an entry point works from config.
- A non-https or non-allow-listed verification URL is refused.
- Tokens never appear in logs or `repr`.
- LLM requests carry the current bearer token after rotation.
- Auth is resolved per role: an LLM using `oauth` next to an embedding using `api_key` works, which protects the later embedding and rerank extension.

Gates: `make lint`, `uv run mypy chunkhound`, smoke tests, then the full suite. Manual check against a real TrueFoundry deployment: `auth login`, an LLM synthesis call through the MCP server, and forced token expiry to confirm silent refresh.

## 9. Files

| Area | Files |
|---|---|
| New | `chunkhound/auth/{base,static,token_store,oauth,registry,truefoundry}.py`, `chunkhound/api/cli/commands/auth.py` |
| Config (modify) | `core/config/{llm_config,provider_registry}.py`, `llm_manager.py`. Deferred: `embedding_config.py`, `embedding_factory.py`. The shared `resolve_auth` helper is written now. |
| Providers (modify) | `providers/llm/openai_compatible_provider.py` now. Deferred: `providers/embeddings/{openai_provider,voyageai_provider}.py` (same pattern, no redesign). |
| Project (modify) | `pyproject.toml` (adds the `authlib` and `filelock` dependencies only; plugins declare the entry-point group in their own packages), CLI parser, `CHANGELOG.md`, docs and site provider catalog |

## 10. Development plan

One commit per step. Run the smoke tests before every commit.

### Phase A: Foundation (no behaviour change for existing users)

| # | Step | Done when |
|---|---|---|
| 0 | **Prep and spike.** Branch, add `authlib` and `filelock`, build the fake TrueFoundry server as a shared test fixture. Spike: can Authlib's async client send TrueFoundry's JSON device flow? | Fixture works and the Authlib decision is made. Fallback: plain `httpx` plus Authlib's `OAuth2Token`. |
| 1 | **Core interfaces.** `AuthProvider`, `AuthRequiredError`, `ApiKeyAuth`. | `ApiKeyAuth("k").get_token()` returns `"k"`; mypy clean. |
| 2 | **Token store.** Atomic 0600 JSON file plus the file lock. | Tests: round trip, atomic write, two concurrent writers. |
| 3 | **`DeviceFlowOAuthProvider`.** Valid token, else lock, re-read, refresh once, save. Rejected refresh raises `AuthRequiredError`. | Dummy-subclass tests: one refresh under concurrency, login hint on expiry, 5-minute buffer. |

### Phase B: TrueFoundry and wiring

| # | Step | Done when |
|---|---|---|
| 4 | **`TrueFoundryAuth`.** Three hooks, verification-URL allowlist, shell-free browser open. | Fake-server tests: pending (202) then success, rotation, timeout, unsafe URL refused. |
| 5 | **Registry.** `register_auth_provider`, `get_auth_provider`, `truefoundry` registered in code. | Unknown name gives a clear error; a test-registered provider resolves. Entry-point discovery last, deferrable. |
| 6 | **Config.** `LLMConfig` fields with `description` text (the docs generator fails without it), the mutual-exclusion validation, env and CLI flags, `resolve_auth`. | Default config unchanged; every contradictory combination in the table above raises a clear error. |
| 7 | **LLM wiring.** `api_key=auth.get_token`, plus the `truefoundry` spec per the registry checklist. | Existing LLM tests pass; requests carry the current token after rotation. |

### Phase C: User-facing

| # | Step | Done when |
|---|---|---|
| 8 | **CLI.** `auth login`, `status`, `logout`. | Login works against the fake server; `status` shows expiry; `logout` removes the file. |
| 9 | **Non-interactive path.** Expired login gives a clean error with the login hint. No prompts, no `print()` in MCP code. | Test shows an expired refresh token never blocks or prompts. |
| 10 | **Documentation.** See [section 11](#11-documentation-public-website). | Site builds, drift tests pass. |

### Phase D: Delivery

| # | Step | Done when |
|---|---|---|
| 11 | **Quality gates and manual test.** Lint, mypy, smoke, full suite. Manual: log in on the dev TrueFoundry, run an LLM call over MCP, force token expiry. | All green; silent refresh confirmed. |
| 12 | **PR** to the ChunkHound GitHub repository, after `make lint`, `uv run mypy chunkhound`, the smoke tests and the full suite pass. | Ready for review. |

### Delivery split (four independent deliveries)

The phases above are sequential layers, so they are not a good unit of parallel work. For four developers the work is split by component instead. Each delivery codes against the `AuthProvider` interface and test doubles, not against the other deliveries.

| Delivery | Steps | Scope | Depends only on |
|---|---|---|---|
| **1. Auth core** | 1, 2, 3, 5 | `AuthProvider`, `AuthRequiredError`, `ApiKeyAuth`, token store and file lock, `DeviceFlowOAuthProvider`, registry | Nothing |
| **2. TrueFoundry plugin** | 0, 4 | Fake TrueFoundry server fixture, Authlib spike, `TrueFoundryAuth`, verification-URL allowlist, shell-free browser open | Signature of the three `DeviceFlowOAuthProvider` hooks |
| **3. Config and LLM wiring** | 6, 7 | `LLMConfig` fields, mutual-exclusion validation, env and CLI flags, `resolve_auth`, `api_key=auth.get_token`, `truefoundry` provider spec | Interface and registry lookup. Tested with `ApiKeyAuth` and a dummy registered provider. |
| **4. CLI and docs** | 8, 9, 10 | `auth login`, `status`, `logout`, non-interactive error path, authentication docs page, worked example | Interface and registry. Tested with a fake provider. |

- **Contract first.** Deliveries 2-4 start in parallel only after a small PR of stubs is merged: `base.py` (interface and error) plus the `DeviceFlowOAuthProvider` and registry signatures. Delivery 1 owns it.
- **Shared fixture.** Delivery 2 owns the fake TrueFoundry server. Delivery 4 reuses it, and can start with its own dummy provider.
- **Integration.** Step 11 (quality gates and the manual test against a real TrueFoundry deployment) and step 12 (PR) run once all four are merged. One person owns them. They are not a fifth delivery.
- **Critical path.** Delivery 1 is the most security-sensitive part (locking, refresh-token rotation). Assign it accordingly.

## 11. Documentation (public website)

The site is built from hand-written pages in `site/src/pages/docs/`. The sidebar comes from `site/src/lib/nav.ts`. The Configuration page is **generated**: prose from `configuration.template.md`, option tables from the pydantic fields. The CLI reference is generated too. A standalone page, `/docs/authentication/`, covers this feature.

| Section | Content |
|---|---|
| 1. Overview | API key vs OAuth, and when to use each |
| 2. Quick start | API key (unchanged); OAuth with TrueFoundry: config block, then `chunkhound auth login` |
| 3. How it works | Login, token storage, silent refresh, behaviour on expiry |
| 4. CLI | `auth login`, `status`, `logout` |
| 5. Reference | Links to the generated option tables |
| **6. Writing your own provider** | One complete worked example, below |
| 7. Troubleshooting | Login-expired error, certificate errors, login timeout, refresh rejected after a two-process race, and "conflicting api_key and OAuth settings" (including a stray `CHUNKHOUND_LLM_API_KEY`) |
| 8. Security notes | Token file, allow-listed hosts, no token logging |

### Worked example: injecting a provider

Section 6 walks through one fictional provider, `AcmeSSO`, from start to finish:

1. The full module with `request_device_code`, `poll_token` and `refresh`, explained line by line.
2. **Route A, in code:** `register_auth_provider("acme", AcmeSSO)`, for providers kept inside your own project.
3. **Route B, separate package:** the entry-point snippet in the plugin's own `pyproject.toml`, `pip install`, and how ChunkHound discovers it.
4. The config block that selects it (`oauth_provider: "acme"`).
5. `chunkhound auth login`, then `auth status` to confirm.
6. How to test it with a fake server, using the pattern from our own tests.
7. A checklist: https only, allow-list the verification host, never log tokens, rotate refresh tokens correctly.

### Documentation steps

| # | Step | Done when |
|---|---|---|
| 10a | Add `description` text to the new config fields; regenerate the Configuration page | `generate_config_docs.py` passes; new tables render |
| 10b | Write `authentication.md`, add it to `nav.ts`, add a short pointer in `configuration.template.md` | Page builds and appears in the sidebar |
| 10c | Add the example as a real file (for example `examples/auth/acme_provider.py`) plus a test that runs it against the fake server | Test passes; the docs include the file's code, so the example cannot go stale |
| 10d | Check the CLI reference includes `auth`; update `CHANGELOG.md` and the site provider catalog | Generators pass with `--check`; drift tests pass |
| 10e | Build the site locally (confirm the command in `site/package.json`, probably `npm run build`) and read the page in a browser | No broken links; the example is copy-paste runnable |

> **Public site.** Use placeholders (`https://sso.example.com`, `<tenant>`), with no internal URLs, tenant names or company details. State that OAuth covers the LLM role only for now.

## 12. Open items

- **Embedding and rerank (deferred):** the TrueFoundry gateway in use has no embedding or rerank endpoints, so they stay on `api_key` for now. When a service for them adopts OAuth, we need its URL, which identity provider it trusts, and whether it accepts the TrueFoundry token or needs its own auth provider plugin.
- **Production URLs:** the gateway and control-plane URLs seen so far are dev values.
- **CI / service accounts:** non-interactive OAuth is out of scope; API-key mode covers CI.
