

> **Status:** Design proposal, not yet implemented. Feedback and adoption changes welcome — see [Alternatives considered](#alternatives-considered) for the trade-offs already weighed, and open an issue/discussion if your org needs something different.

## What this is

Some teams running ChunkHound want visibility into **who's using it, how much, and what it costs** — per-user counts of MCP tool / CLI usage, plus the LLM, embedding, and reranker requests made underneath. This design adds an **opt-in** client-side analytics collector that answers that question without requiring anyone to stand up and operate a central ingestion server: ChunkHound buffers usage events locally and uploads them directly to an object store your org already controls.

This page focuses on the client-side collection design — what data is captured, how it moves off the machine, and (most importantly for adopters) the privacy controls available. It intentionally does not cover the reporting/dashboarding side, which is a separate, swappable concern (any tool that can query JSONL-in-object-storage works).

## What data is collected

Every MCP tool call and every bounded CLI command (`search`, `research`, `websearch`, `fetchurl`, `code_mapper`, `autodoc`, `calibrate`, `index`) emits **exactly one** `command_summary` event when it finishes — not a stream of low-level events per sub-step.

| Field | Meaning |
|---|---|
| `user` | Identity, shape depends on `privacy_mode` (see [Privacy](#privacy)) |
| `ts` | ISO-8601 timestamp |
| `repository` | Resolved from `git remote get-url origin`, falls back to directory name |
| `os` | `Linux` / `Darwin` / `Windows` — always present, not identifying |
| `chunkhound_version` | Always present, not identifying |
| `command` / `source` | Which command, and whether it came from `mcp` or `cli` |
| `duration_ms`, `success` | Outcome of the command |
| `action` | A small, command-specific set of fields (see table below) — not a raw dump of all arguments |
| `providers` | LLM / embedding / reranker calls made during the command, rolled up by provider + model, with token counts |
| `errors` | `{"count": N, "types": [...]}` — **exception type names and a count only, never message text** |

**Example — a `search` call (default privacy mode):**

```json
{"type": "command_summary", "user": "jsmith", "ts": "<iso8601>", "repository": "chunkhound",
 "os": "Linux", "chunkhound_version": "5.2.2",
 "command": "search", "source": "mcp", "duration_ms": 842, "success": true,
 "action": {"query": "explain indexing"},
 "providers": {
   "llm":       [{"provider": "anthropic", "model": "claude-...", "calls": 1, "input_tokens": 900, "output_tokens": 210}],
   "embedding": [{"provider": "voyageai", "model": "voyage-3", "calls": 1, "input_tokens": 32}],
   "reranker":  [{"provider": "voyageai", "model": "rerank-2", "calls": 1, "request_count": 1}]
 },
 "errors": {"count": 0, "types": []}}
```

**Example — an `index` run:**

```json
{"type": "command_summary", "user": "jsmith", "ts": "<iso8601>", "repository": "chunkhound",
 "os": "Linux", "chunkhound_version": "5.2.2",
 "command": "index", "source": "cli", "duration_ms": 612000, "success": true,
 "action": {"mode": "initial", "file_count": 8500, "total_chunks": 340000},
 "providers": {
   "embedding": [{"provider": "voyageai", "model": "voyage-3", "calls": 1134, "input_tokens": 41200000}]
 },
 "errors": {"count": 0, "types": []}}
```

**Example — a command with provider failures:**

```json
{"type": "command_summary", "user": "jsmith", "ts": "<iso8601>", "repository": "chunkhound",
 "os": "Darwin", "chunkhound_version": "5.2.2",
 "command": "code_research", "source": "mcp", "duration_ms": 15300, "success": false,
 "action": {"question": "how does the compaction protocol work"},
 "providers": {
   "llm": [{"provider": "openai", "model": "gpt-4o", "calls": 4, "input_tokens": 6200, "output_tokens": 1800}]
 },
 "errors": {"count": 2, "types": ["TimeoutError", "ValueError"]}}
```

**Per-command `action` fields:**

| Command | Action fields |
|---|---|
| `search` | `query`, plus one of `commit_range` / `commit_hash` / `last_n_commits` when git-history-scoped |
| `code_research` / `research` | `question` |
| `websearch` | `query` |
| `fetchurl` | `url` |
| `daemon_status` | *(none)* |
| `index` | `mode` (`initial`/`reindex`), `file_count`, `total_chunks` |

## How it works

1. Each ChunkHound process buffers its own usage events locally as JSONL — no network call on the hot path, so analytics never adds latency to a search or index run.
2. On a timer (default every 6 hours), when the buffer exceeds a size cap (default 500 lines), or on clean shutdown, the buffer is flushed: renamed atomically, then uploaded as one uniquely-keyed object directly to a self-hosted S3-compatible object store (e.g. MinIO) that your org runs. **There is no central ingestion server to build or operate** — this is a deliberate simplification (see [Alternatives considered](#alternatives-considered)).
3. The local buffer is deleted only after a successful upload; on failure it's left in place and retried next cycle.
4. Object key: `analytics/<repository>/<user>/<YYYY>/<MM>/<DD>/<iso8601-timestamp>_<uuid4>.jsonl` — one file per flush.

A few engineering details worth knowing as an adopter: each OS process owns its own uniquely-named buffer file (no shared-file locking needed), the rename-before-upload step is atomic so no event is ever lost or double-counted across a flush boundary, and a background "orphan sweep" picks up and uploads buffer files left behind by processes that were killed before they could flush.

## Privacy

This is the section that matters most for deciding whether to adopt this as-is. A new `privacy_mode` config field controls how the `user` field is populated — everything else about the event is unchanged across modes.

| Mode | `user` field behavior |
|---|---|
| `full` (default) | OS username, as-is |
| `hashed` | `sha256(local_salt + os_username)` |
| `anonymous` | `user` is present but `null` — no identity at all; repository/command/provider-level visibility remains |

**Salt design (`hashed` mode):** the salt is generated once per install (`secrets.token_hex(16)`), stored only on that machine, and **never uploaded, logged, or transmitted anywhere**. A single shared org-wide salt was deliberately considered and rejected: distributing one salt to every client means anyone who obtains it can precompute a rainbow table against a list of usernames and reverse every hash in the dataset — defeating the point. A per-install random salt makes the hash irreversible in principle, at the cost that **the same person on two machines gets two unrelated hashed IDs** — there's no way to correlate one individual across machines in `hashed` mode. That's accepted as the price of the hash actually being irreversible rather than merely obfuscated.

**What's never redacted, in every privacy mode:** `action` content (query text, URLs, questions) — the feature's value is understanding usage and cost, which needs to know *what* was searched for, not just *who* searched. Only identity is configurable.

**What's never captured, in any mode:** exception message text — only the exception type name and a count, specifically so a stack trace or error string can't leak query or file content back into the analytics stream.

**Always present regardless of `privacy_mode`:** `os` and `chunkhound_version`. Neither is personally identifying (shared across many installs), but they preserve useful aggregate signal — OS distribution, version-adoption curves — even when `user` is `null`.

## Alternatives considered

The design went through several rounds before landing on the current shape:

- **Event model:** early versions defined several separate event types (one for tool calls, one for LLM requests, one for embedding requests, etc.) posted to a to-be-built ingestion server. This was simplified twice: first by dropping the server entirely in favor of direct client-to-object-storage uploads, then by unifying all the separate event types into the single `command_summary` event described above — one event per invocation, with everything else rolled up inside it.
- **Identity:** four options were on the table — plaintext OS username (simplest, least private), a shared org-wide salted hash (rejected — reversible by anyone with the salt), a per-install salted hash (chosen — irreversible, at the cost of no cross-machine correlation), and fully anonymous (no identity at all, still useful for aggregate/cost visibility).
- **Reporting/viewing the data** is a separate, swappable layer by design — because the data lands as plain JSONL in object storage, any tool that can query object storage directly (or after a light copy step) can serve as the dashboard; this design doesn't lock adopters into a specific viewer.

## Configuration

New config block, off by default:

```python
class AnalyticsConfig(BaseModel):
    enabled: bool = Field(default=False, description="Opt-in: enable usage analytics reporting")
    privacy_mode: Literal["full", "hashed", "anonymous"] = Field(default="full")
    s3_endpoint_url: str | None = Field(default=None, description="S3-compatible endpoint URL to upload usage batches to")
    s3_bucket: str | None = Field(default=None, description="Target bucket name for usage batch objects")
    flush_interval_seconds: int = Field(default=21600, description="Max time between flush attempts (default: 6 hours)")
    flush_batch_size: int = Field(default=500, description="Safety cap: early flush if buffered lines exceed this")
```

To adopt this in your own org: point `s3_endpoint_url` / `s3_bucket` at storage you control, and pick the `privacy_mode` that matches your data-handling policy. The upload credential is read from standard environment variables (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`), never stored in project config files.

## What this deliberately does not do

- No dollar-cost conversion — raw counts/tokens/model/provider only; converting to cost is left to the reporting layer.
- No automatic org-wide rollout — `enabled` must be turned on manually per install/team for now.
- No message text in error reporting — type and count only.
- No redaction of `action` content in any privacy mode — only `user` identity is configurable.
- No per-user or per-repository upload credential scoping — one shared, write-only credential for all clients in this phase.
- No cross-machine correlation in `hashed` mode — a deliberate trade-off, not a gap to be fixed later.

## Authorization & Trust Model

### Current trust boundary (Phase 1)

Write access to the analytics bucket is gated by exactly two things, both already implied by the transport decision in this document, made explicit here per review feedback:

1. **Network-layer trust.** The MinIO endpoint is reachable only from inside the corporate network — either because a client is on VPN/private network, or, where that isn't available, because the client's source IP is on an allowlist enforced in front of MinIO (load balancer / firewall rule). No authorization decision is made by ChunkHound or MinIO based on which developer, machine, or repository is making the request — only whether this network path is allowed to reach the endpoint at all.
2. **A single shared write-only credential.** Every ChunkHound install is configured with the same `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` pair, granted `PutObject` on the `analytics/*` prefix and nothing else — no `GetObject`, `ListBucket`, or `DeleteObject`. Distributed as plaintext environment variables; never persisted in `.chunkhound.json`.

Critically, the `<repository>` and `<user>` segments of the object key (`analytics/<repository>/<user>/<YYYY>/<MM>/<DD>/<iso8601-timestamp>_<uuid4>.jsonl`) are **client-asserted, not authenticated** — nothing in the credential or the bucket policy ties a given caller to a specific `<repository>`/`<user>` value. The key scheme is a convenient partitioning for downstream consumers, not an access-control boundary.

### What this credential can and cannot do

| Capability | Granted? |
|---|---|
| Write a new object under any `analytics/<repository>/<user>/...` prefix | Yes — for every repository and every user, not just the caller's own |
| Overwrite an existing analytics object | No in practice — the `uuid4` suffix makes key collisions effectively impossible |
| Read any analytics object (exfiltrate another user's/repo's usage data) | No — credential is write-only |
| List bucket contents / enumerate other users' uploads | No — no `ListBucket` grant |
| Delete any analytics object | No — no `DeleteObject` grant |

### Blast radius of a single compromised credential

Because the credential is shared across every client and not scoped per repository or per user, **compromise of one copy is equivalent to compromising all of them**. If the credential leaks (a captured env var from a compromised laptop, a misconfigured CI log, a shared build image) or the endpoint is reached from an allowlisted IP without a legitimate developer's machine (a compromised jump host, shared NAT egress, another tenant on the same allowlisted range), an attacker can:

- **Inject fabricated analytics events attributed to any user or repository** — since `<repository>`/`<user>` are self-reported key-path segments, downstream tooling will attribute forged events to whoever the attacker names.
- **Perform volumetric abuse** — flood the bucket with objects under arbitrary prefixes, driving up storage cost and stressing whatever pipeline consumes these objects.

The attacker **cannot** read, enumerate, or delete any analytics data — the write-only grant meaningfully limits the damage to injection and volumetric abuse, not exfiltration or destruction. That said, the blast radius for the write-side risk is the **entire org's analytics bucket across all repositories and all users**, not just the compromised client's own data, because there is no per-caller scoping today.

### Why this is an accepted Phase 1 tradeoff

This matches the design's existing non-goal: *"No per-user or per-repository S3 credential scoping in Phase 1 — one shared write-only credential for all clients."* That decision is reaffirmed here, not revisited — standing up per-user credential issuance is nontrivial net-new infrastructure (see Phase 2 direction below), and Phase 1's threat model accepts network-layer trust plus a write-only, un-scoped credential as sufficient given the write-only limitation and the low sensitivity of analytics data. This section exists to make that assumption explicit and reviewable, not to change the Phase 1 plan.

## Phase 2 direction: per-user scoped credentials

*(Proposal only — not committed work.)*

The reviewer's core point — that today's model reduces to "inside the network perimeter (or on an allowlisted IP) plus the one shared secret grants full write access to everything" — can be made redundant by issuing each client credentials that are both **scoped** to its own `analytics/<repository>/<user>/` prefix and **short-lived**, with issuance traced centrally — analogous to how per-developer provider tokens let an org trace usage back to an individual. Evaluated below against **self-hosted MinIO** specifically, since some AWS-only mechanisms don't apply here.

| Option | Durable secret on client? | New infra required | Blast radius of one leak | Revocation |
|---|---|---|---|---|
| **A — MinIO STS / AssumeRole** | No (short-lived derived creds) | OIDC IdP or LDAP integration + policy templating (heaviest) | Single prefix, TTL-bounded | Automatic on TTL expiry |
| **B — Presigned URL broker** | **No — client never holds any S3 credential** | Small internal issuance service + lightweight per-developer/install auth (moderate) | Single object, minutes-bounded | Automatic on URL expiry; broker can also deny at issuance time |
| **C — Per-developer static IAM users** | Yes, but prefix-scoped | IAM provisioning/rotation automation (moderate) | Single prefix, unbounded until manually rotated | Manual/scripted, no automatic expiry |

**Option A** — MinIO's STS-compatible API (`AssumeRole`, `AssumeRoleWithWebIdentity`, `AssumeRoleWithLDAPIdentity`) returns temporary, policy-scoped credentials, but every flow still requires an existing trusted identity source first — an OIDC provider or LDAP directory MinIO trusts — neither of which exists today. Heaviest prerequisite of the three.

**Option B** — a small internal, stateless issuance endpoint authenticates the calling client (a lightweight per-developer/install token), generates a presigned PUT URL scoped to exactly one object key with a short expiry (minutes — enough for one buffer flush), and returns it over HTTPS. The client performs a single HTTP PUT — no AWS SDK, no S3 credential of any kind on the client. The broker holds the one credential needed to generate presigned URLs, and every issuance is a natural, centralized audit log entry (developer/install identity, repository, generated key, timestamp) — the same traceability pattern the reviewer described, moved to the issuance point rather than relying on S3/MinIO's own request logs (which today can't distinguish callers at all).

**Option C** — provision one MinIO user per developer with a prefix-scoped policy (`mc admin user`/`mc admin policy`). Simplest conceptually, no new service required — but reintroduces a durable secret per developer with the same leak surface as today (just narrower blast radius), doesn't reduce reliance on network-layer trust for the upload itself, and needs new IAM rotation/revocation automation wired into onboarding/offboarding that doesn't exist today.

**Recommendation:** Option B (presigned URL issuance broker) as the Phase 2 candidate. It's the only option where the client never holds any durable or short-lived S3/MinIO credential at all, most directly eliminating the reviewer's concern — write authorization no longer depends on network location or possession of a long-lived secret, but on a per-request issuance decision a ChunkHound-controlled service makes and can trivially audit. It avoids standing up an OIDC/LDAP identity provider (Option A's prerequisite — a significant, separately-scoped project) and avoids reintroducing durable per-developer secrets (Option C). Its cost is building one small internal service that does not exist in ChunkHound today. **This is explicitly out of scope for this revision** — this section documents the direction and rationale, not an implementation commitment.


## Feedback

If your org wants a different privacy default, a different identity scheme, or a different transport than direct-to-object-storage, that's exactly the kind of adoption change this page is meant to surface — please open a discussion/issue so it can be considered before implementation is finalized.