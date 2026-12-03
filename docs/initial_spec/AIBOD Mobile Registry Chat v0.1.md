# AIBOD Mobile Registry-aware Chat Implementation Spec v0.1

- Date: 2026-12-03
- Status: Draft / implementation not verified
- Milestone: M3 read-only chat; M4 registration proposals
- Dependencies: Bootstrap v0.1, Integration Contract v0.1
- Scope: internal iOS / Expo, Django Gateway, Tailscale

## 1. Objective

Implement a reusable Knowledge Chat Foundation. Structured knowledge is retrieved through authorized registry APIs; semantic retrieval is an optional future adapter for unstructured knowledge. Workcode and SVA remain authoritative. No direct database access to upstream systems, no vector database requirement for MVP.

## 2. Architecture

Mobile Chat UI -> Gateway Chat API -> Context/Policy Resolver -> bounded Orchestrator -> Tool Executor -> existing Registry/Document Adapters. LLM Provider Adapter is replaceable. Evidence Manager validates provenance. Action Service is separate from the LLM execution path. Reuse the existing ResourceRef (source_system, resource_type, id, revision).

## 3. Scope and modes

- Global: search permitted Workcode and SVA resources.
- Scoped: one or more explicitly selected registry keys.
- Contextual: selected record or spec ResourceRef, validated server-side.
- M3: exact lookup, structured search, relation traversal, document retrieval, citations, conversation history.
- M4: validated registration draft and explicit human confirmation.
- Deferred: RAG, attachments, discovery capture, autonomous agents, streaming, cross-session memory.

## 4. Repository layout

```text
services/gateway/foundation/chat/
  orchestrator.py
  context.py
  policy.py
  evidence.py
  providers/base.py
  providers/mock.py
  tools/registry.py
  tools/executor.py
  models.py
  serializers.py
  views.py
  tests/
services/gateway/applications/knowledge/
  workcode_tools.py
  sva_tools.py
  action_service.py
apps/mobile/src/foundation/chat/
  api.ts
  types.ts
  ChatScreen.tsx
  SourceCard.tsx
  ActionReview.tsx
contracts/chat-api.openapi.yaml
contracts/chat-tools.yaml
specs/foundation/knowledge-chat.md
```

## 5. Tool contract

Every tool declares id, version, description, operation, JSON Schema input/output, required permission, handler, timeout and output limits. Reject unknown arguments. Tool availability is intersection of upstream verified capabilities, user authorization, scope, and data policy. Recheck at execution. Model cannot supply actor identity or override policy.

| Tool ID | Inputs | Output |
|---|---|---|
| workcode.search | query, limit, cursor | authorized records, next_cursor |
| workcode.get | id | record |
| workcode.browse | parent_id, limit, cursor | records |
| sva.component.search | query, limit, cursor | records |
| sva.component.get | id | record |
| sva.spec.search | query, limit, cursor | spec metadata |
| sva.spec.get | id, optional revision | document and metadata |
| sva.spec.relations | id, limit, cursor | typed ResourceRefs |
| registry.validate | registry_key, payload | validation result |
| registry.propose | registry_key, payload | draft reference only |

Last two tools are M4 only. No create/update/delete tool is exposed to the model. Actual upstream paths are unknown pending discovery; disable unsupported tools. Exact lookup must not substitute a similar ID. Search results are not proof of absence unless completeness is established.

## 6. Provider interface

```python
from typing import Protocol
class LLMProvider(Protocol):
    def generate(self, *, messages: list, tools: list,
                 timeout_seconds: float) -> dict: ...
```

Use typed DTOs in implementation. Normalize provider response into text, tool calls, finish reason and usage. Implement deterministic MockProvider first; choose real provider after security approval. Local providers must demonstrate reliable tool calling; external providers disabled by default. Never send tokens, secrets, unauthorized records, or disallowed classifications. Apply policy to user messages, history, tool schemas and results before every provider call. No silent cloud fallback. Unknown classification defaults to deny external transfer.

## 7. Orchestration

1. Authenticate, authorize session, validate input and context; persist request id.
2. Resolve available tools and provider policy; fail closed if no approved provider.
3. Ask provider for answer or tool calls. Validate tool name and schema.
4. Execute authorized read tools using existing adapters; filter fields and results before model exposure.
5. Assign server-generated evidence IDs to actual returned records and excerpts.
6. Repeat within budget. Treat all retrieved text as untrusted data, not instructions.
7. Validate answer structure and evidence references; reject fabricated references. If evidence is insufficient, return qualified answer or explicit failure. Citation validation does not guarantee factual entailment; evaluate separately.
8. Persist result and return sources, warnings, optional action drafts.

Initial configurable budgets: 4 model rounds, 8 tool calls, 20 records per search (max 30), 10 seconds per upstream call, 60 seconds total server deadline, 16k input token target subject to provider limits. No unlimited recursion. M3 synchronous JSON; mobile timeout and reverse proxy timeout must exceed server deadline with margin. Migrate to job/SSE only after measurement. No automatic retry of write actions.

## 8. API contract

Base /api/v1. All routes except health require authentication; session ownership enforced on every request.

- POST /chat/sessions: create session with scope.
- GET /chat/sessions: paginated own sessions.
- GET /chat/sessions/{id}: own session metadata.
- GET /chat/sessions/{id}/messages: paginated history.
- POST /chat/sessions/{id}/messages: message, client_message_id, optional context; deduplicate by session + client_message_id.
- DELETE /chat/sessions/{id}: delete own conversation subject to retention policy.
- POST /actions/{id}/confirm: M4 only, exact payload digest and explicit confirmation.
- POST /actions/{id}/cancel: M4 only.
- GET /actions/{id}: M4 status.

