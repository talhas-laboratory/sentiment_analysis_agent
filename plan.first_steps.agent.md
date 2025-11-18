# Sentiment Analysis Agent — **Research Mode (Zero-Cost, Modular, Swappable)**

> Build-spec optimized for coding agents (Codex / Claude Code).  
> Goal: Implement a minimal-but-correct, fully modular system using **free Google AI Labs API key** for all “thinking”, no paid infra, and pluggable providers for every component (LLM, sources, embeddings, sentiment, storage).  
> Constraint: Zero cost to run locally. Only public/free endpoints or **local fixtures**. No scraping of closed/paid APIs. Everything must be swappable via provider interfaces + config.

---

## 0. Operating Modes

- `RESEARCH_MODE=true` (default here)
  - Offline-first with **local fixtures** (JSONL/CSV) to simulate sources.
  - LLM calls go to **Google AI Labs free key** for planning + interpretation + (optionally) aspect spans.
  - All other NLP (sentiment/toxicity/embeddings) defaults to **local, free, CPU** implementations.
  - Storage defaults to **SQLite** + **JSONL blobs** (no cloud cost).
  - No streaming infra. Batch-only, synchronous.

- `RESEARCH_MODE=false` (future)
  - Enable real connectors (e.g., Brandwatch/Talkwalker, Reddit API), Postgres/pgvector/FAISS, Kafka, etc.

---

## 1. Repository Layout (files the agent must create)

```

/agent/
main.py
pyproject.toml
requirements.txt

/config/
app.yaml                      # feature flags + provider selection
source\_fixtures.yaml          # paths to local datasets for each source
source\_weights.yaml
bias\_targets.yaml
action\_catalog.json

/schemas/
common\_item.json
plan.json
findings.json

/providers/                     # ALL swappable interfaces + concrete impls
**init**.py

```
llm/
  base.py                     # LLMProvider interface
  google_free.py              # Google AI Labs free-key impl (plan + interpret)
  noop_local.py               # local fallback (rule-based JSON)

sources/
  base.py                     # SourceProvider interface
  reddit_local.py             # reads local fixtures for reddit/forums
  reviews_local.py            # reads local fixtures for reviews
  social_local.py             # reads local fixtures for social posts
  hashtags_local.py           # reads local fixtures for hashtag streams
  # (future) reddit_api.py, talkwalker_api.py, etc.

nlp/
  sentiment/
    base.py                   # SentimentProvider interface
    lexicon_vader.py          # VADER/lexicon or rule-based sentiment
  aspect/
    base.py                   # AspectProvider interface
    llm_constrained.py        # uses LLM (google_free) with span constraints
    regex_rules.py            # simple rule-based aspects (fallback)
  embedding/
    base.py                   # EmbeddingProvider interface
    sentence_tfm_local.py     # sentence-transformers CPU local (optional)
    dummy_hash.py             # fast hash-based embedding (zero deps)
  toxicity/
    base.py
    rule_fast.py              # simple heuristics (no model)

storage/
  base.py                     # StorageProvider interface
  sqlite_local.py             # SQLite tables + JSONL blobs
  jsonl_only.py               # pure files (no DB)
```

/orchestrator/
planner.py                    # uses LLMProvider to output plan.json
interpreter.py                # uses LLMProvider to output findings.json
validate.py                   # jsonschema validators + corrective retries
pipeline.py                   # plan → fetch → enrich → interpret → persist

/enrichment/
language\_detect.py
spam\_toxicity.py
bot\_heuristics.py
dedup.py                      # hash/minhash dedup (no FAISS)
ner\_link.py                   # optional: regex/entity rules
aspects.py
sentiment.py
embeddings.py
topic\_cluster.py              # KMeans/HDBSCAN optional; fallback to keyword bins

/api/
http\_app.py                   # FastAPI minimal endpoints (optional in research)

/ui/
README.md                     # placeholder for future annotation UI

/tests/
test\_contracts.py
test\_pipeline\_research.py
fixtures/                     # local JSONL/CSV sample data per source
reddit.jsonl
reviews.jsonl
social.jsonl
hashtags.jsonl

````

---

## 2. Provider Contracts (interfaces the agent must implement)

### `providers/llm/base.py`
```python
from typing import Dict

