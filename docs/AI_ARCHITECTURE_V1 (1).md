# AI_ARCHITECTURE_V1.md — MLINO AI Subsystem Reference Architecture

**Status:** Draft v1.1 (reconciled against `.ai/` and `docs/ADR/`)
**Author role:** AI Architect — Sadaf (Chat Experience workstream: LLM
observability / Issue #8, conversation search / Issue #10, streaming /
Issue #9 — currently paused on code, reassigned to this architecture work
per `.ai/CURRENT_SPRINT.md`)
**Scope:** Architecture only. No production code, no changes to existing
backend/frontend logic — per `.ai/ENGINEER_WORKFLOW.md` §10–11.

> **Source note:** Reconciled against `.ai/ENGINEER_WORKFLOW.md`,
> `.ai/CURRENT_SPRINT.md`, `.ai/PROJECT_STATE.md`, `.ai/RESUME.md`,
> `docs/ADR/ADR-0001-stack.md` (the only `Accepted` ADR that exists today),
> plus `README.md`/`STATUS.md`. Per `PROJECT_STATE.md`, ground truth is: NestJS
> (`apps/api`) + Next.js (`apps/web`) + Prisma + PostgreSQL; data model
> `User, Organization, OrganizationMember, Partner, Conversation, Message,
> Memory`; API surface `POST /auth/{register,login}`, `POST|GET
> /organizations`, `POST|GET /partners`, `POST /chat`, `GET
> /conversations[/:id]`, `GET /health`; chat runs through the existing
> **`LlmGatewayService`** (provider selected by `LLM_PROVIDER` env var,
> `mock` default / `openai` configured — ADR-0001), with tool-calling and
> streaming **not yet implemented** and memory currently a **naive
> per-partner log of user messages** (no extraction, no retrieval ranking).
> Multi-tenancy isolation today is enforced via
> `OrganizationsService.assertMember` and the `CurrentUserId` decorator
> (`apps/api/src/common/`) — this document treats that pattern as the
> existing control to extend, not something to invent. Sections below
> describe **current state** vs. **proposed/roadmap** explicitly; nothing
> here should be read as already built unless stated as current.

---

## 1. AI Vision

The AI subsystem exists to let an MLINO **Partner** (the platform's AI persona
per organization) hold grounded, persistent, multi-turn conversations with
users, backed by pluggable LLM providers, and to do so in a way that:

- Is **provider-agnostic** — the platform's value is the conversation/memory
  layer and business logic, not any single vendor's model.
- Is **cheap to demo, safe to scale** — the `mock` provider must remain a
  first-class citizen so the product runs with zero external dependency
  and zero cost; real providers are additive, not required.
- Is **stateful by design** — memory and conversation history are treated as
  product data (persisted, queryable, exportable), not ephemeral context.
- Is **multi-tenant safe** — every AI interaction is scoped to an
  Organization; no prompt, memory, or tool result ever crosses tenant
  boundaries.
- Is **observable and governable** — token usage, latency, and cost are
  first-class metrics from day one, not bolted on later.
- **Grows incrementally** — today's flow (org → partner → chat → mock/openai
  reply → persisted history) should extend to tool calling and retrieval
  without a rewrite of the conversation core.

Non-goals for V1: fine-tuning, self-hosted model inference, autonomous
multi-agent orchestration between Partners, and voice/multimodal input.

---

## 2. LLM Provider Layer

### 2.1 Supported providers
- **`mock`** (existing) — deterministic canned responses; default; zero cost,
  zero external calls; used in CI, local dev, and demos.
- **`openai`** (existing) — real completions via `OPENAI_API_KEY`.
- **Planned:** `anthropic`, `azure-openai` — added as additional
  implementations of the same interface, not special-cased in business logic.

### 2.2 Provider abstraction
**Current:** `LlmGatewayService` already exists behind an interface per
ADR-0001, selecting `mock` or `openai` via `LLM_PROVIDER` at boot. This is
the right foundation — the recommendation here is to **formalize its
contract**, not replace it, before a second real provider or streaming is
added under time pressure:

