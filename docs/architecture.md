# AI-SATHI v2 - Architecture Decisions

This document provides a record of structural modifications from the original plan (`docs/product.md`, `docs/archive/product/trd.md`,
`docs/roadmap.md` in the v1 repo) and **why**, based on a review of 2026 production
practice for WhatsApp AI agents, Indic-language voice pipelines, and RAG systems.
Read this before touching any code - it's the map of *the architectural structure of the repository*.

---

## 1. Orchestration: keyword-router + Celery FSM → LangGraph state machine

**v1 problem:** `services/gateway/router.py` dispatched on hand-written keyword sets
(`FINANCIAL_KEYWORDS`, `SCHEME_KEYWORDS`, ...) into independent Celery tasks that each
read/wrote Redis session state by convention. Nothing enforced that a task left the
session in a valid state; debugging "why did the assistant get stuck" meant manual inspection of Redis instances.

**v2 decision:** Replace the router + Celery-task-per-feature pattern with a single
**LangGraph `StateGraph`** (`services/orchestrator/graph.py`, 14 nodes). Conversation state is a
typed object; currently the graph compiles with **`MemorySaver()`** (in-memory checkpointer —
state is lost on process restart; persistent PostgreSQL checkpointing is planned future work).
Intent classification, ledger entry, scheme RAG, and confirmation are *nodes* with explicit
edges, not separate Celery entrypoints. This is the dominant 2026 pattern for stateful,
branching, human-in-the-loop agents (Klarna, Replit, Elastic all run LangGraph for
this exact reason - see `docs/archive/research/agent-frameworks.md`).

Historically, Celery was **kept** only as the execution substrate (so a slow node wouldn't block the
20s WhatsApp webhook ack) - LangGraph ran *inside* a Celery task, not instead of it.

> **Superseded, see §11 below.** Celery (and the Redis broker it needed) has been removed
> entirely - LangGraph now runs inside a FastAPI `BackgroundTask` in the same process as the
> **`/webhook/web`** endpoint (with a `1 MB` payload limit and HMAC-SHA256 verification).
> There is no separate Celery worker or 20s WhatsApp ack hop. The reasoning above about
> *why LangGraph replaced the keyword router* still holds; only the execution substrate
> underneath it changed.

## 2. Voice stack: Bhashini-primary → Sarvam-primary, free local fallback

**v1 problem:** TRD specified Bhashini as the primary STT with self-hosted Whisper as
fallback. As of 2026, independent Bengali STT benchmarks show Sarvam AI's ASR is
measurably more accurate and lower-latency on regional/dialectal Bengali than
Bhashini, while Bhashini's free tier is excellent for cost control but not built for
latency-sensitive production traffic.

**v2 decision:** `services/voice_gateway/provider_cascade.py` tries, in order:

1. **`saaras:v4`** (fallback: `saaras:v3`; Sarvam's STT model) - primary, paid, best accuracy/latency (`0.60` STT confidence floor in `provider_cascade.py`).
2. **Self-hosted fine-tuned `faster-whisper`** - free, zero marginal cost, the only
   fallback tier (see §8 below - this is no longer an optional nicety, it's the sole
   safety net now that OpenAI has been removed entirely).

`faster-whisper` runs CPU-only inside the same container as everything else (see §11)
- there is no separate GPU box provisioned for it or for anything else in this
deployment.

## 3. Structured input: voice-only → WhatsApp Flows for forms

**v1 problem:** Onboarding and the 5-question scheme-eligibility dialogue were both
voice/freeform-text round-trips through STT → LLM extraction → confirm. For
*structured* data (district selection, age, yes/no eligibility questions) this is
slower, costs an LLM call per turn, and is more error-prone than necessary.

**v2 decision:** Use **WhatsApp Flows** (Meta's native multi-step form UI, tap-to-select)
for onboarding and eligibility intake - see
`services/gateway/whatsapp_flows/scheme_eligibility_flow.json`. Voice stays the
*primary* channel for the ledger (genuinely unstructured speech) and for users who
prefer it everywhere, but structured branches no longer round-trip through an LLM.

> **Update, §10.3 below:** as of Pass 3, ledger *confirmation* (not just intake) also
> has a Flow option - `ledger_confirm_flow.json` - extending this same v2 decision to
> the one remaining plain-text confirm/correct loop that predates it.

## 4. LLM usage: cascaded by task criticality, Sarvam-first

**v1 problem:** The roadmap's "phased migration" implied a binary switch - pay for
a frontier model everywhere during MVP, then flip to 100% self-hosted post-pilot.
That either overpays during MVP or silently degrades quality once migrated.

**v2 decision:** `services/orchestrator/model_router.py` routes by task and by
agent tier:
- **Standard tier** (ledger NER, meeting-minutes extraction, intent classification,
  market phrasing, pricing phrasing): Sarvam-30B - cheap, Bengali-native, fast.
- **Advanced tier** (ad captions, negotiation, pricing explanations): Sarvam-105B -
  stronger reasoning for higher-stakes phrasing tasks.
- **Free fallback** (both tiers): self-hosted Qwen2.5-7B via Ollama. As of §8 below,
  this is the *only* fallback - see that section for what changed and why it matters
  more now than when it was originally "just" a cost-saving option.

> **Update, §11 below:** at the Azure pilot's actual traffic (100 users, ~2,000
> msgs/day), the Ollama fallback tier is deliberately **not provisioned at all** - a
> GPU box costs more per month than the entire Sarvam bill at this volume. Every
> agent still has a typed `ModelUnavailableError` path; it just resolves to a
> friendly Bengali retry message instead of a local-model fallback for now.

## 5. RAG hallucination prevention: a hardcoded flag → a real two-pass verifier

**v1 problem:** `pipeline.py` returned `"hallucination_check_passed": True`
unconditionally. There was no actual verification step.

**v2 decision:** `services/rag_service/grounding_verifier.py` implements the
2026-standard two-pass pattern:
1. **Assertion extraction** - pull every number, date, scheme name, and amount out
   of the generated Bengali answer (regex + light NER).
2. **Grounding check** - for each assertion, verify it is actually present in the
   retrieved chunks (not just topically similar). Any ungrounded assertion forces a
   rewrite-or-refuse, never a silent pass-through.

Retrieval itself moves from vector-only to **hybrid**: Postgres full-text search
(`tsvector`/`ts_rank`, zero extra infra) fused with pgvector cosine similarity via
reciprocal rank fusion.

> **Update (Week 1, see §7.1 below):** the v2.0 grounding check above had its own
> gap - it concatenated all chunks before checking grounding, so a number from the
> *wrong* scheme's chunk could still pass as "grounded." This is now fixed.

> **Update, §10.4 below:** Pass 4 generalizes this exact "never trust the model to
> state a sensitive value, verify or structurally prevent it" principle to a second
> surface - `cross_verify.py`, an independent second-model-call check applied to
> pricing-chat outbound messages, not just RAG answers.

## 6. Observability: none → Langfuse from day one

**v1 problem:** No tracing of LLM calls, retrieval quality, or conversation flow
existed in the codebase - only Prometheus counters for business metrics.

**v2 decision:** Self-hosted **Langfuse** (open source, fits the project's
cost-sensitive AGPL posture) wraps every LangGraph node and LLM call. This is what
makes a multi-step, multi-provider agent debuggable by an intern in week one instead
of guessed-at from logs.

> **Update, §11 below:** in the actual VM deployment, self-hosted Langfuse is
> **not provisioned** (it would be an extra always-on service at this scale). Tracing
> is optional and off by default (`LANGFUSE_PUBLIC_KEY` blank); Docker container logs
> are the primary observability layer actually running.

---

## What stayed the same (and why)

- **pgvector co-located with Postgres** instead of a separate vector DB - still the
  right call at this document-corpus scale (≤1M chunks).
- **WeasyPrint for PDF** - no change needed, it already does the job well.
- **FastAPI + Postgres core** - still the right stack for this team size. (Redis is
  no longer part of this list - see §11.)
- **Domain-locked, hallucination-guarded scheme RAG as the trust anchor** - the
  core product insight from the PRD is unchanged, only how it's enforced.

---

## 7. Addendum - Week 1 intern findings (grounding verifier hardening + dead-code audit)

This section is appended, not a rewrite - see §1-6 above for the original
v1→v2 decisions. Append further dated entries here rather than editing history above.

### 7.1 Grounding verifier: per-chunk + scheme-aware checking

`services/rag_service/grounding_verifier.py` (§5 above) originally concatenated
every retrieved chunk into a single string before checking whether an
assertion's surface text appeared in it. That allows a **citation-shaped
hallucination**: if Scheme A's real chunk says ₹1000 and a *different*
retrieved chunk (for Scheme B) happens to mention ₹2500, a generation that
claims "Scheme A gives ₹2500" was marked `all_grounded: True` - ₹2500 *is*
present in the combined context, just attached to the wrong scheme.

**Fix:** grounding is now checked per-chunk, and whenever the answer names a
scheme near an assertion (using a small Bengali/Latin alias table,
`SCHEME_NAME_ALIASES`), that assertion must be found within a chunk
belonging to *that specific* scheme. Nine tests cover this in
`tests/unit/test_grounding_verifier.py`.

**Known limitation, left for a follow-up PR:** scheme-name detection is a
fixed lookback-window alias match, not a real coreference/NER pass.

### 7.2 Dead-code audit: pre-LangGraph v1 remnants still in the tree

The following v1-era files/directories were found to be **unreferenced by
anything in the current v2 wiring** and were recommended for deletion:
`services/gateway/router.py`, `services/ai-worker/`, `services/rag-service/`
(hyphen), `services/pdf-service/` (hyphen), `services/stt/` (hyphen),
`services/vision-service/`. See the running deletion list maintained
alongside this doc for the current status of each.

---

## 8. Vendor consolidation: OpenAI removed, Sarvam-only + free local fallback

**What changed:** every OpenAI call point has been removed - the old
`whisper-1` STT tier, `gpt-4o-mini` text tier, and `gpt-4o-mini` vision tier
are all gone. Every agent (Ledger, Pricing, Market, Government Schemes,
Vision, Advertisement, Negotiation, Speech) now has exactly **two** tiers:

1. **Sarvam** (paid, primary) - `sarvam-30b` for standard-tier text tasks,
   `sarvam-105b` for advanced tasks (ads, negotiation, pricing phrasing),
   `sarvam-vision` for product photo identification, `saaras:v4` (fallback: `saaras:v3`) for STT.
   Circuit breaker in `model_router.py`: **5 consecutive failures / 30s cooldown**, with a
   `0.80` LLM confidence floor (`0.60` STT confidence floor in `provider_cascade.py`).
2. **Local Ollama** (free, self-hosted) - the *only* fallback. `faster-whisper`
   remains the dedicated STT fallback specifically (it doesn't run through
   the general Ollama chat/vision path).

**Why this matters more than it sounds:** previously, OpenAI functioned as
an implicit "this will basically always eventually work" third tier under
Sarvam-and-local. That tier is gone. If `SARVAM_API_KEY` is unset/failing
**and** `USE_LOCAL_MODELS=false`, every text/vision agent now raises
`ModelUnavailableError` immediately - there is no other paid vendor to fall
through to. See §11 below for the current, deliberate decision to run the
Azure pilot in exactly this "no local fallback provisioned" mode, and
`docs/COST.md` for the cascade table.

**Open verification item:** Sarvam Vision's product-photo capability has not
been confirmed against current Sarvam API docs - Sarvam Vision has
historically been positioned as document/OCR intelligence, not general
product-photo understanding. `catalog_node.py`/`vision_router.py` now route
through `route_vision_completion`, which tries Sarvam Vision first and the
local Ollama vision model (`qwen2-vl`) second (when that tier is
provisioned at all - see §11). **Verify Sarvam Vision's actual scope before
relying on it as the production primary.**

**New agent added:** Pricing Recommendation (`services/orchestrator/nodes/pricing_node.py`).
Deterministic core (cost + margin + market-floor math against the seller's
own `production_cost`/`minimum_price`/`preferred_margin`, stored in the new
`seller_profiles` table) - Sarvam is used only to phrase the explanation in
warm Bengali, never to generate the price itself, matching the same
"deterministic core, LLM for language only" pattern already used in
`grounding_verifier.py` and `aggregator.py::classify_trend`.

## 9. Negotiation agent (built) + Flux Pro poster tier (built)

### 9.1 Negotiation agent - `services/orchestrator/nodes/negotiation_node.py`

Follows the guard-rail pattern flagged as a requirement when this agent was
still just a design note: the LLM (Sarvam-105B) is used **only** to phrase
responses in warm Bengali. It never decides whether an offer is accepted,
and it never generates the counter-offer number itself. Three independent,
code-level enforcement points, not prompt instructions:

1. **Accept/reject is a plain Python comparison** (`offer >= floor` in
   `_evaluate_offer`) against a floor computed by the same deterministic
   `_recommend()` function the Pricing agent uses (`pricing_node.py`).
2. **The counter-offer amount is computed in code** (`_compute_counter_offer`,
   a pure function covered by `tests/unit/test_negotiation_node.py`) using
   `max(floor, ...)`, which makes a below-floor result structurally
   impossible, not just unlikely.
3. **A post-generation safety net** (`_contains_amount_below`) scans every
   LLM-generated response for any rupee amount. If the model ever
   hallucinates a lower number, the entire generated message is discarded
   for a deterministic Bengali fallback line - same philosophy as
   `grounding_verifier.py`, applied to a financial floor instead of a
   citation claim.

Capped at `MAX_NEGOTIATION_TURNS = 4`; past that, the agent deterministically
holds firm at the floor price and ends the negotiation.

> **Update, §10.4 below:** Pass 4 wires this agent to
> `shared/knowledge/negotiation_playbook.py` - the *choice* of negotiation
> tactic (anchor / reciprocity / justify-value / graceful walk-away) is now
> made deterministically from the offer-to-floor ratio and turn number,
> with the LLM only phrasing whichever tactic was chosen.

### 9.2 Flux Pro poster tier - `services/vision_service/flux_poster_client.py`

Real async submit -> poll -> download integration, wired into
`poster_composer.py`'s new `generate_poster()` as the optional first tier.
The existing Pillow `compose_poster()` remains the permanent free fallback.
`catalog_node.py` now calls `generate_poster()` and tags the delivered
poster's trace/S3 key with which tier actually produced it.

**Open verification item:** the endpoint paths and payload shape in
`flux_poster_client.py` are a best-effort implementation against Flux
Pro's documented pattern, not verified against live docs. Any mismatch
raises `FluxUnavailableError` and falls through to Pillow automatically -
it never ships a broken image silently. Verify before trusting Flux as
reliable in production.

---

## 10. Addendum - Passes 1-6: shared cultural/market knowledge, dignity rules,
## Flow-verified ledger writes, friend-style pricing, negotiation tactics, cross-verification

This section, like §7 above, is appended rather than rewriting history.
It covers six incremental passes, each documented in its own
`CHANGELOG_v4`-`v9` file at the repo root - this section is the
architectural summary; those files carry the turn-by-turn detail (what
changed, what's still open, what's honestly unverified) for anyone tracing
a specific decision.

### 10.1 Shared knowledge base - one source of cultural/seasonal context, not N copies

**Problem this solves:** festival timing, seasonal price patterns, and
family-occasion demand signals are relevant to at least four agents
(pricing, negotiation, catalog, market predictor). Without a shared source,
each node either duplicates this knowledge (drifting out of sync, the same
failure mode `bengali_calendar.py`'s `GREGORIAN_MONTHS_BENGALI` already had
before it was centralized) or simply doesn't have it.

**Decision:** `shared/knowledge/context.py` is the single source. Its one
public entry point, `get_context_for_agents(month, block, district)`,
returns statewide festivals (`FESTIVALS`), district-specific melas
(`DISTRICT_MELAS`, Pass 6), and generic seasonal weather/price notes
(`SEASONAL_PATTERNS`) - all as plain data, never phrased Bengali prose, so
every calling node still routes final phrasing through `model_router.py`
per the existing "deterministic core, LLM for language only" split.

**What's real vs. approximate, stated once here and per-entry in the file
itself:** every festival/occasion/mela entry carries a `source_note` citing
where it came from. Dates are typical-month approximations, not a real
per-year lunar/panchang calendar - `sources_todo` at the bottom of the file
lists exactly what a live calendar API integration would need to replace
this with.

**What this is not:** a "100+ verified entries" catalog. As of Pass 6 it's
~14 life-cycle occasions, 11 statewide festivals, 5 district melas.

### 10.2 Dignity guidelines - one shared tone contract, and an explicit no on caste/rashi

`shared/knowledge/dignity_guidelines.py` centralizes the tone rules now
prepended to every Bengali-facing conversational system prompt. The same
module documents, explicitly, why **caste, gotro/gon, and rashi (zodiac)
are not tracked anywhere in this codebase** despite being requested: none
of the product's actual features need them, and adding caste specifically
as a stored/personalized attribute would create a discrimination-enabling
asset for a population that can't easily contest its misuse.

### 10.3 WhatsApp Flow verification before permanent ledger writes

**Problem this solves:** the original ledger confirmation loop
(`ledger_confirm_node.py`) asks the user to type হ্যাঁ/না - itself a source
of the exact typo/mishearing risk the confirmation step exists to catch in
the first place.

**Decision:** `services/gateway/whatsapp_flows/ledger_confirm_flow.json`
adds a tap-to-confirm form as a second front door onto the *same* save
logic. Critically: **there is still exactly one code path that ever writes
to `ledger_entries`** - both confirmation routes call the same `_save()` in
`ledger_confirm_node.py`.

### 10.4 Friend-style pricing chat, negotiation tactics, and cross-agent verification

**`services/orchestrator/nodes/price_chat_node.py`** - a SELLER-facing
conversational pricing negotiation, run before `catalog_node.py` composes a
poster. **`shared/knowledge/negotiation_playbook.py`** - standard,
publicly documented negotiation concepts as strategy labels, never as a
source of numbers. **`services/orchestrator/nodes/cross_verify.py`** - an
independent second model call checks a fully-composed outbound message
against dignity rules, combined with a deterministic numeric-integrity
check that every ₹ figure matches a code-computed value the caller
actually supplied.

### 10.5 What's still open after Pass 6

- Live testing against a real WABA (Flow sends, Flow receives) has not
  happened in this codebase's development so far.
- `negotiation_node.py`'s `is_repeat_customer` signal is hardcoded to
  `False`.
- Christian Bengali life-cycle sourcing is genuinely weaker than the
  Hindu/Muslim entries.
- No live festival/panchang calendar API is wired in.

---

## 11. Addendum - Azure low-cost deployment: Redis, Celery, and MinIO removed

This section is appended per the same convention as §7 and §10 above - it
does not rewrite the v1→v2 reasoning in §1-9, it records what changed when
this codebase moved from a "design for scale" deployment shape to an
actual, specific pilot: **100 SHG members, ~20 messages/day each, so
roughly 2,000 messages/day total (a few messages per minute at peak)**.
That's a three-to-four-orders-of-magnitude gap from the PRD's 12-month
targets (`docs/product.md` §4.2: 50,000 monthly active users). At the
pilot's actual scale, several architectural decisions that were correct
"designing for where this goes" became straightforwardly wasteful money at
"where this actually is right now" - this addendum is that correction,
scoped explicitly to the pilot, not a claim that these decisions are right
forever.

### 11.1 Redis removed - dedup and rate-limiting moved to Postgres

**What Redis did in this codebase:** webhook message-ID dedup (`SETNX`),
per-number hourly rate-limit counters (`INCR`/`EXPIRE`), and the Celery
broker/result backend (§11.2 below).

**Why it's gone:** at ~2,000 msgs/day, dedup and rate-limiting are a
handful of small, indexed writes per message - Postgres, which this
codebase already requires for everything else, absorbs that load without
noticing. Running a second managed/self-hosted service whose only jobs are
"a `SET NX`" and "an `INCR`" is not proportionate to this traffic volume.

**What replaced it:** `migrations/0007_webhook_dedup.sql` adds
`webhook_dedup` (PRIMARY KEY on `message_id`, so a retry hits a constraint
violation instead of a fresh insert - the same idempotency guarantee Redis
`nx=True` gave, just enforced by the database's own uniqueness constraint
instead of an atomic Redis command) and `rate_limit_counters` (one row per
phone number per hour bucket, upserted with
`ON CONFLICT ... DO UPDATE SET message_count = message_count + 1`).
`shared/db/dedup.py` exposes the same two operations
(`mark_seen_or_skip`, `check_and_increment_rate_limit`) that
`services/gateway/main.py` calls in place of the old `redis.set(...,nx=True)`
/ `redis.incr(...)` pair.

**Known trade-off, stated plainly:** a Postgres `INSERT` is slower than a
Redis `SETNX` (milliseconds vs. microseconds) and adds one more round-trip
to the same database that holds every domain table (note: the LangGraph
checkpointer currently uses in-memory `MemorySaver()`, not Postgres; persistent
Postgres checkpointing is planned future work). At 2,000 msgs/day this is invisible. It would **not** be the
right call at, say, 50,000 msgs/day - revisit Redis (or a cheaper
alternative like Azure Cache for Redis's Basic tier) if/when Postgres CPU
becomes the actual bottleneck, evidenced by metrics, not assumed in
advance.

### 11.2 Celery removed - turns run in-process via FastAPI BackgroundTasks

**What Celery did (historically):** ran the LangGraph turn invocation in a separate
worker process/container, so a slow node (an LLM call, WeasyPrint
rendering) couldn't block the webhook's own request handling or Meta's legacy
20-second ack window.

**Why it's gone:** that isolation is only valuable when concurrent turns
are common enough that one slow turn could genuinely starve the webhook
handler. At a few messages per minute, the webhook process has ample spare
capacity to also run the turn itself - there's no realistic concurrency
level at this traffic volume where a second process actually buys you
anything, and it was costing a second always-on container plus the
Redis broker in §11.1.

**What replaced it:** `services/gateway/turn_processor.py` -
`process_turn_and_dispatch()` is a direct port of the old
`celery_entrypoint.py::_process_turn_async` (same LangGraph invocation,
same outbound-message delivery loop for text/document/image/flow
messages), called via `background_tasks.add_task(...)` from
`services/gateway/main.py` at **`/webhook/web`** (with `1 MB` payload limit
and HMAC-SHA256 verification) immediately after returning the ack - so
the ack itself is still fast and independent of how long the turn actually
takes to process.

**Known trade-off, stated plainly:** there is no queue anymore, so there
is no backpressure or retry semantics beyond what FastAPI's
`BackgroundTasks` gives you (fire-and-forget within the same process; if
the container crashes mid-turn, that turn is simply lost - no Celery
retry). At this pilot's scale, a lost turn is rare and recoverable by the
user resending; it would not be acceptable at higher stakes or higher
volume. **The first thing to reintroduce if traffic grows** is a real
queue (e.g., Azure Service Bus with a separate consumer container) - not a
return to Celery+Redis specifically, since a managed queue removes the
Redis dependency Celery would otherwise reintroduce.

### 11.3 MinIO removed - native Azure Blob Storage

**What MinIO did:** gave the codebase an S3-compatible API
(`boto3`-shaped: `put_object`/`get_object`/`generate_presigned_url`) for
raw/processed catalog images and generated PDF reports, self-hosted inside
a container app backed by an Azure Files share.

**Why it's gone:** MinIO is a real service that needs to run 24/7 and be
backed by persistent storage - on Azure, that means paying for both a
standing container app *and* an Azure Files share, purely to re-implement
an API that Azure Storage already natively provides. There was no reason
to run a virtual S3 on top of Azure when the platform's own Blob Storage
does the same three operations with **zero standing compute cost**
(billed per GB stored and per operation, not per hour running).

**What replaced it:** `shared/storage/blob_client.py`, using the
`azure-storage-blob` SDK directly. `upload_bytes()` / `download_bytes()` /
`generate_read_url()` are drop-in replacements for
`put_object()` / `get_object()['Body'].read()` / `generate_presigned_url()`
respectively; `generate_read_url()` builds a time-limited SAS URL the same
way the old code built a presigned S3 URL, and is what gets handed to
WhatsApp's `image`/`document` message types as the `link` for Meta's
servers to fetch. `catalog_node.py` and `pdf_service/generator.py` are the
only two call sites that needed updating.

**Known trade-off:** none of real consequence at this scale - this is a
straightforwardly cheaper, equally capable replacement. The one thing to
watch: Azure Blob Storage's SAS-token generation requires the storage
account key directly (parsed out of the connection string in
`blob_client.py`'s `_account_key_from_connection_string`), rather than a
scoped IAM role the way an AWS presigned URL could be issued from a
narrower-privilege credential. Treat the Storage Account connection string
with the same care as any other secret in Key Vault - it is not scoped
down further than "full access to this one account."

### 11.4 Local Ollama fallback: not provisioned, by explicit decision

Per §8's original vendor-consolidation reasoning, every agent already has
a typed `ModelUnavailableError` path if Sarvam fails and no local fallback
is configured. At this pilot's scale, that's the deliberate, chosen
behavior: a GPU box to run Ollama costs meaningfully more per month than
this project's entire expected Sarvam bill at ~2,000 msgs/day. `USE_LOCAL_MODELS`
stays `false` in the Azure deployment; a Sarvam outage degrades to a
friendly Bengali "try again shortly" message for every text/voice/vision
agent, not to a local model. Revisit only if uptime requirements harden
past what a single external vendor can promise.

### 11.5 What this buys, in one sentence

Going from (gateway + worker + Redis + MinIO, ~4 always-on
services) to a **single FastAPI + React app container** within a **3-service prod**
(`postgres`, `gateway`, `caddy`) / **4-service dev** (`postgres`, `azurite`, `app`, `caddy`)
Docker Compose stack (plus Azure Blob Storage via `azure-storage-blob` with SAS URLs in production)
cuts the pilot's fixed monthly infrastructure cost meaningfully, with the trade-offs listed
in each subsection above explicitly accepted at this specific traffic volume - not silently
assumed to hold at any larger scale.

> **Deployment reality check:** No `infra/` directory or `.bicep` files exist in this repository.
> `.github/workflows/deploy.yml` deploys via SSH to a VM running `docker compose -f docker-compose.prod.yml up -d`.

### 11.6 What's still open after this pass

- Single app container replica inside `docker-compose.prod.yml` means no
  high availability - a deploy or crash causes a short gap in webhook
  availability. Acceptable at 100 users; revisit before a larger rollout.
- No queue-based backpressure (§11.2) - a burst well above this pilot's
  expected volume could make the webhook process feel sluggish, since
  turn-processing now shares its CPU/memory budget.
- In-memory `MemorySaver()` checkpointer in `graph.py` loses active multi-turn
  state on container restart (persistent Postgres checkpointing is planned future work).

---

## 12. Late-2026 Codebase Updates & Clean-up

A major refactoring and clean-up pass was conducted to prepare the project for downstream development. Key changes include:

### 12.1 Codebase Comment Stripping
To maintain documentation integrity and establish a clean codebase target, all inline comments, block comments, and docstrings were stripped across all `.py`, `.js`, `.ts`, `.html`, and `.css` files. 
- Shebang headers (e.g., `#!/usr/bin/env python`) and file-encoding declarations (e.g., `# -*- coding: utf-8 -*-`) are explicitly preserved to maintain executable compatibility.
- Multi-line triple-quoted strings serving as SQL queries or HTML email templates have been fully validated and preserved to prevent runtime syntax/query errors.

### 12.2 Structural Integrity & Missing Services Restoration
We restored key application components and routes that had been temporarily archived:
- Restored the active LangGraph routing configuration in the Orchestrator's state machine, linking all missing nodes (`catalog`, `market`, `pricing`, `negotiation`, `price_chat`) within `services/orchestrator/graph.py`.
- Reintegrated the Vision service and Catalog storefront components under `/services` to enable background removal, dual dignity-constrained Bengali captioning, and image/poster compositing.

### 12.3 Environment & Ignore Rules
The repository ignores have been hardened:
- `.gitignore` and `.dockerignore` now exclude `.gemini/` (Antigravity system files), local `logs/`, and node modules (`node_modules/`) globally.

### 12.4 PDF Generation & Platform Compatibility
- Wrapped the `weasyprint` system dependency imports in `services/pdf_service/generator.py` with an `OSError` safety handler. If the platform lacks the underlying GTK+ library (`gobject-2.0-0`), the application falls back gracefully rather than crashing.

### 12.5 Sarvam Document Digitization Integration
Added API client integration for Sarvam's Document Digitization API (`/doc-digitization/v1/jobs` endpoint) to facilitate async extraction of structured information from PDF/document uploads in Bengali. Tested and verified via unit tests.

---

## 13. Full Production Handover Architecture (Late-2026 Release)

### 13.1 Complete System Architecture Diagram

![AI-SATHI System Architecture Diagram](assets/architecture_diagram.svg)

```mermaid
flowchart TB
    subgraph ClientLayer [Client & Access Layer]
        Browser["React 18 SPA (Obsidian & Champagne Gold Luxe UI)"]
        WhatsApp["WhatsApp Business API (Cloud Webhook)"]
        VoiceMic["Audio Mic Stream (WebM / WAV, 16kHz)"]
        DocUpload["Document / Receipt / Passbook Upload"]
    end

    subgraph GatewayLayer [Edge & Security Gateway (Docker Container)]
        FastAPI["FastAPI App Router (/api/v1)"]
        Sanitizer["Input Sanitizer & Phone Validator"]
        JWTAuth["JWT Authentication & Rate Limiter"]
        Dedup["Message Deduplication & Audit Logger"]
    end

    subgraph MiddlemanLayer [Sarvam AI Middleman Layer]
        STT["Saaras v4 (saaras:v4) / Fallback: saaras:v3<br/>• Auto Language Detect (23 Languages)<br/>• mode='verbatim' | 16000Hz"]
        Translate["Mayura v1 (mayura:v1)<br/>• Dialect & Slang Translation<br/>• mode='modern-colloquial'<br/>• numerals_format='international'"]
        Reasoning["Sarvam 105B (sarvam-105b)<br/>• Always-on 128K Reasoning<br/>• Financial NER & Transaction Extraction<br/>• Market Trends & Pricing Advice"]
        Conversational["Sarvam 105B Conversations (sarvam-105b-conversations)<br/>• Dialogue-Tuned Chit-chat<br/>• Empathetic Greetings & Q&A"]
        DocAI["Sarvam Parse (doc-ai/v1/job/digitise)<br/>• Layout-Aware OCR & Tables<br/>• Receipt / Passbook Digitization"]
        VisionAI["Sarvam Vision (Vision)<br/>• Product Image Inspection<br/>• Poster & Catalog Generation"]
    end

    subgraph StateMachine [LangGraph Orchestrator & State Engine]
        IntentRouter["Intent Router (Financial vs Dialogue vs Market vs Report)"]
        LedgerExtract["Ledger NER Extraction Node"]
        ConfirmNode["Confirmation Node (হ্যাঁ / না / সংশোধন)"]
        GeneralChat["General Conversation Node (Direct AI)"]
        CatalogNode["Catalog & Visual Poster Node"]
        ReportNode["Monthly Statement & PDF Generator"]
    end

    subgraph PersistenceLayer [Storage & Infrastructure Substrate]
        Postgres[(PostgreSQL 16 + pgvector<br/>• Persistent Ledgers & Balance<br/>• User Profiles & Auth)]
        Azurite[(Azure Blob Storage / Azurite<br/>• Generated Catalogs & Audio Blobs)]
    end

    Browser --> FastAPI
    WhatsApp --> FastAPI
    VoiceMic --> FastAPI
    DocUpload --> FastAPI

    FastAPI --> Sanitizer --> JWTAuth --> Dedup
    Dedup --> StateMachine

    VoiceMic -.-> STT
    DocUpload -.-> DocAI
    StateMachine <--> MiddlemanLayer

    IntentRouter -->|Intent: LEDGER| LedgerExtract
    IntentRouter -->|Intent: CONVERSATION| GeneralChat
    IntentRouter -->|Intent: REPORT| ReportNode
    IntentRouter -->|Intent: CATALOG| CatalogNode

    LedgerExtract --> ConfirmNode
    ConfirmNode -->|User Confirms 'হ্যাঁ'| Postgres
    ConfirmNode -->|User Cancels 'না'| FastAPI
    GeneralChat -->|Direct Response| FastAPI
    CatalogNode --> Azurite
    ReportNode --> Azurite
```

### 13.2 Sarvam AI Model Stack & Capabilities Matrix

![Sarvam AI Model Stack](assets/sarvam_middleman_stack.svg)

The system integrates the full official Sarvam model ecosystem as an intelligent middleman:

| Service / Capability | Model Identifier | Operational Configuration | Purpose & Flow |
| :--- | :--- | :--- | :--- |
| **Speech-to-Text (STT)** | `saaras:v4` *(fallback: `saaras:v3`)* | `mode="verbatim"`, `language_code="bn-IN"`, 16 kHz | Transcribes regional Bengali and Banglish audio streams with auto dialect detection. |
| **Translation** | `mayura:v1` | `mode="modern-colloquial"`, `numerals_format="international"` | Normalizes colloquial terms (e.g. *"momo kheyechi 50 takar"*, *"rina di ke dhar"*) into standard transaction records. |
| **Reasoning & NER** | `sarvam-105b` | 128K context window, prompt caching enabled | Performs zero-shot entity extraction for 8 transaction types, calculating profit/loss and classification confidence. |
| **Dialogue & Chat** | `sarvam-105b-conversations` | Dialogue-tuned conversational model | Engages in direct, natural Bengali chit-chat for non-financial messages with zero ledger database impact. |
| **Document Intelligence** | `Parse` | `https://api.sarvam.ai/doc-ai/v1/job/digitise`, multi-part OCR | Digitizes uploaded receipts, bills, and SHG bank passbooks into structured markdown/JSON tables. |
| **Visual Understanding** | `Vision` | Multi-modal image analysis | Analyzes product photos for automated inventory cataloging and social media marketing posters. |
| **Text-to-Speech (TTS)** | *Disabled* | N/A | TTS generation completely excluded per product requirements. |

### 13.3 End-to-End Application & Decision Flow

![AI-SATHI Application Flow Diagram](assets/app_flow_diagram.svg)


```python
from sarvamai import SarvamAI

client = SarvamAI(api_subscription_key=SARVAM_API_KEY)

# 1. Create a document intelligence job
job = client.document_intelligence.create_job(
    language="bn-IN", output_format="markdown"
)

# 2. Upload document (receipt / invoice / passbook)
job.upload_file("document.pdf")

# 3. Start processing
job.start()

# 4. Wait for completion
status = job.wait_until_complete()

# 5. Extract structured metrics & tables
metrics = job.get_page_metrics()
job.download_output("./output.zip")
```

### 13.4 Strict Conversational Separation & Confirmation Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Rural Entrepreneur
    participant Middleman as Sarvam Middleman (Mayura / 105B)
    participant StateGraph as LangGraph Orchestrator
    participant DB as PostgreSQL Database

    User->>Middleman: "নমস্কার! কেমন আছেন আপনি?" (General Greeting)
    Middleman->>StateGraph: Classifies intent as UNKNOWN
    StateGraph->>Middleman: Routes to sarvam-105b-conversations
    Middleman-->>User: "নমস্কার দি! আমি খুব ভালো আছি... কি সাহায্য করতে পারি?"
    Note over DB: Database untouched (0 records)

    User->>Middleman: "momo kheyechi 50 takar" (Expense Voice/Text)
    Middleman->>StateGraph: Classifies intent as LEDGER (EXPENSE, ₹50, Food)
    StateGraph-->>User: "আমি আপনার হিসাবটি গুছিয়ে নিয়েছি। আপনি কি নিশ্চিত করতে চান যে:\nমোমো-এর জন্য ₹৫০ খরচ? (হ্যাঁ/না)"
    
    alt User Confirms ('হ্যাঁ' / 'ha' / 'thik ache')
        User->>StateGraph: "ha"
        StateGraph->>DB: INSERT INTO ledger_entries (EXPENSE, 50.0, 'মোমো')
        DB-->>StateGraph: Committed
        StateGraph-->>User: "দারুণ! আপনার হিসাবটি সফলভাবে সংরক্ষণ করা হয়েছে।"
    else User Cancels ('না' / 'na' / 'cancel')
        User->>StateGraph: "na"
        StateGraph-->>User: "ঠিক আছে, এই হিসাবটি বাদ দেওয়া হলো। নতুন কোনো হিসাব থাকলে বলুন বা লিখুন।"
        Note over DB: Database untouched (Pending entry discarded)
    end
```

### 13.5 PostgreSQL Database Migration & Resiliency
- Migrated from local SQLite to production **PostgreSQL 16** with **pgvector** (`ai-sathi-postgres-1`).
- Connection pooling resiliently configured with `pool_pre_ping=True` and `pool_recycle=300` in `backend/shared/db/session.py`.
- Schema includes automatic migrations for user verification status, plan tiers, and expanded multi-turn extraction metadata.

### 13.6 Web Platform, Authentication & Chat State
- **User Authentication**: Gateway routes provide user registration and login with PBKDF2 password hashing, issuing standard JWT tokens with unified secret resolution.
- **Voice Chat Routes**: Dedicated `POST /api/v1/voice` and `POST /api/v1/voice/chat` endpoints accept multipart audio uploads directly from browser recording interfaces.
- **Browser State**: The React web interface persists ongoing chat turns in browser `localStorage`, preventing data loss on accidental reloads, with a dedicated chat reset control.
- **Phone Number Normalization**: User lookup and onboarding flows match Indian phone variations (`+91`, 10-digit formats) to avoid duplicate user accounts.