class LLMProvider:
    def plan(self, question: str, window: Dict, entities: list[str], locales: list[str]) -> Dict: ...
    def interpret(self, enriched_payload: Dict, plan: Dict) -> Dict: ...
````

### `providers/sources/base.py`

```python
from typing import Dict, List

class SourceProvider:
    NAME: str  # "reddit" | "forum" | "social" | "review" | "hashtag"
    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        """
        Returns:
        {
          "source": NAME,
          "query": "...",
          "time_window": {"from":"...","to":"..."},
          "items": [common_item, ...],
          "limits": {"partial": bool, "notes": str}
        }
        """
```

### `providers/nlp/sentiment/base.py`

```python
class SentimentProvider:
    def score(self, text: str, lang: str) -> float:  # [-1.0, 1.0]
        ...
```

### `providers/nlp/aspect/base.py`

```python
from typing import List, Dict

class AspectProvider:
    def extract(self, text: str, lang: str) -> List[Dict]:
        """
        Returns spans: [{"label":"shipping","span_start":int,"span_end":int}]
        """
        ...
```

### `providers/nlp/embedding/base.py`

```python
from typing import List
import numpy as np

class EmbeddingProvider:
    def embed(self, texts: List[str]) -> "np.ndarray": ...
```

### `providers/nlp/toxicity/base.py`

```python
class ToxicityProvider:
    def score(self, text: str, lang: str) -> float:  # [0.0, 1.0]
        ...
```

### `providers/storage/base.py`

```python
from typing import Dict, List

class StorageProvider:
    def save_raw(self, batch: Dict) -> None: ...
    def save_enriched(self, items: List[Dict]) -> None: ...
    def save_findings(self, findings: Dict) -> None: ...
```

> All business logic must **only** depend on these interfaces. Provider implementations are swappable via config.

---

## 3. Config (single switchboard)

### `config/app.yaml`

```yaml
research_mode: true

providers:
  llm: google_free         # options: google_free | noop_local
  storage: sqlite_local    # options: sqlite_local | jsonl_only
  sentiment: lexicon_vader # options: lexicon_vader
  aspect: llm_constrained  # options: llm_constrained | regex_rules
  embedding: dummy_hash    # options: dummy_hash | sentence_tfm_local
  toxicity: rule_fast      # options: rule_fast

sources:
  enabled: ["reddit","review","social","hashtag"]  # order matters for sampling
  caps:
    per_source: { reddit: 200, review: 200, social: 200, hashtag: 200 }
    overall: 400
  locales: ["en-US","de-DE"]
  freshness_hours: 72

bias:
  platform_mix_targets: { reddit: 0.25, review: 0.25, social: 0.25, hashtag: 0.25 }
  max_weight_cap: 3.0
  stratum_dominance_threshold: 0.4

quality_gates:
  lang_allow: ["en","de"]
  min_sample_per_source: { reddit: 30, review: 30, social: 30, hashtag: 30 }
  toxicity_max: 0.9
  bot_max: 0.9

weights:
  by_source: { reddit: 0.9, forum: 0.9, social: 0.8, review: 1.0, hashtag: 0.7 }
  recency_decay: 0.8

llm:
  provider_env: GOOGLE_LABS_API_KEY
  plan_model: "free-tier"
  interpret_model: "free-tier"
  max_tokens_out: 1024
  schema_max_retries: 1

storage:
  sqlite_path: "./agent.db"
  blobs_dir: "./blobs"

fixtures:
  reddit: "./tests/fixtures/reddit.jsonl"
  review: "./tests/fixtures/reviews.jsonl"
  social: "./tests/fixtures/social.jsonl"
  hashtag: "./tests/fixtures/hashtags.jsonl"
```