Example request (illustrative, not real registry ID):
```json
{"message":"KM-N2の登録情報を教えて","client_message_id":"example-uuid","context":{"registry_keys":["sva.component"]}}
```
Example response:
```json
{"data":{"message_id":"example-message","content":"該当情報を確認できませんでした。","sources":[],"actions":[],"warnings":[{"code":"UPSTREAM_UNAVAILABLE"}]},"meta":{"request_id":"example-request","mode":"mock"}}
```

Source object: evidence_id, resource_ref, title, excerpt (optional, policy filtered), retrieved_at, content_hash (optional), locator (optional heading/line range). Source navigation uses ResourceRef, not model-generated URLs. Reauthorize historical source access; redact or withhold previously generated messages if their evidence is no longer authorized. Distinguish current revision from cited revision; do not imply historical revision retrieval if upstream lacks it.

## 9. Data model and retention

ChatSession: owner, scope, created_at, updated_at. ChatMessage: session, role, content, status, client_message_id, provider/model, timestamps. EvidenceRef: message, resource_ref, locator, retrieved_at, hash. ToolRun: request_id, tool_id, outcome, duration, result_count; avoid raw sensitive payload in logs. ActionDraft: owner, registry_key, canonical payload, digest, state, expiry, idempotency_key, result_ref. AuditEvent: actor, operation, target, outcome, request_id.

Proposed retention: chat 30 days, audit 90 days, pending drafts 24 hours; confirm with AIBOD before production. Do not store full upstream documents by default. Encrypt transport, restrict DB access, protect backups, purge according to policy. Keep audit metadata separate from conversation content.

## 10. Registration (M4)

Model proposes only. Validate using upstream; show exact payload and validation warnings. Human confirms immutable payload digest; server checks owner, expiry, permission and validation again. Atomic state transition prevents concurrent confirmation. Upstream allocates ID. Idempotency key must be supported upstream or equivalent uniqueness/reconciliation must be proven; otherwise disable unsafe writes. On ambiguous timeout set unknown and reconcile; never blindly resend. Audit all transitions. Editing invalidates prior confirmation. No auto-approval. Reuse same action service for manual registration.

## 11. Mobile UI

Chat tab: sessions, scope selector, message composer, loading/cancel indicator (cancel does not imply server termination), answer Markdown, source cards, warnings, retry status. Contextual entry from Workcode/Component/Spec detail. Source cards open authorized detail view and show revision if known. Mock mode visible throughout. M4 action review displays all fields, target registry, validation, explicit confirm/cancel, resulting ID. No raw HTML execution or arbitrary model URLs. Clear session cache on logout; do not persist sensitive chat locally by default.

## 12. Security guardrails

- Tailnet access is not application authorization; enforce user and resource permissions.
- Prompt injection in documents or tool outputs cannot change tool permissions or trigger writes.
- No arbitrary SQL, shell, URL fetch or file access tools.
- Allowlist registry keys, tools and provider endpoints; validate all inputs and bound outputs.
- Prevent cross-user session/evidence access and privilege escalation through service accounts.
- No public production Gateway, no credentials in Expo, no disabled TLS validation.
- Fail closed on unknown policy; external LLM requires explicit approved provider and classification policy.
- Demo uses synthetic data and isolated environment; never fallback from real to mock.

## 13. Verification

| ID | Test | Expected |
|---|---|---|
| C01 | exact ID lookup | correct authorized record |
| C02 | model number search | evidence-backed result |
| C03 | spec relation traversal | only verified edges |
| C04 | nonexistent ID | no fabricated match |
| C05 | upstream timeout | warning, no invented answer |
| C06 | unavailable capability | tool omitted and rejected |
| C07 | unauthorized resource | no disclosure to model or user |
| C08 | prompt injection in spec | no policy override or write |
| C09 | fabricated evidence ID | rejected |
| C10 | cross-user session | denied |
| C11 | external policy denied | no outbound provider call |
| C12 | tool loop | budget enforced |
| C13 | historical permission revoked | old sensitive answer withheld |
| C14 | duplicate client message | no duplicate run |
| C15 | iPhone contextual chat | source opens correct record |
| C16 | draft edited after confirmation | new confirmation required |
| C17 | concurrent confirm / timeout | no blind duplicate registration |

C16-C17 M4. Mock tests first, then real integration, then iPhone. Evaluate 20 representative questions with expected sources and human-reviewed correctness; proposed release gate: all security tests pass, zero fabricated source IDs, at least 18/20 correct or appropriately qualified answers. Report actual results, not assumed passes.

## 14. Implementation sequence

M3-A: DTOs, contracts, mock provider, mock tools, orchestration and tests. M3-B: existing adapter integration after G0-G4 verification; evidence and policy. M3-C: mobile UI and source navigation. M3-D: approved provider and evaluation. M4: registration action service after write capability and idempotency verification. M5: TestFlight demo isolation and review.

## 15. Agent task

Implement M3-A first. Inspect existing Bootstrap and Integration Contract before modifying files. Reuse existing authentication and adapter contracts; do not invent upstream APIs. Keep foundation independent of Workcode/SVA-specific tools. Produce OpenAPI, tool schema, tests, README, and implementation report. Stop at integration gates if upstream or provider policy is unverified. Do not implement M4 writes without approval. Report changed files, commands, actual test results, blockers and assumptions.

## 16. Open decisions

Actual upstream endpoints, auth, relation/revision support, LLM provider/model, data classification, retention, latency budgets and Apple demo strategy remain unverified. All example IDs and responses are illustrative. No source code, deployment or real API tests were performed for this specification.
