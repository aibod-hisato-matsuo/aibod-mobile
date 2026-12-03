# AIBOD Mobile Integration Contract v0.1

- Date: 2026-12-03
- Status: Draft / upstream verification pending
- Scope: Workcode Management System and SVA Design Factory
- Prerequisite: Bootstrap v0.1

## 1. Architecture

Expo → HTTPS/Tailscale → Django Gateway → Registry Service → Adapter → authoritative upstream API.
Contract A is the mobile OpenAPI contract; B is the internal adapter protocol; C is the verified upstream contract. No direct upstream DB access. Existing systems remain authoritative. Use synchronous DRF/httpx for M1.

## 2. Resource identity and normalization

Registry keys proposed: `workcode`, `sva.component`, `sva.spec`. IDs are opaque strings, preserved exactly, scoped by registry key. Revision is optional and never fabricated. Map upstream fields explicitly; do not derive official IDs or classification. Preserve domain-specific attributes. All times ISO 8601 with timezone where available.

```json
{"ref":{"source_system":"workcode","resource_type":"workcode","id":"DEMO-001","revision":null},"title":"Synthetic example","summary":null,"attributes":{},"permissions":{"read":true,"create":false,"update":false}}
```

DEMO-001 is synthetic. Permissions are computed by the gateway from effective user and upstream policy, never trusted from client input.

## 3. Contract A: proposed gateway endpoints

| Method | Path | Milestone |
|---|---|---|
| GET | /api/v1/health | M1 |
| GET | /api/v1/me | M1 |
| POST | /api/v1/auth/login, /refresh, /logout (under auth) | M1 |
| GET | /api/v1/capabilities | M1 |
| GET | /api/v1/registries/{key}/records | M1 Workcode; M2 others |
| GET | /api/v1/registries/{key}/records/{id} | M1 Workcode; M2 others |
| GET | /api/v1/documents/{id} | M2 SVA |
| GET | /api/v1/documents/{id}/relations | M2 SVA |
| GET | /api/v1/search | M2 |
| GET | /api/v1/registries/{key}/schema | M4 |
| POST | /api/v1/registries/{key}/validate | M4 |
| POST | /api/v1/registries/{key}/records | M4 |

List query: q (optional), limit (default 20, max 50), cursor (opaque, optional). Cursor scoped to query, registry and user; reject invalid cursors. Return data array, meta.request_id, meta.mode (mock/real), meta.next_cursor (nullable). Do not invent pagination support; if upstream cannot support complete pagination, expose capability limitation. Document IDs are scoped to SVA in v0.1; future multi-source document APIs require explicit source scope. URL-encode IDs; verify routing for slash-containing IDs before enabling.

Errors: 400 INVALID_REQUEST; 401 AUTH_REQUIRED; 403 PERMISSION_DENIED; 404 NOT_FOUND (also for concealed resources); 409 CONFLICT; 422 VALIDATION_FAILED; 429 RATE_LIMITED; 502 UPSTREAM_ERROR; 503 UPSTREAM_UNAVAILABLE/CAPABILITY_UNAVAILABLE; 504 UPSTREAM_TIMEOUT. Error envelope: error.code, message, retryable, details (sanitized), meta.request_id. Never leak upstream secrets or raw traces.

## 4. Contract B: adapter protocol

```python
from typing import Protocol

class RegistryAdapter(Protocol):
    def capabilities(self, context: dict) -> dict: ...
    def search(self, query: str, limit: int, cursor: str | None, context: dict) -> dict: ...
    def get(self, resource_id: str, context: dict) -> dict: ...

class WritableRegistryAdapter(RegistryAdapter, Protocol):
    def validate(self, payload: dict, context: dict) -> dict: ...
    def create(self, payload: dict, context: dict, idempotency_key: str) -> dict: ...

class DocumentAdapter(Protocol):
    def get_document(self, resource_id: str, context: dict) -> dict: ...
    def get_relations(self, resource_id: str, context: dict) -> dict: ...
```

Context is server-generated: actor ID, effective permissions, request ID. Typed DTOs should replace dicts during implementation. Read-only adapters must not advertise write capability. Mock and real share contract tests. No fallback from real to mock.