---

## 4. JSON Schemas (contract validation)

Place exactly these files:

### `schemas/common_item.json`

```json
{
  "$id": "common_item.json",
  "type": "object",
  "required": ["id","url","timestamp","source","text","lang","engagement","author","channel"],
  "properties": {
    "id": {"type":"string"},
    "url": {"type":"string","format":"uri"},
    "timestamp": {"type":"string","format":"date-time"},
    "source": {"type":"string","enum":["reddit","forum","social","review","hashtag"]},
    "text": {"type":"string","minLength":3},
    "lang": {"type":"string","pattern":"^[a-z]{2}(-[A-Z]{2})?$"},
    "engagement": {
      "type":"object",
      "required":["likes","comments","shares"],
      "properties": {
        "likes":{"type":"integer","minimum":0},
        "comments":{"type":"integer","minimum":0},
        "shares":{"type":"integer","minimum":0}
      }
    },
    "author": {
      "type":"object",
      "required":["handle","is_org","bot_score"],
      "properties": {
        "handle":{"type":"string"},
        "is_org":{"type":"boolean"},
        "bot_score":{"type":"number","minimum":0,"maximum":1}
      }
    },
    "channel": {
      "type":"object",
      "required":["name"],
      "properties": {"name":{"type":"string"}}
    },
    "meta": {"type":"object"}
  }
}
```

### `schemas/plan.json`

```json
{
  "$id": "plan.json",
  "type":"object",
  "required":["scope","sampling_plan","quality_gates","analysis_plan"],
  "properties":{
    "scope":{
      "type":"object",
      "required":["question","window","entities","locales"],
      "properties":{
        "question":{"type":"string"},
        "window":{"type":"object","required":["from","to"],"properties":{
          "from":{"type":"string","format":"date-time"},
          "to":{"type":"string","format":"date-time"}}},
        "entities":{"type":"array","items":{"type":"string"}},
        "locales":{"type":"array","items":{"type":"string"}}
      }
    },
    "sampling_plan":{
      "type":"object",
      "required":["sources","keywords","caps","freshness_hours"],
      "properties":{
        "sources":{"type":"array","items":{"type":"string","enum":["reddit","forum","social","review","hashtag"]}},
        "keywords":{"type":"array","items":{"type":"string"}},
        "caps":{"type":"object","required":["per_source","overall"],
          "properties":{
            "per_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"integer","minimum":1}}},
            "overall":{"type":"integer","minimum":1}
          }},
        "freshness_hours":{"type":"integer","minimum":1}
      }
    },
    "quality_gates":{
      "type":"object","required":["lang_allow","min_sample_per_source","toxicity_max","bot_max"],
      "properties":{
        "lang_allow":{"type":"array","items":{"type":"string"}},
        "min_sample_per_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"integer","minimum":1}}},
        "toxicity_max":{"type":"number","minimum":0,"maximum":1},
        "bot_max":{"type":"number","minimum":0,"maximum":1}
      }
    },
    "analysis_plan":{
      "type":"object","required":["models","weighting","baseline_window"],
      "properties":{
        "models":{"type":"array","items":{"type":"string","enum":["sentiment","emotion","aspect_extraction","topic_clustering"]}},
        "weighting":{"type":"object","required":["by_source","recency_decay"],"properties":{
          "by_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"number","minimum":0}}},
          "recency_decay":{"type":"number","minimum":0,"maximum":1}
        }},
        "baseline_window":{"type":"object","required":["from","to"],"properties":{
          "from":{"type":"string","format":"date-time"},
          "to":{"type":"string","format":"date-time"}
        }}
      }
    }
  }
}
```

### `schemas/findings.json`

