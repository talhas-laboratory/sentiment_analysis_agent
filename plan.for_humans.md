Here’s a build plan written the way a detail-obsessed agent builder would specify it—contracts first, failure modes explicit, and a clean path from P0 vertical slice to production.

# North-star and scope

Deliver a production agent that ingests public online chatter, produces bias-aware, evidence-linked sentiment insights, and outputs action recommendations bounded by confidence and effect size. No closed/private communities. Privacy by design.

# System architecture (components)

1. API/Orchestrator service (FastAPI)

   * Plan step (LLM) → tool calls → enrichment → interpretation step (LLM) → JSON output.
   * Strict validators between every stage.
2. Collectors (four tool adapters)

   * reddit\_forums, social\_listening, reviews, hashtags.
   * Each behind a capability interface with identical I/O schema.
3. Stream & batch

   * Streaming (Kafka/Redpanda) for alerts (<2 min lag).
   * Batch (Celery + Redis) for hourly dashboards and nightly backfills.
4. Enrichment workers

   * Language detect, spam/toxicity, bot score, dedup (MinHash + ANN), NER/entity link, aspect extraction, sentiment/emotion, embeddings.
5. Storage

   * Postgres (Timescale) for metrics/time series.
   * Postgres for metadata + joins; pgvector for small/mid scale vectors.
   * FAISS/HNSW sidecar for large-scale/low-latency ANN.
   * Object store for raw JSON blobs.
6. Observability

   * Structured logs, OpenTelemetry traces, Prometheus metrics, alerting.
7. Governance

   * JSON Schema contracts, retention windows, DSAR deletes, ToS registry.
8. Analyst UI

   * Evidence drilldown, uncertainty bands, coverage status, triage queue, annotation tool.

# Canonical contracts (schemas)

All inputs/outputs must validate before proceeding.

common\_item.json (ingest unit; abbreviated)

```
{
  "type": "object",
  "required": ["id","url","timestamp","source","text","lang","engagement","author","channel"],
  "properties": {
    "id": {"type":"string"},
    "url": {"type":"string", "format":"uri"},
    "timestamp": {"type":"string", "format":"date-time"},
    "source": {"type":"string","enum":["reddit","forum","social","review","hashtag"]},
    "text": {"type":"string","minLength":3},
    "lang": {"type":"string","pattern":"^[a-z]{2}(-[A-Z]{2})?$"},
    "engagement": {"type":"object","properties":{"likes":{"type":"number"},"comments":{"type":"number"},"shares":{"type":"number"}}},
    "author": {"type":"object","properties":{"handle":{"type":"string"},"is_org":{"type":"boolean"},"bot_score":{"type":"number","minimum":0,"maximum":1}}},
    "channel": {"type":"object","properties":{"name":{"type":"string"}}},
    "meta": {"type":"object"}
  }
}
```

plan.json (LLM plan output)

```
{
  "type":"object",
  "required":["scope","sampling_plan","quality_gates","analysis_plan"],
  "properties":{
    "scope":{"type":"object","required":["question","window","entities","locales"]},
    "sampling_plan":{"type":"object","required":["sources","keywords","caps","freshness_hours"]},
    "quality_gates":{"type":"object","required":["lang_allow","min_sample_per_source","toxicity_max","bot_max"]},
    "analysis_plan":{"type":"object","required":["models","weighting","baseline_window"]}
  }
}
```

findings.json (LLM interpretation output)

```
{
  "type":"object",
  "required":["metrics","top_aspects","anomalies","gaps","actions","confidence"],
  "properties":{
    "metrics":{"type":"object"},
    "top_aspects":{"type":"array","items":{"type":"object","required":["aspect","polarity","n","evidence"]}},
    "anomalies":{"type":"array","items":{"type":"object","required":["type","ts","explanation"],"properties":{"type":{"enum":["spike","sustained_drift","sentiment_flip","new_topic"]}}}},
    "gaps":{"type":"array"},
    "actions":{"type":"array","items":{"type":"object","required":["issue","evidence_strength","impact","recommendation","owner","deadline"],"properties":{"impact":{"enum":["H","M","L"]}}}},
    "confidence":{"type":"number","minimum":0,"maximum":1}
  }
}
```

Validator policy

* Validate with jsonschema/pydantic.
* On failure: auto-retry the LLM with corrective error message; max 2 retries; then fail closed with explicit error object and no side effects.

# Data flows and SLOs

Streaming path (alerts)

* Tool adapters publish raw items → enrichment-lite (lang, spam, quick sentiment) → rolling deltas → change-point detector → if anomaly and confidence ≥ threshold → alert event.
* SLO: end-to-end p95 < 120s; error budget 1% per day.

Batch path (dashboards)

* Hourly Celery jobs per source: collect → full enrichment → aggregate → write metrics and materialized views.
* Nightly: backfills, dedup compaction, ANN index refresh, drift/eval reports.

# Tool adapters (per adapter, identical guarantees)

Inputs: keywords\[], handles/hashtags\[], time\_window, caps, locales.
Outputs: common schema, plus limits: {rate\_limit\_hit, partial, retries\_exhausted, notes}.