## 5. Contract C: upstream discovery template

For each operation record: capability ID, status (unverified/implemented/partial/missing), HTTP method/path, authentication, request/response schema, pagination, error mapping, authorization semantics, evidence (source file/function/commit), verified environment/date, test result. Never include credentials. Example:

```yaml
service: workcode
base_url_env: WORKCODE_API_BASE_URL
authentication: {type: unverified}
capabilities:
  - id: workcode.search
    status: unverified
    method: null
    path: null
    evidence: []
    field_mapping: {}
    verification: {runtime_test: not_run}
```

Repeat for workcode.get/browse/validate/create; sva.component.search/get/validate/create; sva.spec.search/get/content/relations. A source inspection alone is not a successful runtime test. Missing API requires explicit approval before upstream changes.

## 6. Mapping and integration rules

For each resource map canonical field → upstream field/path → transform → required/optional → evidence. No guessed mapping. Preserve Japanese text, original IDs and revision. Missing mandatory identity/title causes explicit mapping error. Distinguish null, absent and empty. SVA spec relations preserve actual relation type and target reference; no inferred hierarchy from filenames unless formally specified. Render Markdown without executing HTML/scripts; authenticated image retrieval only.

## 7. Security and transport

Tailscale Serve HTTPS only, no Funnel. Gateway authentication separate from VPN. Enforce per-user resource authorization before upstream access and before returning results. Prefer delegated identity where supported; otherwise narrowly scoped service credentials plus verified gateway authorization policy. If upstream permissions cannot be faithfully enforced, block affected operations. Secrets server-side only. Fixed allowlisted upstream hosts; disable arbitrary URL fetch and unsafe redirects. Suggested connect timeout 3s, read timeout 10s, bounded request budget 15s; verify against actual runtime. Retry transient GET only once within budget, not writes. Audit actor, operation, target, request ID, outcome; do not log tokens or full confidential payloads. Cache disabled initially for sensitive records.

## 8. Registration (M4, not M1)

Manual and AI drafts share validation and explicit human confirmation. Bind confirmation to actor, exact payload hash, registry and expiry. Recheck authorization and validation at commit. Upstream allocates official IDs. Idempotency key scoped to actor/operation/payload; upstream must guarantee deduplication or equivalent reconciliation. Timeout after write is unknown, not failed; do not retry blindly. Disable writes until upstream contract and duplicate prevention are verified.

## 9. Chat integration (M3, not M1)

Allowlisted read tools use same Registry Service and permissions. Sources come from retrieved resource refs, not model-generated IDs. Treat retrieved documents as untrusted data. External LLM disabled until egress policy approved. AI may propose drafts only; no direct write tool. Bound tool calls and response sizes.

## 10. Verification gates

- G0: discovery reports for both upstreams, field mappings and auth evidence reviewed.
- G1: mock contract tests pass; no real-to-mock fallback.
- G2: read-only real adapter verified with known authorized record, missing record, denied user, upstream outage, malformed response, Japanese search and pagination if supported.
- G3: iPhone development build reaches real Workcode through tailnet HTTPS and authenticated gateway; real mode visible.
- G4: SVA read integration and document/relations verification (M2).
- G5: writes enabled only after separate M4 review and idempotency tests.

All gates initially NOT RUN. Record commit, environment, expected/actual, result and redacted evidence. Do not claim implementation or verification without execution.

## 11. Agent tasks

A/B: inspect existing repositories read-only; output mobile-api-capabilities.md, mobile-api-gap-analysis.md, mobile-api-contract.yaml. Include evidence, distinguish proposed and existing APIs. C: implement adapter interfaces, mock contract tests, normalized DTOs, errors and capability gating. Do not implement real mappings before A/B results. After review, implement Workcode read adapter first, then SVA read adapters. Do not change upstream systems without approval.

## 12. Open decisions

Actual endpoints, authentication, user authorization model, IDs, pagination, spec storage, upstream deployment and LLM policy are unverified. Proposed registry keys, timeout values and DTOs are design defaults. No implementation or runtime tests performed in preparing this document.