```json
{
  "$id":"findings.json",
  "type":"object",
  "required":["metrics","top_aspects","anomalies","gaps","actions","confidence"],
  "properties":{
    "metrics":{"type":"object"},
    "top_aspects":{"type":"array","items":{
      "type":"object","required":["aspect","polarity","n","evidence"],
      "properties":{
        "aspect":{"type":"string"},
        "polarity":{"type":"number","minimum":-1,"maximum":1},
        "n":{"type":"integer","minimum":1},
        "evidence":{"type":"array","items":{"type":"object","required":["url","span_text"]}}
      }}},
    "anomalies":{"type":"array","items":{
      "type":"object","required":["type","ts","explanation"],
      "properties":{"type":{"type":"string","enum":["spike","sustained_drift","sentiment_flip","new_topic"]},
                    "ts":{"type":"string","format":"date-time"},
                    "explanation":{"type":"string"}}}},
    "gaps":{"type":"array","items":{"type":"object","required":["source","issue"]}},
    "actions":{"type":"array","items":{
      "type":"object","required":["issue","evidence_strength","impact","recommendation","owner","deadline"],
      "properties":{"impact":{"type":"string","enum":["H","M","L"]}}}},
    "confidence":{"type":"number","minimum":0,"maximum":1}
  }
}
```

---

## 5. Prompts (for the free-key LLM)

### Planner (system)

```
You are a planning agent. Output MUST validate plan.json.
Inputs: {question, window, entities, locales} and config caps/weights.
Fill:
- scope.question/window/entities/locales
- sampling_plan.sources ⊆ enabled sources from config
- sampling_plan.keywords (derive from {question, entities})
- sampling_plan.caps from config
- sampling_plan.freshness_hours from config
- quality_gates from config
- analysis_plan.models = ["sentiment","aspect_extraction"]
- analysis_plan.weighting.by_source = config
- analysis_plan.recency_decay = config
- analysis_plan.baseline_window = window or derived
Return JSON only, no commentary.
```

### Interpreter (system)

```
You are an insights agent. Output MUST validate findings.json.
Inputs: {enriched_items (already scored, aspects, weights), aggregates, plan}.
Compute:
- metrics overall/by_source/by_aspect; include CI as numbers inside metrics
- top_aspects with >=2 evidence URLs and span_text
- anomalies from ["spike","sustained_drift","sentiment_flip","new_topic"] else empty
- gaps when sample below min_sample_per_source or missing source
- actions only when effect size negative and evidence_strength high
- confidence in [0,1] based on coverage, Neff, CI width
Return JSON only.
```

> Validation: orchestrator must run jsonschema; if invalid, retry once with validation errors injected; else fail closed with explicit `gaps` and low `confidence`.

---

## 6. Enrichment Pipeline (minimal, zero-cost)

Order (hard requirement):

1. `language_detect` → allowlist filter
2. `spam_toxicity` → `toxicity.score` (rule\_fast), drop if > `toxicity_max`
3. `bot_heuristics` → simple nickname/duplicate/time heuristics → `bot_score` (do not drop; used in weights)
4. `dedup` → text hash/minhash; keep first; sum engagement
5. `aspects` → **AspectProvider** (LLM constrained if selected; else regex\_rules)
6. `sentiment` → **SentimentProvider** (lexicon\_vader); polarity ∈ \[-1,1]
7. `embeddings` → **EmbeddingProvider** (dummy\_hash default)
8. `topic_cluster` → optional; default to keyword bins if no sklearn available
9. compute **weights**: `w_source * recency_decay * engagement_clip * (1 - bot_score)`
10. compute simple **CI** via bootstrap on polarity (n=1000, CPU)

All steps must return enriched items shaped like:

```python
{
  "id": "...",
  "source": "...",
  "url": "...",
  "ts": "...",
  "text": "...",
  "lang": "en",
  "engagement": {...},
  "author": {...},
  "channel": {...},
  "toxicity": 0.12,
  "bot_score": 0.08,
  "aspects": [{"label":"shipping","span_start":12,"span_end":38}],
  "sentiment": -0.31,
  "vector": [optional list or null],
  "weight": 0.72
}
```

---

## 7. Orchestrator Flow

### `orchestrator/pipeline.py`

```python
def run(question: str, entities: list[str], locales: list[str], window: dict) -> dict:
    plan = planner.plan(question, window, entities, locales)
    validate.plan(plan)  # jsonschema; on error → corrective retry once → else fail low-confidence

    src_cfg = app_cfg["sources"]
    batches = []
    for src_name in plan["sampling_plan"]["sources"]:
        prov = source_registry[src_name]
        cap = plan["sampling_plan"]["caps"]["per_source"].get(src_name, 50)
        batch = prov.fetch(plan["sampling_plan"]["keywords"], window, cap, locales)
        # validate all batch["items"] against common_item.json; on fail: mark partial + record gap
        batches.append(batch)

    # flatten items
    items = [it for b in batches for it in b["items"]]

    # enrichment (in order)
    items = lang_detect(items, allow=app_cfg["quality_gates"]["lang_allow"])
    items = spam_toxicity(items, max_tox=app_cfg["quality_gates"]["toxicity_max"])
    items = bot_heuristics(items)
    items = dedup(items)
    items = aspects(items)      # via AspectProvider
    items = sentiment(items)    # via SentimentProvider
    items = embeddings(items)   # via EmbeddingProvider
    items, aggregates = topic_cluster(items)  # may return simple bins if disabled
    items = apply_weights(items, app_cfg["weights"])

    enriched_payload = {"items": items, "aggregates": aggregates}

    findings = interpreter.interpret(enriched_payload, plan)
    validate.findings(findings)  # jsonschema; retry once if invalid; else degrade

    storage.save_raw({"batches": batches})
    storage.save_enriched(items)
    storage.save_findings(findings)

    return findings
```

---

## 8. Zero-Cost Source Providers (local fixtures)

### `providers/sources/reddit_local.py`

* Reads `config.fixtures.reddit` JSONL (`common_item`-like records).
* Filters by keywords/time window/locales in-memory.
* Caps to requested `cap`.
* Returns `"limits":{"partial": false, "notes": "local fixture"}`.

Repeat same pattern for:

* `reviews_local.py`
* `social_local.py`
* `hashtags_local.py`

> Swapping to paid/real APIs later: implement new class extending `SourceProvider`; keep same output schema.

---

## 9. Google Free-Key LLM Provider

### `providers/llm/google_free.py`

* Implements `LLMProvider.plan` and `LLMProvider.interpret`.
* Sends **small** prompts (aggregates/evidence only; never raw full text).
* Enforce:

  * max tokens out from config
  * single corrective retry on schema invalid
  * redact secrets/PII before send

### `providers/llm/noop_local.py`

* Deterministic fallback:

  * `plan`: read config → emit a minimal valid plan
  * `interpret`: compute metrics from enriched payload; actions empty; confidence low

---

## 10. Minimal Storage (zero cost)

### `providers/storage/sqlite_local.py`

* SQLite for:

  * `raw_batches` (id, ts, source, count, blob\_path)
  * `enriched_items` (id, ts, source, sentiment, aspects json, weight)
  * `findings` (id, ts, json)
* blobs dir stores full JSON dumps for audit.

### `providers/storage/jsonl_only.py`

* Append-only JSONL files in `/blobs`:

  * `raw_YYYYMMDD.jsonl`, `enriched_YYYYMMDD.jsonl`, `findings_YYYYMMDD.jsonl`

---

## 11. Action Engine (research simple)

* Read `config/action_catalog.json`.
* For each aspect with negative effect size (compare to baseline avg if provided):

  * compute `evidence_strength` = min(1, Neff\_norm \* |polarity|).
  * if thresholds met → emit single recommendation string from catalog.