Operational rules

* Respect ToS/robots; licensed APIs preferred; if API unavailable, degrade: return partial with notes and set coverage flag.
* Exponential backoff, jitter, circuit breakers (open after 5 consecutive failures; half-open probe every 5 minutes).
* Idempotency keys per fetch window; dedupe on id/text\_hash.
* SLA hints: freshness target ≤ 60 minutes; min\_sample\_per\_source per hour.

# Enrichment pipeline (modules and order)

1. language\_detect → route or drop non-target.
2. hygiene filters → remove URLs only, short noise; mark quoted retweets/reposts.
3. spam/toxicity classifier → drop over threshold; retain score for transparency.
4. bot likelihood → simple heuristics + classifier; tag, not auto-drop; use in weighting.
5. dedup/near-dup

   * Step 1: MinHash/LSH prefilter within time buckets.
   * Step 2: embedding similarity; merge engagement across near-dups; keep earliest URL.
6. NER/entity linking → brand, competitors, products, features; link to canonical IDs.
7. aspect extraction

   * Constrained LLM or supervised span model; must return text spans (start,end) and labels; reject if span missing.
8. sentiment/emotion

   * Local transformer classifiers; per-item polarity ∈ \[−1,1]; emotion multi-label.
9. embeddings

   * Sentence embeddings for topic clustering and search; cache by text\_hash.
10. topic clustering

* HDBSCAN or K-means per window; label clusters by top terms.

11. scoring/weighting

* score = base\_weight(source) \* recency\_decay \* engagement\_clip \* (1−bot\_score) \* language\_quality.
* base\_weight defaults: reviews 1.0, reddit/forums 0.9, public social 0.8, hashtag comments 0.7 (configurable).

12. uncertainty estimation

* Bootstrap CI for means/deltas; widen if strata imbalance > threshold.

# Bias modeling and uncertainty

Stratification

* By platform, locale/language, content type (post vs comment), creator cohort (org vs individual), verified purchase for reviews.

Weights

* Maintain target mix per market; compute raking weights (iterative proportional fitting) towards target strata distribution; cap any weight at 3× to avoid instability.

Reporting

* Every chart shows: n, coverage by source, effective sample size (Neff), CI band, and bias note if any stratum > 40%.

# Analytics layer

Aggregations

* Overall sentiment mean/CI, counts, by source/aspect/locale/time.
* Aspect table: aspect, mean polarity, n, top emotions, drift vs baseline.

Change-point and anomalies

* Online detector for alerts (Bayesian online change-point or EWMA); batch confirmation with ruptures-style segmentation.
* Attribution

  * Shapley-like contribution by source/aspect/locale to delta.
  * Top evidence URLs with spans.

Action engine

* Map each negative aspect above effect size threshold to an action catalog entry: playbook\_id, owner role, effort estimate, expected impact tier.
* Only emit actions when evidence\_strength ≥ threshold and Neff ≥ minimum; else emit “monitor only”.

# Orchestrator LLM steps (prompts + self-checks)

Plan prompt (system)

* You are a planning agent. Output must validate plan.json. You must: define scope, sampling caps, quality gates, analysis plan. Bound choices to config ranges. No prose.

Plan self-check

* LLM must restate expected sample counts per source and confirm all required keys; validator rejects on mismatch.

Interpret prompt (system)

* You are an insights agent. Input is normalized enriched items + aggregates. Compute metrics, top\_aspects, anomalies, gaps, actions, confidence. Output must validate findings.json. Use only evidence in input; include at least 2 evidence URLs per major claim.

Interpret self-check

* LLM must confirm confidence in \[0,1], list of required keys present, action count ≤ 6, anomaly types from enum.

Retry policy

* On schema error: one corrective retry with explicit error list; then one last retry with minimal configuration; otherwise return a structured failure object and mark job degraded.

# Storage design (Postgres + vector + object)

Tables (abridged)

* raw\_items(id pk, source, url, ts, lang, author\_handle, channel, text\_hash, blob\_url, ingest\_ts)
* enriched\_items(id fk, sentiment, emotion\[], aspects jsonb\[{label,span\_start,span\_end}], entities jsonb, bot\_score, dedup\_master\_id, vector)
* metrics\_daily(date, source, locale, aspect, sentiment\_mean, ci\_low, ci\_high, n, neff)
* anomalies(id, ts, type, locale, delta, explanation, evidence\_urls\[])
* actions(id, created\_ts, issue, impact, recommendation, owner, deadline, evidence\_urls\[], confidence)
* strata\_weights(date, locale, platform, weight)

Indexes

* ts btree; GIN on jsonb aspects/entities; HNSW/IVF on vectors (pgvector v≥0.7) for ≤5M rows; FAISS/HNSW service for >5M or strict latency.

Object store

* Save the exact collector payloads and enrichment outputs; write content-addressed (SHA256).

Retention & compliance

* Raw text: 30 days default; aggregates/evidence spans retained; PII redaction at ingest; DSAR delete by author\_handle hash; ToS registry per source with version history.

