<html>
<body>
<!--StartFragment--><h1>MCP HTTP Transport — Design Document</h1>
<p><strong>Tracking issue:</strong> <a href="https://github.com/chunkhound/chunkhound/issues/363">chunkhound/chunkhound#363</a>
<strong>Reference (unmerged) implementation:</strong> <a href="https://github.com/chunkhound/chunkhound/pull/341">chunkhound/chunkhound#341</a>, commit <code>b10df672</code>
<strong>Status:</strong> Design finalized, pending implementation
<strong>Author:</strong> Hanan Kavitz</p>
<hr>
<h2>1. Context</h2>
<p>ChunkHound's MCP server currently only speaks <strong>stdio</strong>. Issue #363 asks for an HTTP transport
so remote and browser-based MCP clients — including Claude Code's <code>"type": "http"</code> <code>.mcp.json</code>
configuration — can connect without spawning a local subprocess.</p>
<p>HTTP transport has been implemented and removed from this codebase <strong>twice</strong> before:</p>
<ol>
<li><strong>PR #117</strong> — a FastMCP-based implementation, removed to simplify the codebase down to
stdio-only (see <code>CHANGELOG.md</code>, <code>[5.0.0] - 2026-05-05</code>).</li>
<li><strong>PR #341</strong> (unmerged, fork branch <code>hanan/docker-mcp-http</code>, commit <code>b10df672</code>) — a hand-rolled
<code>aiohttp.web</code> implementation with a custom SSE-keepalive mechanism (writes <code>": ping\n\n"</code>
every 15 seconds into the POST response body while a tool call runs, to survive HTTP client
idle-timeouts during long tool calls such as <code>code_research</code>/<code>websearch</code>, which can run 5+
minutes). Used from Docker to replace <code>mcp-proxy</code>.</li>
</ol>
<h3>Key finding that shapes this design</h3>
<p>The <code>aiohttp</code> reference implementation (#2 above) is useful context but <strong>should not be reused
as-is</strong>. The official <code>mcp</code> Python SDK (already installed at v1.16.0) already solves the exact
problem that implementation hand-rolled:</p>
<ul>
<li><code>mcp.server.streamable_http.StreamableHTTPServerTransport</code> uses <code>sse_starlette.EventSourceResponse</code>
internally, which has a <strong>built-in 15-second ping/keepalive by default</strong>
(<code>sse_starlette.sse.EventSourceResponse.DEFAULT_PING_INTERVAL == 15</code>) — confirmed by reading
the installed package source directly.</li>
<li><code>starlette</code> (0.48.0) and <code>uvicorn</code> (0.37.0) are already installed in the environment as
<strong>transitive dependencies of <code>mcp</code></strong> (its own package metadata lists <code>sse-starlette</code>,
<code>starlette</code>, and <code>uvicorn</code> as base <code>Requires-Dist</code>, not optional extras).</li>
</ul>
<p>So building on the SDK's own <code>mcp.server.streamable_http_manager.StreamableHTTPSessionManager</code> —
which wraps the exact same <code>mcp.server.Server</code> object <code>stdio.py</code> already uses — requires <strong>no new
heavyweight dependencies</strong> and avoids reinventing protocol-level plumbing (session IDs, SSE
framing, JSON-RPC dispatch) that the reference implementation built by hand.</p>
<h3>Decisions confirmed during design</h3>

Decision | Outcome | Rationale
-- | -- | --
CLI shape | Flat --transport http --port --host --auth-token flags on the existing mcp subparser | Matches the only precedent in this codebase; no nested-subparser pattern exists anywhere in ChunkHound's CLI. Both prior (removed) implementations also used a flat flag.
Non-loopback host + no token | Hard error — refuse to start | Binding to a non-loopback address (e.g. 0.0.0.0) with no authentication is a real security foot-gun; the issue's own "localhost-only, no auth (safe default)" framing implies the unsafe case (non-local + no auth) should be blocked, not silently allowed.
Auth token generation | Purely user-supplied — chunkhound never generates, validates, or persists a token | Simplest mental model: the user picks any secret string (e.g. via python -c "import secrets; print(secrets.token_urlsafe(32))") and sets the identical value in --auth-token on the server and the Authorization: Bearer <token> header in their MCP client config.
Session mode | Stateful (StreamableHTTPSessionManager(..., stateless=False)) | Traced _handle_stateless_request vs _handle_stateful_request in the installed SDK: stateless mode creates a brand-new session per individual HTTP request with no Mcp-Session-Id tracking, which doesn't match how a persistent client (Claude Code) actually behaves — initialize once, reuse the returned session ID for tools/list/tools/call.
Daemon coordination | HTTP transport bypasses the daemon/ClientProxy IPC bridge entirely | ClientProxy + IPC exist specifically to multiplex multiple stdio clients (each with one exclusive stdin/stdout pipe) onto one shared daemon process. HTTP already natively multiplexes many concurrent client connections over one port, so the HTTP server itself plays the role the daemon plays for stdio. Matches how the PR #341 reference did it.


<hr>
<h2>4. Testing plan</h2>
<p>Extend <code>tests/test_smoke.py</code> following the existing <code>test_mcp_stdio_protocol_handshake</code> pattern
(subprocess-spawn the server, drain stderr in the background, tear down cleanly):</p>
<ul>
<li>New helper <code>tests/utils/http_mcp_client.py</code> (analogous to <code>tests/utils/subprocess_jsonrpc.py</code>'s
<code>SubprocessJsonRpcClient</code>), wrapping <code>httpx.AsyncClient</code> (already a base dependency):
<code>initialize()</code> (POST <code>/mcp</code> with <code>Accept: application/json, text/event-stream</code>, capture the
<code>Mcp-Session-Id</code> response header), <code>send_request()</code>/<code>send_notification()</code> (forwarding the
captured session ID on subsequent calls), parsing SSE-framed <code>data: ...</code> response lines.</li>
<li><strong><code>test_mcp_http_protocol_handshake</code></strong> — same <code>initialize</code> → <code>notifications/initialized</code> →
<code>tools/list</code> → <code>tools/call daemon_status</code> sequence as the stdio test, asserting identical
response shapes (both transports share <code>handle_tool_call</code>/<code>TOOL_REGISTRY</code>).</li>
<li><strong><code>test_mcp_http_health_endpoint</code></strong> — <code>GET /health</code> with no prior handshake, asserting
<code>status</code>/<code>server_version</code>/<code>query_ready</code>/<code>scan_progress</code> keys.</li>
<li><strong><code>test_mcp_http_bearer_auth</code></strong> — server started with <code>--auth-token secret123</code>: no header →
401, wrong token → 401, correct token → success; <code>/health</code> stays reachable with no auth header
even when a token is configured.</li>
<li><strong><code>test_mcp_http_no_token_nonlocal_host_rejected</code></strong> — start with <code>--transport http --host 0.0.0.0</code> and no <code>--auth-token</code>: assert the process exits non-zero with the validation error
message.</li>
<li><strong>Free-port allocation</strong>: bind a throwaway socket to <code>("127.0.0.1", 0)</code>, read back the assigned
port, close, then pass it to the subprocess — simpler than the daemon's stable/rediscoverable
port scheme, which tests don't need.</li>
<li><strong>Windows graceful-shutdown caveat</strong>: a <code>proc.terminate()</code>-based shutdown test should either
skip the "was it graceful" assertion on <code>sys.platform == "win32"</code>, or explicitly send
<code>CTRL_BREAK_EVENT</code> there instead of relying on "SIGTERM".</li>
</ul>
<hr>
<h2>5. Verification steps</h2>
<ol>
<li><code>uv run mypy chunkhound</code> — catch Optional/type issues from the <code>base.py</code> refactor and new
<code>http_server.py</code>.</li>
<li><code>uv run pytest tests/test_smoke.py -v -n auto</code> (mandatory per <code>AGENTS.md</code>) — existing stdio
tests must remain green (unaffected by the refactor) alongside the new HTTP tests.</li>
<li>Manual end-to-end check:<pre><code>uv run chunkhound mcp . --transport http --port 5173
curl http://127.0.0.1:5173/health
curl -X POST http://127.0.0.1:5173/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize", ...}'
</code></pre>
</li>
<li>Point a live Claude Code <code>.mcp.json</code> at <code>"type": "http", "url": "http://localhost:5173/mcp"</code>
against a running server and confirm <code>search</code>/<code>daemon_status</code> tools are callable from within a
real session — the acceptance criterion that matters most and is hardest to fully cover with
subprocess-level smoke tests alone.</li>
<li><code>uv run pytest tests/ -v</code> (full suite, mandatory before pushing to a PR).</li>
</ol>
<hr>
<h2>6. Risks / open items carried into implementation</h2>
<ul>
<li><strong>Mid-tool-call shutdown race</strong>: a SIGTERM arriving during a 5-minute <code>websearch</code>/
<code>code_research</code> call races uvicorn's graceful-drain window against
<code>StreamableHTTPSessionManager.run()</code>'s task-group cancellation. Recommend setting an explicit
<code>timeout_graceful_shutdown</code> in <code>uvicorn.Config</code> sized for realistic tool durations, and
documenting whichever behavior is chosen (wait vs. hard-cancel).</li>
<li><strong>CORS scope</strong>: included per the issue's own proposed <code>--cors</code> flag, but the exact
header/preflight behavior needs to be verified against a real browser-based client during
implementation.</li>
<li><strong>Default port <code>5173</code></strong>: matches the issue's explicit proposal, despite being Vite's well-known
dev-server default — flagged as a possible collision for projects that also run a frontend dev
server, but kept as specified since the issue calls it out explicitly.</li></ul><!--EndFragment-->
</body>
</html>MCP HTTP Transport — Design Document

Tracking issue: [chunkhound/chunkhound#363](https://github.com/chunkhound/chunkhound/issues/363)
Reference (unmerged) implementation: [chunkhound/chunkhound#341](https://github.com/chunkhound/chunkhound/pull/341), commit b10df672
Status: Design finalized, pending implementation
Author: Hanan Kavitz


1. Context

ChunkHound's MCP server currently only speaks stdio. Issue #363 asks for an HTTP transport
so remote and browser-based MCP clients — including Claude Code's "type": "http" .mcp.json
configuration — can connect without spawning a local subprocess.

HTTP transport has been implemented and removed from this codebase twice before:


PR #117 — a FastMCP-based implementation, removed to simplify the codebase down to
stdio-only (see CHANGELOG.md, [5.0.0] - 2026-05-05).

PR #341 (unmerged, fork branch hanan/docker-mcp-http, commit b10df672) — a hand-rolled
aiohttp.web implementation with a custom SSE-keepalive mechanism (writes ": ping\n\n"
every 15 seconds into the POST response body while a tool call runs, to survive HTTP client
idle-timeouts during long tool calls such as code_research/websearch, which can run 5+
minutes). Used from Docker to replace mcp-proxy.


Key finding that shapes this design

The aiohttp reference implementation (#2 above) is useful context but should not be reused
as-is. The official mcp Python SDK (already installed at v1.16.0) already solves the exact
problem that implementation hand-rolled:


mcp.server.streamable_http.StreamableHTTPServerTransport uses sse_starlette.EventSourceResponse
internally, which has a built-in 15-second ping/keepalive by default
(sse_starlette.sse.EventSourceResponse.DEFAULT_PING_INTERVAL == 15) — confirmed by reading
the installed package source directly.

starlette (0.48.0) and uvicorn (0.37.0) are already installed in the environment as
transitive dependencies of mcp (its own package metadata lists sse-starlette,
starlette, and uvicorn as base Requires-Dist, not optional extras).


So building on the SDK's own mcp.server.streamable_http_manager.StreamableHTTPSessionManager —
which wraps the exact same mcp.server.Server object stdio.py already uses — requires no new
heavyweight dependencies and avoids reinventing protocol-level plumbing (session IDs, SSE
framing, JSON-RPC dispatch) that the reference implementation built by hand.

Decisions confirmed during design

Decision	Outcome	Rationale	
CLI shape	Flat --transport http --port --host --auth-token flags on the existing mcp subparser	Matches the only precedent in this codebase; no nested-subparser pattern exists anywhere in ChunkHound's CLI. Both prior (removed) implementations also used a flat flag.	
Non-loopback host + no token	Hard error — refuse to start	Binding to a non-loopback address (e.g. 0.0.0.0) with no authentication is a real security foot-gun; the issue's own "localhost-only, no auth (safe default)" framing implies the unsafe case (non-local + no auth) should be blocked, not silently allowed.	
Auth token generation	Purely user-supplied — chunkhound never generates, validates, or persists a token	Simplest mental model: the user picks any secret string (e.g. via python -c "import secrets; print(secrets.token_urlsafe(32))") and sets the identical value in --auth-token on the server and the Authorization: Bearer <token> header in their MCP client config.	
Session mode	Stateful (StreamableHTTPSessionManager(..., stateless=False))	Traced _handle_stateless_request vs _handle_stateful_request in the installed SDK: stateless mode creates a brand-new session per individual HTTP request with no Mcp-Session-Id tracking, which doesn't match how a persistent client (Claude Code) actually behaves — initialize once, reuse the returned session ID for tools/list/tools/call.	
Daemon coordination	HTTP transport bypasses the daemon/ClientProxy IPC bridge entirely	ClientProxy + IPC exist specifically to multiplex multiple stdio clients (each with one exclusive stdin/stdout pipe) onto one shared daemon process. HTTP already natively multiplexes many concurrent client connections over one port, so the HTTP server itself plays the role the daemon plays for stdio. Matches how the PR #341 reference did it.	



2. Current architecture (ground truth)


chunkhound/mcp_server/base.py — MCPServerBase(ABC). Owns the DB/embedding/LLM/realtime-indexing
lifecycle (initialize(), cleanup(), ensure_tool_services()), the shared _scan_progress
dict (read by the daemon_status tool and derive_daemon_status()), and
_build_filtered_tool_dicts() (capability-filtered tool schemas). Two abstract methods:
_register_tools() and async def run().

chunkhound/mcp_server/stdio.py — StdioMCPServer(MCPServerBase). Uses the official
mcp.server.Server object, mcp.server.stdio.stdio_server(), and
mcp.server.models.InitializationOptions. Registers a single universal call_tool handler
(handle_all_tools) that delegates to common.handle_tool_call(), and a list_tools handler
that returns build_available_tools(). Suppresses all logging at import time
(logging.disable(logging.CRITICAL)) because stdout must carry pure JSON-RPC.

chunkhound/mcp_server/common.py — handle_tool_call(): the single, fully
transport-agnostic entry point for executing any of the four tools, taking plain primitives and
callables and returning list[mcp.types.TextContent].

chunkhound/mcp_server/tools.py — TOOL_REGISTRY and the four tool implementations:
search (no embeddings required), code_research (requires embeddings + LLM + reranker, can
run long), websearch (requires embeddings + LLM + reranker, spawns a subprocess, can run 5+
minutes), daemon_status (no dependencies).

chunkhound/mcp_server/status.py — derive_daemon_status(scan_progress) -&gt; dict, already
reusable directly for a /health endpoint.

chunkhound/core/config/mcp_config.py — currently a stdio-only stub:
transport: Literal["stdio"], and no-op load_from_env()/extract_cli_overrides().

chunkhound/api/cli/commands/mcp.py — mcp_command() decides daemon vs. no-daemon vs.
read-only mode, then dispatches to either stdio.main() directly or ClientProxy(...).run()
(bridges stdio ↔ a shared daemon process over IPC).


Installed SDK surface (confirmed directly against the venv): mcp==1.16.0,
starlette==0.48.0, uvicorn==0.37.0, sse_starlette==3.0.2. The SDK exposes
mcp.server.streamable_http_manager.StreamableHTTPSessionManager(app, event_store=None, json_response=False, stateless=False, security_settings=None), used as
async with manager.run(): ... + await manager.handle_request(scope, receive, send) — a valid
raw ASGI callable that mounts directly into a Starlette app.


3. Design

3.1 Hoist transport-agnostic Server wiring into MCPServerBase

stdio.py's _register_tools(), _register_list_tools(), and build_available_tools() only
touch self.server, self.ensure_tool_services, common.handle_tool_call,
self._build_filtered_tool_dicts(), and self._initialization_complete — nothing stdio-specific.
Move this into MCPServerBase as concrete methods, so both StdioMCPServer and the new
HttpMCPServer inherit identical tool-dispatch logic instead of duplicating ~40 lines:


Move the _MCP_AVAILABLE import-guard block into base.py.

In MCPServerBase.__init__: construct self._initialization_complete = asyncio.Event() and
self.server = Server("ChunkHound Code Search") if _MCP_AVAILABLE else None, then call
self._register_tools().

Add concrete _register_common_tool_handlers() (today's stdio.py::_register_tools body) and
_register_list_tools() to base.py. Move build_available_tools() to base.py too.

Keep _register_tools() abstract (existing class contract); both subclasses implement it as a
one-liner: self._register_common_tool_handlers().

StdioMCPServer keeps its __init__ override (test-hook block), server_lifespan(), run(),
and _respond_with_startup_error() unchanged.


3.2 New module: chunkhound/mcp_server/http_server.py

HttpMCPServer(MCPServerBase):


__init__(self, config, args=None): super().__init__(...); reads self.host,
self.port, self.auth_token from config.mcp.* (not from args directly, so config-file
and env-var sources work too, not just CLI flags); builds
self._session_manager = StreamableHTTPSessionManager(app=self.server, stateless=False).

_register_tools(): self._register_common_tool_handlers() — inherited, no override
needed.

Hard-requires the SDK: if _MCP_AVAILABLE is False, run() raises
RuntimeError("HTTP MCP transport requires the 'mcp' package"). Unlike stdio, there is no
reasonable hand-rolled fallback worth building here.

Does not call logging.disable(...) / _silence_loguru() — HTTP responses are framed by
the transport, so normal logging to stdout/stderr is safe (an explicit, intentional divergence
from stdio).


Starlette app (_build_app):


Route("/health", methods=["GET"]) → JSONResponse(derive_daemon_status(self._scan_progress))
— unauthenticated, no MCP handshake required, satisfying the acceptance criterion directly.

Mount("/mcp", app=self._session_manager.handle_request) — the Streamable HTTP endpoint.

Optional CORSMiddleware when --cors is passed (matches the issue's own proposed --cors
CLI option, for browser-based clients).

Bearer-auth middleware — implemented as a raw ASGI middleware (not Starlette's
BaseHTTPMiddleware, which buffers the entire response and would break SSE streaming):
Skips /health unconditionally (stays reachable with no auth even when a token is
configured).

Passes through unconditionally when self.auth_token is None.

Otherwise checks Authorization: Bearer <token> via secrets.compare_digest (constant-time
comparison), returning a bare 401 JSON body on mismatch or missing header.





Lifespan: await self.initialize() → self._initialization_complete.set() →
async with self._session_manager.run(): yield → await self.cleanup() on exit. Note
StreamableHTTPSessionManager.run() can only be entered once per instance per its own docstring
— this fits a single long-lived server process.

run(): build the Starlette app, uvicorn.Config(app, host=self.host, port=self.port, log_level=...), server = uvicorn.Server(config), then await server.serve() — not
server.run(), which would internally call asyncio.run() again and nest event loops, since
we're already inside an asyncio.run() call from main_sync(). Uvicorn installs
SIGINT/SIGTERM/SIGBREAK handlers itself when run on the main thread, so no extra signal wiring is
needed for the graceful-shutdown acceptance criterion.


Windows caveat: external TerminateProcess (what Process.terminate() or an externally
sent "SIGTERM" map to on Windows) never invokes a registered Python signal handler — it just
kills the process. So graceful shutdown on Windows only actually triggers via Ctrl+C (SIGINT)
or Ctrl+Break (SIGBREAK), not an external "SIGTERM". This mirrors a caveat already documented
in chunkhound/daemon/process.py.



main(args=None) / main_sync(): mirror stdio.py's structure (parse args via
add_common_mcp_arguments if needed, set CHUNKHOUND_MCP_MODE=1, call
create_validated_config(args, "mcp"), construct HttpMCPServer, await server.run()). On
startup failure, log to stderr and sys.exit(1) — no stdio-style
_respond_with_startup_error(), since there's no pending JSON-RPC request to answer at
process-startup time over HTTP.

Package wiring: chunkhound/mcp_server/__init__.py adds get_http_server_class() mirroring
get_stdio_server_class(), following the same lazy-__getattr__ pattern used to avoid importing
the heavy mcp SDK at package-import time.

3.3 CLI dispatch bypasses the daemon for HTTP

chunkhound/api/cli/commands/mcp.py::mcp_command() — insert, before the existing
no_daemon/ClientProxy branching:

if config.mcp.transport == "http":
    from chunkhound.mcp_server.http_server import main as http_main
    await http_main(args=args)
    return


3.4 MCPConfig (chunkhound/core/config/mcp_config.py)

Widen the transport literal and implement the currently-stubbed classmethods for real:

transport: Literal["stdio", "http"] = Field(default="stdio", ...)
host: str = Field(default="127.0.0.1", ...)
port: int = Field(default=5173, ...)
auth_token: str | None = Field(default=None, ...)
cors: bool = Field(default=False, ...)



add_cli_arguments: add --transport {stdio,http}, --host, --port (int),
--auth-token, --cors; keep existing --stdio/--show-setup (orthogonal — --stdio
already means "no-daemon direct stdio" via mcp.py's no_daemon logic).

load_from_env: CHUNKHOUND_MCP__TRANSPORT, CHUNKHOUND_MCP__HOST,
CHUNKHOUND_MCP__PORT (int; raise ValueError with a clear message on bad input),
CHUNKHOUND_MCP__AUTH_TOKEN, CHUNKHOUND_MCP__CORS — matching the
CHUNKHOUND_<section>__<field> convention already used in
EmbeddingConfig.load_from_env() (chunkhound/core/config/embedding_config.py).

extract_cli_overrides: same hasattr(args, ...) and args.x is not None pattern used by
sibling config classes.

Auth token generation: purely user-supplied (see decision table above). Document the
suggested generation one-liner (python -c "import secrets; print(secrets.token_urlsafe(32))")
in the --auth-token CLI help text, and extend _show_mcp_setup_instructions()
(chunkhound/api/cli/commands/mcp.py) to print an HTTP-transport example
("type": "http", "url": "http://host:port/mcp", "headers": {"Authorization": "Bearer <token>"})
alongside the existing stdio client snippets when config.mcp.transport == "http".


3.5 Hard-block non-loopback + no-token

In chunkhound/core/config/config.py::validate_for_command, alongside the existing
database.read_only validation block:

if command == "mcp" and self.mcp.transport == "http":
    loopback = {"127.0.0.1", "localhost", "::1"}
    if self.mcp.host not in loopback and not self.mcp.auth_token:
        errors.append(
            "mcp.host is non-loopback but no auth_token is set. Binding the HTTP "
            "transport to a non-localhost address without --auth-token is refused. "
            "Set --auth-token, or omit --host to bind to 127.0.0.1 (default)."
        )


This surfaces as a normal validation error; create_validated_config() already handles a
non-empty error list by exiting before the server starts.

3.6 Dependency changes (pyproject.toml)

Change	Detail	
Bump floor	mcp&gt;=1.0.0 → mcp&gt;=1.16.0 (verified floor with streamable_http_manager + sse_starlette-based ping keepalive)	
Add direct dependency	starlette&gt;=0.48.0	
Add direct dependency	uvicorn&gt;=0.37.0 — plain, not uvicorn[standard] (that extra pulls in uvloop, which doesn't support Windows, and ChunkHound explicitly supports Windows)	
No change	aiohttp stays — used elsewhere for embeddings/rerank HTTP calls, unrelated to this feature	



4. Testing plan

Extend tests/test_smoke.py following the existing test_mcp_stdio_protocol_handshake pattern
(subprocess-spawn the server, drain stderr in the background, tear down cleanly):


New helper tests/utils/http_mcp_client.py (analogous to tests/utils/subprocess_jsonrpc.py's
SubprocessJsonRpcClient), wrapping httpx.AsyncClient (already a base dependency):
initialize() (POST /mcp with Accept: application/json, text/event-stream, capture the
Mcp-Session-Id response header), send_request()/send_notification() (forwarding the
captured session ID on subsequent calls), parsing SSE-framed data: ... response lines.

test_mcp_http_protocol_handshake — same initialize → notifications/initialized →
tools/list → tools/call daemon_status sequence as the stdio test, asserting identical
response shapes (both transports share handle_tool_call/TOOL_REGISTRY).

test_mcp_http_health_endpoint — GET /health with no prior handshake, asserting
status/server_version/query_ready/scan_progress keys.

test_mcp_http_bearer_auth — server started with --auth-token secret123: no header →
401, wrong token → 401, correct token → success; /health stays reachable with no auth header
even when a token is configured.

test_mcp_http_no_token_nonlocal_host_rejected — start with --transport http --host 0.0.0.0 and no --auth-token: assert the process exits non-zero with the validation error
message.

Free-port allocation: bind a throwaway socket to ("127.0.0.1", 0), read back the assigned
port, close, then pass it to the subprocess — simpler than the daemon's stable/rediscoverable
port scheme, which tests don't need.

Windows graceful-shutdown caveat: a proc.terminate()-based shutdown test should either
skip the "was it graceful" assertion on sys.platform == "win32", or explicitly send
CTRL_BREAK_EVENT there instead of relying on "SIGTERM".



5. Verification steps


uv run mypy chunkhound — catch Optional/type issues from the base.py refactor and new
http_server.py.

uv run pytest tests/test_smoke.py -v -n auto (mandatory per AGENTS.md) — existing stdio
tests must remain green (unaffected by the refactor) alongside the new HTTP tests.

Manual end-to-end check:uv run chunkhound mcp . --transport http --port 5173
curl http://127.0.0.1:5173/health
curl -X POST http://127.0.0.1:5173/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize", ...}'




Point a live Claude Code .mcp.json at "type": "http", "url": "http://localhost:5173/mcp"
against a running server and confirm search/daemon_status tools are callable from within a
real session — the acceptance criterion that matters most and is hardest to fully cover with
subprocess-level smoke tests alone.

uv run pytest tests/ -v (full suite, mandatory before pushing to a PR).



6. Risks / open items carried into implementation


Mid-tool-call shutdown race: a SIGTERM arriving during a 5-minute websearch/
code_research call races uvicorn's graceful-drain window against
StreamableHTTPSessionManager.run()'s task-group cancellation. Recommend setting an explicit
timeout_graceful_shutdown in uvicorn.Config sized for realistic tool durations, and
documenting whichever behavior is chosen (wait vs. hard-cancel).

CORS scope: included per the issue's own proposed --cors flag, but the exact
header/preflight behavior needs to be verified against a real browser-based client during
implementation.

Default port 5173: matches the issue's explicit proposal, despite being Vite's well-known
dev-server default — flagged as a possible collision for projects that also run a frontend dev
server, but kept as specified since the issue calls it out explicitly.
</token></field></section></token></token>