* Owner = role in catalog; deadline = now + 7 days (string).

---

## 12. Bias & Uncertainty (lightweight)

* Weight strata by `weights.by_source`; optionally apply simple raking vs `bias.platform_mix_targets`.
* Effective sample size:

  ```
  Neff = (sum(w))^2 / sum(w^2)
  ```
* Bootstrap CI:

  * resample item-level polarity with weights (n=1000), take 2.5/97.5 percentiles.

---

## 13. Validation & Retry

### `orchestrator/validate.py`

* Load `jsonschema` for plan/findings/common\_item.
* `validate_or_retry(make_call, schema, corrective_prompt_builder)`:

  * call once → if invalid: build corrective error list → call once more → else return `{ "gaps":[{"issue":"schema_invalid"}], "confidence":0.2 }`.

Corrective prompts include exact error list and the “return JSON only” constraint.

---

## 14. Minimal API (optional)

### `api/http_app.py`

* `POST /v1/insights/run` → body `{question, entities, locales, window:{from,to}}` → returns `findings.json`.
* Do not expose any keys or secrets. For local only.

---

## 15. Tests (must pass locally)

* `test_contracts.py`:

  * Validate fixture items conform to `common_item.json`.
  * Validate that planner/interpreter outputs conform to schemas (with `noop_local` and with `google_free` mocked).

* `test_pipeline_research.py`:

  * Run `pipeline.run` on sample question & window; assert:

    * findings has `metrics/top_aspects/gaps/actions/confidence`
    * when caps small, gaps show for low-sample sources
    * confidence within \[0,1]

Fixtures required (create small realistic samples).

---

## 16. Requirements (CPU-only, zero cost)

`requirements.txt`

```
fastapi
uvicorn[standard]
pydantic>=2
jsonschema
orjson
numpy
pandas
scikit-learn
nltk
langdetect
tenacity
sqlalchemy
```

> No GPU libs mandatory. Embedding provider defaults to `dummy_hash` if sentence-transformers not installed.

---

## 17. Run Instructions (for the agent to scaffold)

1. Create all files and folders as defined.
2. Generate fixtures in `tests/fixtures/*.jsonl` (few dozen rows each).
3. Implement base interfaces and concrete providers per config.
4. Implement planner/interpreter using LLM provider; add validators + retries.
5. Implement enrichment modules in exact order.
6. Wire pipeline in `orchestrator/pipeline.py`.
7. Add a minimal `main.py` CLI to call `pipeline.run()` with demo params; print findings JSON.
8. Ensure tests pass.

---

## 18. Swapability Rules (hard)

* Every concrete provider registers under a **string key** in a registry:

  * `LLMRegistry["google_free"] = GoogleFreeLLM()`
  * `SourceRegistry["reddit"] = RedditLocal()`
* The orchestrator **must only** read keys from `config/app.yaml` and pull providers from registries. No direct imports in business code.
* Adding a paid tool = add new provider class under the same interface + switch config key.

---

## 19. Safety/Legal (research mode)

* Only process local fixtures or truly public endpoints with no auth.
* Never join or simulate closed/paid communities.
* Redact emails/phones before any LLM call.
* Store raw text locally only; no cloud upload.

---

## 20. Example Minimal CLI

`main.py`

```python
import json, datetime as dt
from orchestrator.pipeline import run

if __name__ == "__main__":
    question = "What are customers saying about shipping and battery?"
    entities = ["BrandX","ModelY"]
    locales = ["en-US"]
    window = {"from": (dt.datetime.utcnow()-dt.timedelta(days=7)).isoformat()+"Z",
              "to": dt.datetime.utcnow().isoformat()+"Z"}
    findings = run(question, entities, locales, window)
    print(json.dumps(findings, ensure_ascii=False, indent=2))
```

---

# END (Research Mode Spec)

