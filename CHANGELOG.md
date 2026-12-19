# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Add entries under `## [Unreleased]` as PRs merge. At release time the
`[Unreleased]` heading is promoted to the new version number (see
[RELEASING.md](https://github.com/brooksmcmillin/mcp-authflow-resource/blob/main/RELEASING.md)).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## 0.7.1

### Added

- `IntrospectionTokenVerifier(raise_on_unavailable=True)` raises
  `IntrospectionUnavailable` when the endpoint is rejected, a request fails, or
  the response is unusable. Callers can distinguish outages from inactive tokens
  and audience mismatches. The default behavior is unchanged. (#110)

### Fixed

- Client eviction no longer scans the entire retained friction penalty store
  for expired entries. Penalty lifetimes and restored friction floors are
  unchanged. (#107)

## 0.7.0

### Added

- **`IntrospectionTokenVerifier.close()` releases pooled HTTP connections.**
  Call `await verifier.close()` when the owning application shuts down. (#92)

### Changed

- **Token introspection reuses a verifier-owned HTTP client.** Connections are
  pooled instead of creating a client for each request. The introspection URL
  safety check now runs once at construction, and `introspection_endpoint` is
  read-only; create a new verifier to change endpoints. (#92)

- **Friction log records are now serialized by a single private helper.** The
  `json.dumps(..., separators=(",", ":"))` call and the `"event_type"` key
  convention were repeated at all eight `log_*` call sites in
  `friction/logging.py`; each now builds only its field dict and delegates to
  `_emit()`. Public function signatures, logger names, levels, and the emitted
  record text are unchanged, so existing LogQL queries keep working. (#73)

### Fixed

- **Valid multi-audience introspection tokens authenticate correctly.** After
  validating an audience list, the verifier passes the matching resource URL to
  the MCP SDK rather than the list. With resource validation disabled, list
  audiences are represented as an unset resource. (#106)
- **Configuration and logging examples match the supported API.** Documented
  the discovery `cors_header_builder`, corrected the `client_auth_method`
  default, removed unsupported timeout/retry parameters, clarified friction
  budget and saturation defaults, and documented that logging middleware needs
  `MCP_ENABLE_VERBOSE_LOGGING=1`. (#60, #62, #63, #64, #77)

- **The documented friction log levels now match the levels the code emits.**
  The README, the configuration guide and the friction guide labelled
  `mcp_authflow_resource.friction.registry` as DEBUG, but client eviction and
  penalty capture/restore log at INFO (only client-created is DEBUG); the
  `mcp_authflow_resource.friction` logger was likewise labelled INFO while
  `friction_saturation` logs at WARNING. Operators filtering on the documented
  level missed those events. Every mention now lists the full level set, and a
  test compares the documented levels against the `_emit()` call sites. (#89)

- **The friction decorator API reference no longer shows a `@guard_tool`
  decorator.** The `friction/decorator.py` module docstring — rendered in the
  API reference via mkdocstrings — decorated its two examples with
  `@guard_tool(input_params=[...])`, a decorator this package does not ship, so
  copying either example raised `NameError`. The lines are removed, and a test
  now asserts every bare decorator named in a package docstring resolves to a
  real object. (#71)
- **The bandit version is now reproducible in both pre-commit and CI.** The
  pre-commit hook declared `additional_dependencies: ['bandit[toml]']`, an
  unpinned spec that could install a bandit unrelated to the hook's
  `rev: 1.9.2`; the `Security | Bandit` CI job likewise ran an unpinned
  `uvx 'bandit[toml]'`. The hook now relies on the version pre-commit already
  installs from `rev` (the `toml` extra only adds `tomli` on Python < 3.11, and
  this project requires >= 3.11), CI pins `bandit[toml]==1.9.2`, and tests assert
  the two stay in sync. (#74)
- **README "Full Example" now issues resource-bound tokens.** The example auth
  server omitted the `aud` claim, so every token was rejected by the resource
  server's default `validate_resource=True` and no tool call could authenticate.
  The example now binds tokens to the resource server (RFC 8707) and returns a
  matching `aud` on introspection, and the "Test the flow" snippet shows it. (#68)

### Security

- **Documentation deployment permissions are scoped to the deployment job.**
  Other documentation workflow jobs no longer receive `pages: write` or
  `id-token: write`. (#84)
- **`ci.yml` now declares `permissions: contents: read` at the top level.** Only
  the `gitleaks` job scoped its own permissions, so the other six jobs ran with
  the repository's default `GITHUB_TOKEN` scopes. A test now asserts every
  workflow declares a non-empty top-level `permissions:` block. (#66)
- **Every GitHub Actions step is pinned to a commit SHA.** The remaining
  workflow steps still used movable version tags (`actions/checkout@v7`,
  `astral-sh/setup-uv@v7`, `actions/upload-pages-artifact@v5`,
  `actions/deploy-pages@v5`, `gitleaks/gitleaks-action@v3`), which the upstream
  owner can force-push to new code. Each now pins a 40-char SHA with a
  `# vX.Y.Z` comment, kept current by Dependabot, and tests assert both the SHA
  pin and the version comment for every workflow. (#67)
- **The PyPI publish action is pinned to a commit SHA.** `publish.yml` used
  `pypa/gh-action-pypi-publish@release/v1`, a mutable branch, in the job that
  holds `id-token: write` for trusted publishing. It now pins
  `ba38be9e` (v1.14.1), and a new Dependabot config keeps the pin current. (#65)

## 0.6.0

### Added

- **`VerboseLoggingMiddleware` class.** The debug logging middleware is now a
  class-based ASGI middleware. `create_logging_middleware()` is retained as a
  thin factory around it, so existing call sites keep working unchanged. (#52)

### Changed

- **Refactored the verbose logging middleware out of a nested-closure factory.**
  `create_logging_middleware` previously built a ~CC-20 async closure containing
  two further nested closures and used mutable single-element lists (`[None]`,
  `[False]`) as `nonlocal` substitutes. The logic now lives in
  `VerboseLoggingMiddleware` with `_log_request`, `_make_send_wrapper`, and
  `_make_receive_wrapper` helpers, and the per-request cells use real `nonlocal`
  variables. Behaviour is unchanged. (#52)

- **Corrected the documented introspection URL safety-check timing.** The
  architecture guide now accurately states that `IntrospectionTokenVerifier`
  checks the configured endpoint on each verification request rather than at
  construction time. (#46)

### Removed

- **Dropped the unused `pydantic` runtime dependency.** `pydantic>=2.0.0` was
  declared in `[project.dependencies]` but never imported anywhere in the
  package, so it only added install surface for consumers. Removed it along with
  the corresponding `deptry` DEP002 suppression. (#58)

### Fixed

- **Saturation events are now logged.** `log_saturation()` was defined but never
  called, so `friction_saturation` events never reached Loki even though
  `FrictionController._detect_saturation` was flagging saturated tools. The
  controller now buffers newly detected saturation events and the registry
  drains and logs them (tagged with the client id) after each recorded call.
  (#57)

- **Closed a controller/lock lookup race during LRU eviction.** Registry
  lookups now return the controller and its lock atomically, preventing a
  concurrent eviction from deleting the lock between separate lookups. (#50)

### Security

- **Introspection client-auth credentials are guarded at runtime, not by
  `assert` (CWE-617).** `IntrospectionTokenVerifier._apply_client_auth`
  previously used `assert` statements to confirm `client_id` / `client_secret`
  were present before building the Basic/Post/Bearer credentials. Because
  `python -O` strips `assert`, the guards could be silently removed, letting the
  code interpolate `None` into a syntactically valid but semantically wrong
  `Authorization` header. The construction-time `ValueError` guards already
  guarantee the invariant, and `_apply_client_auth` now enforces it with real
  `RuntimeError` checks so a missing credential fails loudly regardless of
  `-O`. (#49)

- **Validation errors no longer expose internal backend field names (CWE-209).**
  When a wrapped list response arrived without an expected key,
  `validate_list_response` previously returned `list(data.keys())` in the
  client-visible error message, leaking backend field names through MCP JSON
  error responses. The client-facing message is now generic (`"Backend returned
  {context} in unexpected format"`), and the backend keys and raw payload values
  are logged at `DEBUG` instead of `ERROR` so they no longer surface potentially
  sensitive data in normal operation. (#48)

- **Verbose logging now masks every credential-bearing header by default.**
  `VerboseLoggingMiddleware` previously masked only `Authorization`, leaving
  cookies, API keys, and proxy credentials visible in debug logs. It now masks
  `Authorization`, `Cookie`, `X-API-Key`, and `Proxy-Authorization`
  case-insensitively whenever `mask_auth=True`. (#45)

- **Friction state now survives LRU eviction (CWE-799).** A client that had
  accrued high friction could previously reset it to zero by forcing its own
  LRU eviction — registering `max_clients + 1` distinct OAuth `client_id`s and
  reconnecting with a fresh, zero-friction controller. `FrictionRegistry` now
  keeps a lightweight, non-evictable penalty store that records an evicted
  client's per-tool friction and restores it (as a floor) onto the controller
  it gets on reconnect. Tunable via the new `penalty_ttl` (default `3600.0`s;
  `0.0` disables and restores the legacy fresh-on-eviction behaviour) and
  `penalty_min_friction` (default `0.1`) constructor arguments. (#44)

## 0.5.2

### Added

- **Optional introspection result caching in `IntrospectionTokenVerifier`.**
  The new `introspection_cache_ttl` parameter (seconds; `0.0` = disabled, the
  default) caches successful, resource-validated introspections so a burst of
  requests bearing the same token performs a single introspection instead of
  one per request. This prevents the authorization server's `/introspect`
  endpoint from being hammered — and rate-limited (HTTP 429) — under load, which
  previously surfaced to clients as spurious 401s. Each entry's lifetime is
  capped at `min(ttl, token_exp - now)` so a cached token is never served past
  its own expiry; `active: false`, resource-validation failures, and non-200
  responses are never cached. Cache size is bounded by
  `introspection_cache_max_size` (default 1024, oldest-evicted). Caching is
  opt-in because it trades revocation latency for throughput. (#42)

### Security

- **`IntrospectionTokenVerifier` now rejects `client_auth_method="bearer"` with
  no `client_secret`.** Previously an explicit `bearer` method without a secret
  was silently downgraded to `"none"`, disabling the introspection auth the
  operator had requested. Construction now raises `ValueError`. (#5)

## 0.5.1

### Fixed

- **`IntrospectionTokenVerifier` now accepts a list-format `scope` claim.**
  RFC 7662 defines `scope` as a space-delimited string, but some authorization
  servers (e.g. Keycloak, Okta) return it as a JSON array. List-format scopes
  previously raised `AttributeError` and rejected otherwise-valid tokens. (#37)

### Documentation

- Clarified that `is_safe_url` is not a general-purpose SSRF filter: it does not
  resolve DNS and must not be used to validate untrusted, user-supplied URLs.
  (#38)
- Corrected Protected Resource Metadata references from RFC 9908 to RFC 9728.
  (#34)

## 0.5.0

### Security

- **`IntrospectionTokenVerifier` now enforces RFC 8707 audience binding by
  default.** The `validate_resource` constructor parameter now defaults to
  `True` (previously `False`). Audience binding is enforced out of the box, so
  a token issued for one resource server can no longer be replayed against a
  different resource server that shares the same authorization server
  (CWE-345). The only gate was previously `active=true` from the introspection
  endpoint.

### Breaking changes

- Callers that relied on the previous permissive default will now have tokens
  rejected when the `aud` claim does not match this resource server. Single
  resource-server deployments — where every token issued by the authorization
  server is intended for this resource — can restore the old behavior by
  passing `validate_resource=False` explicitly:

  ```python
  from mcp_authflow_resource import IntrospectionTokenVerifier

  verifier = IntrospectionTokenVerifier(
      introspection_endpoint="https://auth.example.com/introspect",
      server_url="https://mcp.example.com",
      validate_resource=False,  # opt out of RFC 8707 audience binding
  )
  ```

## 0.4.0

### Added

- **`IntrospectionTokenVerifier` caller authentication (RFC 7662 §2.1).**
  The verifier now accepts optional `client_id`, `client_secret`, and
  `client_auth_method` keyword arguments and will authenticate itself when
  calling `/introspect`. Supported methods:

  - `"client_secret_basic"` (default when credentials are supplied) — RFC
    6749 §2.3.1 HTTP Basic: `Authorization: Basic base64(id:secret)`.
  - `"client_secret_post"` — RFC 6749 §2.3.1 form parameters in the POST
    body.
  - `"bearer"` — RFC 6750 bearer auth with a single shared secret
    (`Authorization: Bearer <client_secret>`), for authorization servers
    that protect `/introspect` with a shared secret rather than per-client
    credentials.
  - `"none"` — explicit no-auth (also the behavior when `client_secret` is
    omitted).

  ```python
  from mcp_authflow_resource import IntrospectionTokenVerifier

  verifier = IntrospectionTokenVerifier(
      introspection_endpoint="https://auth.example.com/introspect",
      server_url="https://mcp.example.com",
      client_id="my-resource-server",
      client_secret="...",
      # client_auth_method defaults to "client_secret_basic"
  )
  ```

  The `ClientAuthMethod` `Literal` is exported from the package root for
  callers who want a typed parameter.

### Compatibility

- No breaking changes. Existing
  `IntrospectionTokenVerifier(introspection_endpoint=..., server_url=...)`
  callers send the request without authentication, exactly as before.

## 0.3.0

### Security

- **SSRF (`is_safe_url`):** Replaced naïve `url.startswith()` checks with a
  proper `urlparse` + `ipaddress`-based parser. The previous implementation
  was bypassable in several ways that the new one rejects:

  - IPv6 literals other than `::1` (e.g. `http://[2001:db8::1]/`)
  - IPv4-mapped IPv6 forms (`::ffff:127.0.0.1`) now follow the same loopback
    rule as bare `127.0.0.1`
  - Userinfo injection (`http://evil.com@mcp-auth/` parses to host `mcp-auth`,
    which is the only safe interpretation)
  - Decimal IP forms (`http://2130706433/` for `127.0.0.1`)
  - Hex-dotted IP forms (`http://0x7f.0x0.0x0.0x1/`)
  - Null-host URLs (`http:///path`)
  - Percent-encoded hostnames (`http://%6C%6F%63%61%6C%68%6F%73%74/`)
  - Single-segment HTTP hostnames are now required to match an RFC 1123 DNS
    label (`[a-z][a-z0-9-]*`), preventing numeric or trailing-hyphen forms
    from being accepted as Docker service names.

  The accepted set is unchanged for the documented allowlist — HTTPS, loopback,
  Docker single-segment hostnames, and `*.cluster.local` — but bypasses
  outside that allowlist are now closed.

- **`create_logging_middleware`:** Now raises `RuntimeError` unless the
  environment variable `MCP_ENABLE_VERBOSE_LOGGING=1` is explicitly set
  (CWE-532). The middleware logs full request bodies (up to 1000 bytes),
  all headers, and 400-response bodies — when used with MCP servers that
  includes tool arguments and other personal data forwarded to log sinks
  like Loki. The opt-in env var prevents accidental production activation.

  Existing test code that calls `create_logging_middleware` directly will
  need to set `MCP_ENABLE_VERBOSE_LOGGING=1` (e.g. via
  `monkeypatch.setenv` in pytest); see `tests/test_middleware.py` for the
  pattern.

## 0.2.0

### Breaking changes

- Renamed Python import from `mcp_resource_framework` to
  `mcp_authflow_resource` so it matches the PyPI distribution name. The
  package is now installed and imported under the same name:

  ```python
  # Before
  from mcp_resource_framework import IntrospectionTokenVerifier

  # After
  from mcp_authflow_resource import IntrospectionTokenVerifier
  ```

  No compatibility shim is provided; update imports directly.
- The GitHub repository moved from `brooksmcmillin/mcpauth-resource` to
  `brooksmcmillin/mcp-authflow-resource`. GitHub redirects the old URLs,
  but bookmarks and CI configurations should be updated.
- The friction logger names changed from
  `mcp_resource_framework.friction*` to
  `mcp_authflow_resource.friction*`. Update any logging filters that
  pin the old namespace.

## 0.1.0

Initial release on PyPI as `mcp-authflow-resource` (imported as
`mcp_resource_framework`). OAuth 2.0 Resource Server primitives for
MCP: introspection-based token verification with SSRF protection,
RFC 9728 / RFC 8414 / OIDC discovery endpoints, normalize-path and
logging middleware, and the proportional-feedback friction
controller for per-tool rate management.