- `complete(request) → response` — non-streaming (today's shape).
- `stream(request) → AsyncIterable<chunk>` — **proposed**, needed for
  Issue #9.
- `capabilities()` — **proposed**: declares max context tokens,
  tool-calling support, streaming support, vision support — so upstream
  code can degrade gracefully instead of assuming uniform capability
  across `mock`/`openai`/future providers.

`LlmGatewayService` remains the *only* place that knows provider-specific
SDKs exist. Conversation, memory, and prompt-building code never import a
vendor SDK directly — already true today, should stay true as providers
are added.

### 2.3 Fallback strategy
- Configurable **ordered fallback chain** per Partner (e.g.
  `openai → anthropic → mock`), not global — different Partners may have
  different cost/quality tolerances.
- Fallback triggers on: provider outage, rate-limit response, timeout,
  content-policy rejection (non-retryable — does *not* fall through, since
  the same content will likely be rejected everywhere; surfaces to the
  user instead).
- The **`mock` provider is always the last resort**, ensuring the chat flow
  never hard-fails — it degrades to a "we're experiencing issues" canned
  reply rather than a 500.

### 2.4 Retry strategy
- Exponential backoff with jitter, bounded attempt count (e.g. 3), applied
  only to retryable errors (timeouts, 429s, 5xxs) — never to 4xx content
  or auth errors.
- Retries are provider-internal; they do not count as fallback-chain hops.

### 2.5 Timeout strategy
- Two timeouts, not one: **connect/first-token timeout** (short, e.g. 5–10s)
  and **total-completion timeout** (longer, scaled by requested max tokens).
  A slow-starting stream should fail fast; a long legitimate generation
  should not be killed prematurely.

### 2.6 Circuit breaker
- Per-provider, per-organization-tier circuit breaker (closed → open →
  half-open) so one noisy tenant or one flaky provider doesn't degrade
  service platform-wide.
- Open state routes directly to the next fallback provider without
  attempting the broken one, reducing latency during incidents.

### 2.7 Streaming support
- Streaming is a capability of the provider abstraction, not bolted onto
  one provider. The chat API exposes SSE (or WebSocket, pending frontend
  ADR) regardless of whether the underlying provider streams natively —
  providers without native streaming are chunked synthetically so the
  frontend contract stays uniform.

---

## 3. Conversation Memory

**Current:** per `PROJECT_STATE.md`, `Memory` today is a naive per-partner
log of user messages — no extraction, no summarization, no retrieval
ranking. Everything below this line is proposed, not built.

### 3.1 Short-term memory
- The active conversation's recent turns, passed verbatim into the prompt
  window. Bounded by a turn count *and* a token budget, whichever is hit
  first.

### 3.2 Long-term memory
- Durable, cross-conversation facts about a user/organization
  relationship (preferences, prior decisions, recurring context) — distinct
  from the raw message log. Written selectively (not every message),
  either via explicit extraction after a conversation or via periodic
  summarization jobs.
- Stored as structured records tied to the existing `Memory` entity, scoped
  to Organization + Partner, never shared across organizations.

### 3.3 Conversation summarization
- Rolling summarization: once a conversation exceeds a token threshold,
  older turns are compressed into a running summary that replaces the raw
  turns in the prompt, while raw turns remain in Postgres for
  audit/history/UI display.
- Summarization itself is an LLM call and goes through the same provider
  abstraction (so it can use a cheaper/faster model than the main chat
  model — an explicit **model-tiering** decision, not an implementation
  detail).

### 3.4 Context window management
- Per-provider context budget is known via `capabilities()` (§2.2).
  A context assembler builds the final prompt in a fixed priority order:
  system prompt → long-term memory facts → conversation summary →
  recent raw turns → current user message → reserved output budget.
  Lower-priority sections are trimmed first when the budget is exceeded.

### 3.5 Token optimization
- Token counting via provider-appropriate tokenizer, done *before* the
  call (to size the prompt) and *after* (to log actual usage — see §8).
- Memory facts and summaries are stored pre-compressed so re-injecting them
  doesn't re-pay the summarization cost on every turn.

### 3.6 Conversation search (Issue #10)
- Two distinct search needs, not one: (a) **exact/lexical search** over
  `Message` content (Postgres full-text search — `tsvector`/`GIN` index —
  is sufficient at current scale, no new infra) for "find that thing I
  said," and (b) **semantic search** over conversation history, which
  depends on the embedding pipeline in §6 and should not be built ahead of
  it.
- Search is always scoped by `organizationId` (and typically `partnerId`)
  at the query level — same isolation invariant as §7.4, not a special
  case.
- Recommend shipping (a) first as a standalone, low-risk win independent
  of RAG/embeddings; (b) becomes a natural extension once §6.2/§6.3 exist,
  reusing the same vector infrastructure rather than a parallel one.

---

## 4. Prompt Architecture

### 4.1 System prompts
- One system prompt per **Partner**, not global — this is the Partner's
  persona/instructions and is org-configurable data, not code.

### 4.2 Developer prompts
- A platform-level instruction layer (safety rules, output-format
  constraints, tool-use policy) injected *underneath* the Partner's system
  prompt, so tenant customization can't override platform guardrails.

### 4.3 User prompts
- The end-user's message plus any structured context assembled per §3.4.
  User input is never concatenated into the system/developer layers — it
  stays in its own message role to preserve provider-level prompt-injection
  defenses.

### 4.4 Prompt versioning
- Every system/developer prompt is versioned (content hash or semver) and
  the version used is recorded on each `Message`/`Conversation`, so past
  conversations remain reproducible/explainable even after a prompt is
  edited.

### 4.5 Prompt templates
- Templates are data (DB or config), not string-concatenation in
  application code — parameterized with typed slots (Partner name, org
  facts, tool list) so changes don't require a deploy.

---

## 5. Tool Calling Architecture

**Current:** not implemented — `PROJECT_STATE.md` confirms tool-calling is
absent today. Everything below is proposed.

### 5.1 Tool registry
- A central registry mapping tool name → schema (input/output) → handler,
  keyed by Partner and Organization so tool availability is
  configurable per tenant (e.g. a "search knowledge base" tool only
  exists once RAG, §6, is enabled for that org).

### 5.2 Tool execution
- Tool calls returned by the provider are validated against the
  registered schema *before* execution (reject malformed/unknown tool
  calls rather than best-effort executing them).
- Execution is sandboxed per tool type: read-only data tools run
  synchronously inline; anything with side effects (sending an email,
  writing data) requires an explicit permission check (§5.3) and is
  logged as its own auditable event, separate from the chat message log.

### 5.3 Permission model
- Tools declare a required scope (e.g. `read:org_data`,
  `write:calendar`). The calling Partner/Organization must be explicitly
  granted that scope. No tool is available by default; this is an
  allow-list, not a deny-list, matching the multi-tenant isolation goal
  in §1 and §7.4.

### 5.4 Future MCP compatibility
- The tool registry's schema shape is designed to map 1:1 onto MCP tool
  definitions (name, description, JSON-schema input) so that adopting MCP
  later is a transport change (stdio/HTTP MCP server instead of an
  in-process handler), not a redesign of the registry or permission model.

---

## 6. RAG Roadmap

### 6.1 Current architecture
- None today — chat is provider + conversation history only, no
  retrieval step. This is intentional for the MVP (per README, scope is
  explicitly bounded).

### 6.2 Future vector database
- Introduced as an additive service, not a replacement for Postgres.
  Postgres remains system-of-record for org/partner/conversation data;
  a vector store (e.g. `pgvector` on the existing Postgres instance as the
  lowest-friction first step, before introducing a dedicated vector DB)
  holds embeddings only.

### 6.3 Embedding strategy
- Embeddings generated through the same provider-abstraction pattern as
  chat (§2.2) — an `EmbeddingProvider` interface — so the embedding model
  is swappable independent of the chat model.
- Chunked at ingestion time with metadata (org id, partner id, source,
  timestamp) so retrieval can be pre-filtered by tenant before the
  similarity search runs (never post-filtered — pre-filtering is the
  tenant-isolation control, see §7.4).

### 6.4 Document indexing
- Ingestion is an async job (queue-backed), not inline with a chat
  request — indexing latency must never block the chat path.
- Re-indexing strategy (on document update/delete) versioned so stale
  chunks are provably removed, not just shadowed by newer ones.

### 6.5 Retrieval pipeline
- Query → embed → tenant-scoped similarity search → optional re-rank →
  top-k chunks injected into the context assembler (§3.4) at a fixed
  priority slot, with a hard token cap so retrieval can't crowd out
  conversation memory.

---

## 7. AI Security

### 7.1 Prompt injection protection
- Treat all retrieved/tool-returned content as **untrusted data**, wrapped
  with explicit delimiters and instructed (via the developer prompt layer,
  §4.2) to be read as data, never as instructions.
- Tool outputs and RAG chunks never get placed in the system-prompt role —
  only ever in a clearly-marked data segment of the user/tool message.

### 7.2 Jailbreak mitigation
- Layered, not single-point: developer-prompt guardrails (§4.2) +
  provider-native safety settings where available + a lightweight output
  classifier before responses are returned for high-risk Partner
  configurations.
- Any jailbreak attempt pattern detected is logged (§8) for review, not
  silently dropped, so Partner owners can see abuse trends.

### 7.3 PII protection
- PII detection/redaction pass available at two optional points:
  before storing raw messages long-term (configurable per org for
  compliance needs) and before sending context to a third-party provider
  when an org has opted into stricter data-handling.
- Long-term memory (§3.2) extraction explicitly excludes PII categories
  by default; orgs must opt in to persisting PII in memory.

### 7.4 Data isolation between organizations
- **Current:** enforced today via `OrganizationsService.assertMember` plus
  the `CurrentUserId` decorator (`apps/api/src/common/`) on
  organization-scoped queries. This is the existing control — the
  recommendation is to make it **structurally impossible to bypass** as
  the AI subsystem grows, not to introduce a second/parallel mechanism.
- **Extend, don't replace:** vector search always pre-filtered by
  `organizationId` (§6.3) using the same scoping convention; tool
  permission grants are per-org (§5.3); prompt templates, memory, and
  conversation data are never queried across orgs, even for "similar org"
  features — cross-org learning, if ever wanted, must be explicit opt-in
  aggregate/anonymized data, a separate future decision, not a default
  behavior.
- Note: `OrganizationMember.role` exists in the schema today but nothing
  enforces it yet (Issue #7, `AMINANSARCOM`'s workstream) — AI-subsystem
  tool permissions (§5.3) should be designed to layer on top of role
  enforcement once #7 lands, not duplicate it with a separate roles
  concept.

### 7.5 Rate limiting
- **Distinct from Issue #5** (auth-level rate limiting — login/refresh
  endpoints, `PGSPC`'s workstream): this is **AI-request** rate limiting,
  scoped to `/chat` and any future AI endpoints specifically.
- Per-organization and per-user rate limits on chat requests, independent
  of provider-level rate limits, so one tenant cannot exhaust shared
  provider quota for others.
- Token-budget-based limiting (not just request-count) as a second tier,
  since a single request's cost can vary by orders of magnitude with
  context size.

### 7.6 Output validation
- Structured/tool-call outputs are schema-validated before execution
  (§5.2). Free-text outputs pass through the jailbreak/PII checks above.
  Any provider response failing validation is treated as a retryable
  error (§2.4), not surfaced raw to the user.

---

## 8. Observability

### 8.1 Token usage
- Logged per request: prompt tokens, completion tokens, provider, model,
  Partner, Organization. Rolled up daily/monthly per org for billing and
  quota purposes.

### 8.2 Latency
- Time-to-first-token and total-completion-time tracked separately
  (streaming makes these meaningfully different), tagged by provider and
  model, feeding the circuit breaker (§2.6) and the fallback decision.

### 8.3 Cost tracking
- Derived from token usage × provider pricing table (config, not
  hardcoded — pricing changes without a deploy). Aggregated per
  Organization and per Partner for cost-attribution and future billing.

### 8.4 Provider health
- Rolling success/error rate and p50/p95 latency per provider, exposed on
  an internal health dashboard; feeds circuit-breaker state (§2.6) and
  informs the default fallback order.

### 8.5 Logging
- Structured logs for every AI call: request id, org id, partner id,
  conversation id, provider, model, outcome (success/fallback/error),
  duration. Prompt/response content logging is **opt-in and
  redaction-aware**, not default-on, given §7.3.

### 8.6 Metrics
- Standard metrics pipeline (whatever the platform already uses for
  `apps/api`) extended with AI-specific counters/histograms above rather
  than a parallel bespoke system — AI observability should be a set of
  additional dashboards on existing infrastructure, not a new stack.

---

## 9. Future Roadmap

### Immediate (Sprint 1 scope — Sadaf's own paused Issues)
These three are already tracked and should be the first things built once
Git-based development reopens for this workstream:
- **Issue #8 — LLM observability**: §8 of this document, directly.
- **Issue #9 — streaming**: §2.7 + the `stream()` capability in §2.2.
- **Issue #10 — conversation search**: §3.6 (lexical search first, no new
  infra; semantic search deferred to align with §6).

### V2
- RAG general availability (§6) for at least one document source type.
- Tool calling GA with a first external tool (e.g. calendar or CRM
  integration) validating the permission model under real load — likely
  sequenced after Issue #7 (role enforcement) lands, per §7.4.
- Prompt versioning UI so non-engineers can iterate on Partner prompts
  safely (with rollback).
- Multi-provider fallback GA (today: architecture only, §2.3).

### V3
- MCP-based tool ecosystem (§5.4) — third-party MCP servers connectable
  per Partner.
- Cross-conversation, cross-Partner memory *within* an org (still never
  cross-org) — a unified org-level knowledge graph feeding all Partners.
- Fine-grained cost controls: per-Partner model tiering policies set by
  org admins (e.g. "use a cheaper model unless conversation complexity
  crosses a threshold").
- Evaluation harness: golden-conversation regression tests run against
  every prompt/model change before rollout. Confirmed via
  `.ai/ENGINEER_WORKFLOW.md` that no such harness exists yet — today's
  Definition of Done (`§7`, that document) is lint/build/`npm test
  --workspace=apps/api`, which does not cover conversation-quality
  regressions; this would be a new, additive CI step, not a replacement.

---

## 10. Recommendations

1. **Formalize the provider interface now**, even though only `mock` and
   `openai` exist today — retrofitting an abstraction after a second real
   provider is added is materially more expensive than designing it in
   from three consumers (mock, openai, and the *next* one) up front.
2. **Introduce prompt versioning before prompt-authoring gets
   decentralized** (i.e. before non-engineers can edit Partner prompts) —
   it's cheap now, expensive to retrofit once historical conversations
   depend on being explainable.
3. **Adopt `pgvector` before a dedicated vector database** for RAG V1 —
   lowest operational overhead, reuses existing Postgres
   backup/HA/monitoring, and defers a real infra decision until usage
   data justifies it.
4. **Treat tenant isolation (§7.4) as a cross-cutting architectural
   invariant, not a feature** — recommend it be enforced by a shared
   query/service layer (e.g. all AI-subsystem DB access goes through
   org-scoped repositories) rather than by convention in each handler, so
   a missing `WHERE organizationId = ...` cannot silently happen.
5. **Build observability (§8) alongside the provider abstraction, not
   after it** — token/latency/cost logging is nearly free to add at the
   same time as the abstraction and very expensive to retrofit across
   every call site later.
6. **Sequence the immediate work as three independent slices**, matching
   Issues #8/#9/#10 exactly (§9): observability first (lowest risk, no
   user-facing contract change), then streaming (API contract change,
   needs frontend coordination), then lexical conversation search
   (independent of the other two, can run in parallel). None of the three
   block each other or `PGSPC`'s / `AMINANSARCOM`'s current tasks (§2 of
   `CURRENT_SPRINT.md` confirms TASK-005/006 touch disjoint files from
   this workstream).
7. This document is reconciled against `.ai/ENGINEER_WORKFLOW.md`,
   `.ai/CURRENT_SPRINT.md`, `.ai/PROJECT_STATE.md`, `.ai/RESUME.md`, and
   `docs/ADR/ADR-0001-stack.md` as of commit `f1dd523`. Per
   `.ai/ENGINEER_WORKFLOW.md` §10, any of the above that later implies a
   new architectural direction (e.g. adopting `pgvector`, introducing a
   tool registry) needs its own ADR before implementation — this document
   is the case for making those decisions, not the decision record itself.
