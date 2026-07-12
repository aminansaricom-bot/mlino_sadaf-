# AI_ARCHITECTURE_SUMMARY.md — MLINO AI Subsystem

**Status:** Draft v1.1 · Architecture only, no implementation.
**Author role:** Sadaf — Chat Experience workstream (Issues #8 LLM
observability, #9 streaming, #10 conversation search), currently paused on
code and reassigned to this work per `.ai/CURRENT_SPRINT.md`.
Reconciled against `.ai/ENGINEER_WORKFLOW.md`, `.ai/CURRENT_SPRINT.md`,
`.ai/PROJECT_STATE.md`, `.ai/RESUME.md`, `docs/ADR/ADR-0001-stack.md`.

## Key decisions

- **Formalize, don't replace, `LlmGatewayService`**: it already sits behind
  an interface (ADR-0001) selecting `mock`/`openai` via `LLM_PROVIDER`.
  Add `stream()` (Issue #9) and a `capabilities()` contract before a
  second real provider is added under time pressure.
- **Per-Partner ordered fallback chain**, `mock` always last resort, so
  chat never hard-fails; retries handle transient errors, fallback
  handles provider-level failure — proposed, not built today.
- **Memory is layered** (short-term → rolling summary → structured
  long-term facts), replacing today's naive per-partner message log
  (confirmed current state per `PROJECT_STATE.md`) with a
  priority-ordered, token-budgeted context builder.
- **Conversation search (#10) splits in two**: lexical search over
  `Message` (Postgres full-text, no new infra — ship first) vs. semantic
  search (depends on the embedding pipeline in §6 — ship second, same
  infra as RAG).
- **Prompts are versioned data**, not code: Partner system prompt sits
  under a platform developer-prompt layer tenants cannot override; prompt
  version recorded per message for reproducibility.
- **Tool calling** (not implemented today) is a registry + JSON-schema +
  per-tool permission scopes, shaped to map onto MCP later; should
  sequence *after* Issue #7 (role enforcement, `AMINANSARCOM`'s
  workstream) lands, so tool permissions layer on real roles instead of
  a parallel concept.
- **RAG roadmap** starts with `pgvector` on the existing Postgres instance,
  tenant-pre-filtered retrieval, async indexing off the chat path.
- **Tenant isolation extends the existing control**
  (`OrganizationsService.assertMember` + `CurrentUserId` decorator) rather
  than inventing a second mechanism — every new AI-subsystem query,
  vector search, and tool grant must go through it.
- **AI-request rate limiting is distinct from Issue #5**
  (auth-level rate limiting, `PGSPC`'s workstream) — separate concern,
  separate limiter, scoped to `/chat` and future AI endpoints.

## Risks

- **Retrofitting the provider abstraction late** is the biggest cost risk
  — formalize `LlmGatewayService`'s contract now, before Issue #9
  (streaming) and a second provider both land under pressure.
- **Prompt-injection / jailbreak surface grows with tool calling and RAG**
  — untrusted content (tool outputs, retrieved chunks) must never enter
  the system-prompt role; needs enforcement, not just guidance.
- **Tenant-isolation bugs are silent by default** — recommend the AI
  subsystem's new query paths reuse `assertMember` directly rather than
  reimplementing the check, so a missing scope fails loud, not quiet.
- **Sequencing risk with Issue #7**: building tool permissions before role
  enforcement (#7) ships would create two parallel authorization concepts
  — recommend explicit ordering (see full document, §9–10).
- **No conversation-quality eval harness exists yet** (confirmed against
  `.ai/ENGINEER_WORKFLOW.md`'s Definition of Done, which today covers
  lint/build/unit tests only) — a regression in prompt or model behavior
  would ship undetected until a V3 eval harness lands.

## Future work

- **Immediate (this workstream's own paused issues):** #8 observability →
  #9 streaming → #10 lexical search, in that order, each independent of
  `PGSPC`'s (TASK-005) and `AMINANSARCOM`'s (TASK-006) current work.
- **V2:** RAG GA (one doc source), tool-calling GA (sequenced after #7),
  prompt-versioning UI, multi-provider fallback GA.
- **V3:** MCP-based tool ecosystem, org-level cross-Partner memory,
  per-Partner model-tiering cost controls, golden-conversation regression
  eval harness (new CI step, additive to current Definition of Done).
- Any of the above that implies a new architectural direction (e.g.
  adopting `pgvector`) needs its own ADR before implementation, per
  `.ai/ENGINEER_WORKFLOW.md` §10 — this document motivates those
  decisions, it isn't a substitute for them.