# Observability and SLOs

Metrics (Prometheus)

* ingestion\_lag\_seconds{source}, coverage\_ratio{source}, validator\_failures\_total, schema\_retry\_total, alerts\_emitted\_total, neff\_by\_stratum, cost\_per\_1k\_items, drift\_score.

Logging

* JSON structured; include correlation\_id across services; never log raw text beyond first 120 chars and hashes.

Tracing

* OpenTelemetry spans for plan → collect → enrich → interpret → persist; tag retries and partials.

SLOs

* Streaming alerts p95 < 120s.
* Batch dashboard refresh p95 < 15 min.
* Validator pass rate ≥ 99%.
* Coverage per configured source ≥ 80% of target, else red banner and gap emitted.

# Human-in-the-loop (HITL)

Triage queue

* Items that are high-impact but low-confidence, sarcasm-likely, or anomaly seeds.
* SLA for analyst review: 4 business hours; outcomes feed active learning.

Annotation UI

* Quick labels: sentiment, aspect span, sarcasm flag, bot flag.
* Measure inter-annotator agreement; target ≥ 0.75; reconcile disagreements weekly.

Governance

* Every action requires an owner and deadline; unresolved actions auto-escalate.

# Testing strategy

Contract tests

* For every adapter and LLM output, run jsonschema validation; fuzz malformed payloads.

Data quality tests

* Great Expectations or equivalent: nulls, bounds, duplicate rates, language distributions.

Model eval harness

* Labeled sets per domain; track macro-F1 (sentiment), span-F1 (aspects), sarcasm AUC; monthly drift alarms.

End-to-end tests

* Synthetic fixtures for each source; run plan→collect→enrich→interpret; assert stable JSON outputs and deterministic metrics within tolerance.

Chaos and failure drills

* Kill a source for 6 hours; verify graceful degradation and coverage gap surfaced.
* Force rate-limit responses; ensure backoff and partials recorded.

Security tests

* PII redaction unit tests; DSAR delete e2e; access controls on evidence blobs.

# Delivery plan (vertical slices with acceptance)

P0 (2–3 weeks) vertical slice

* One market, one language, two sources (reddit + reviews).
* Minimal enrichment: lang, dedup, sentiment, aspects; basic weighting; hourly batch only.
* Validator + retries; dashboards with coverage and CI; action catalog with 3 playbooks.

Acceptance: dashboards never 500 on adapter failure; outputs always schema-valid; charts show CI and coverage; at least one change-point alert fired on seeded fixture.

P1 (3–5 weeks) production core

* Add social + hashtags adapters; streaming alerts; change-point detection + attribution; uncertainty bands; HITL triage; annotation UI; monthly eval report; FAISS sidecar if items > 5M.

Acceptance: streaming p95 < 120s; inter-annotator agreement ≥ 0.75; ANN recall ≥ 0.9 on dedup benchmark; coverage per source ≥ 80% target.

P2 (3–4 weeks) resilience and compliance

* DSAR pipeline, retention enforcement, ToS registry, backfills, adapter hot-swap, disaster drills, status page with coverage %, cost dashboard, drift mitigation loop.

Acceptance: DSAR request completed < 72h; backfill rebuilds a week of metrics without gaps; chaos drills pass; cost per 1k items reported with ±10% accuracy.

# Cost controls

* Local classifiers for sentiment/emotion/toxicity; LLM used only for aspect spans and final interpretation on aggregated summaries (not per-item).
* Sampling caps per source per hour; prioritize high-engagement/uncertain items for expensive steps.
* Embed/cache by text\_hash; reuse across runs.

# Runbooks (failure modes)

* Source API outage: circuit breaker opens → partial results + red coverage banner; status page updated; backfill job queued when recovered.
* Schema drift from adapter: adapter health goes red; block downstream with explicit error; roll back to previous adapter image.
* ANN index corruption: switch to pgvector filtered search; rebuild FAISS in background.
* LLM vendor outage: switch to local small model for interpretation with reduced feature set; degrade gracefully and mark confidence low.

# Minimal function surface (pseudocode)

```
def run_insight_job(question, window, entities, locales):
    plan = llm_plan(question, window, entities, locales)        # validates plan.json
    batches = fetch_all(plan)                                    # adapters → common schema
    enriched = enrich_pipeline(batches)                          # modules listed above
    findings = llm_interpret(enriched, plan)                     # validates findings.json
    persist_all(batches, enriched, findings)
    maybe_emit_alerts(findings)
    return findings
```

# Action catalog structure (governed, not prose)

* playbook\_id: SLA\_comms\_update
* trigger: aspect="shipping", effect\_size <= −0.3, Neff≥200, confidence≥0.7
* steps: draft SLA update → publish → pin in support portal → respond to top N threads (links included)
* owner\_role: CX lead
* expected\_impact: M
* cooldown: 7 days before re-trigger

This is the build plan. If you want, I can generate the starter repo layout (FastAPI services, adapter skeletons, jsonschema files, pydantic models, Dockerfiles, and CI with contract tests) so you can start coding immediately.
