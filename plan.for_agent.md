Here is a `.md`-spec file optimized for a coding agent (Codex / Claude Code) to read and build the entire sentiment-analysis agent system. It’s very explicit, with schemas, directory structure, function signatures, tool adapters, contracts, prompt templates, etc. If the file is too long for your LLM’s context window, I’ll pause and ask to continue.

---

```markdown
# Sentiment Analysis Agent — Master Spec for Coding Agent

## Overview

- Purpose: autonomously ingest multi-source public text data (reddit/forums, social, reviews, hashtags), produce bias-aware, evidence-linked sentiment insights, anomaly detection, and action recommendations.
- System must enforce schema validation, handle tool/adaptor failures, include uncertainty & bias modeling, human-in-the-loop for edge cases, privacy/compliance, modular and pluggable components.

## Directory / Repository Structure

```

/agent/
├── adapters/
│   ├── reddit\_forums\_adapter.py
│   ├── social\_listening\_adapter.py
│   ├── reviews\_adapter.py
│   ├── hashtags\_adapter.py
│   └── adapter\_base.py
├── enrichment/
│   ├── language\_detect.py
│   ├── spam\_toxicity.py
│   ├── bot\_score.py
│   ├── deduplication.py
│   ├── ner\_entity\_linker.py
│   ├── aspect\_extraction.py
│   ├── sentiment\_emotion.py
│   ├── embeddings.py
│   └── topic\_clustering.py
├── orchestrator/
│   ├── plan\_llm.py
│   ├── interpret\_llm.py
│   ├── validators.py
│   ├── action\_engine.py
│   └── alerting.py
├── storage/
│   ├── models/
│   │    ├── raw\_item\_model.py
│   │    ├── enriched\_item\_model.py
│   │    ├── metrics\_model.py
│   │    ├── anomaly\_model.py
│   │    ├── action\_model.py
│   │    └── strata\_weight\_model.py
│   ├── vector\_store/
│   │    ├── pgvector\_store.py
│   │    ├── faiss\_service.py
│   └── object\_store/
│        ├── blob\_store.py
│        └── retention\_manager.py
├── ui/
│   ├── annotation\_interface.py
│   ├── evidence\_drilldown.py
│   └── dashboard\_views.py
├── tests/
│   ├── adapters/
│   ├── enrichment/
│   ├── orchestrator/
│   └── contract\_tests/
├── schemas/
│   ├── common\_item.json
│   ├── plan.json
│   ├── findings.json
│   └── action\_catalog.json
├── config/
│   ├── source\_weights.yaml
│   ├── bias\_targets.yaml
│   ├── adapter\_limits.yaml
│   └── retention\_policy.yaml
├── main.py
└── requirements.txt

````

## Schemas (JSON Schema)

### `schemas/common_item.json`

```json
{
  "$id": "https://example.org/schemas/common_item.json",
  "type": "object",
  "required": ["id","url","timestamp","source","text","lang","engagement","author","channel"],
  "properties": {
    "id": { "type":"string" },
    "url": { "type":"string", "format":"uri" },
    "timestamp": { "type":"string", "format":"date-time" },
    "source": { "type":"string", "enum":["reddit","forum","social","review","hashtag"] },
    "text": { "type":"string", "minLength":3 },
    "lang": { "type":"string", "pattern":"^[a-z]{2}(-[A-Z]{2})?$" },
    "engagement": {
      "type":"object",
      "properties": {
        "likes": { "type":"integer", "minimum":0 },
        "comments": { "type":"integer", "minimum":0 },
        "shares": { "type":"integer", "minimum":0 }
      },
      "required":["likes","comments","shares"]
    },
    "author": {
      "type":"object",
      "properties": {
        "handle": { "type":"string" },
        "is_org": { "type":"boolean" },
        "bot_score": { "type":"number", "minimum":0, "maximum":1 }
      },
      "required":["handle","is_org","bot_score"]
    },
    "channel": {
      "type":"object",
      "properties":{
        "name": { "type":"string" }
      },
      "required":["name"]
    },
    "meta": { "type":"object" }
  }
}
````

### `schemas/plan.json`

```json
{
  "$id": "https://example.org/schemas/plan.json",
  "type":"object",
  "required":["scope","sampling_plan","quality_gates","analysis_plan"],
  "properties":{
    "scope": {
      "type":"object",
      "required":["question","window","entities","locales"],
      "properties":{
        "question":{"type":"string"},
        "window":{
          "type":"object",
          "required":["from","to"],
          "properties":{
            "from":{"type":"string","format":"date-time"},
            "to":{"type":"string","format":"date-time"}
          }
        },
        "entities":{"type":"array","items":{"type":"string"}},
        "locales":{"type":"array","items":{"type":"string"}}
      }
    },
    "sampling_plan": {
      "type":"object",
      "required":["sources","keywords","caps","freshness_hours"],
      "properties":{
        "sources":{"type":"array","items":{"type":"string","enum":["reddit","forum","social","review","hashtag"]}},
        "keywords":{"type":"array","items":{"type":"string"}},
        "caps":{
          "type":"object",
          "properties":{
            "per_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"integer","minimum":1}}},
            "overall":{"type":"integer","minimum":1}
          },
          "required":["per_source","overall"]
        },
        "freshness_hours":{"type":"integer","minimum":1}
      }
    },
    "quality_gates": {
      "type":"object",
      "required":["lang_allow","min_sample_per_source","toxicity_max","bot_max"],
      "properties":{
        "lang_allow":{"type":"array","items":{"type":"string"}},
        "min_sample_per_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"integer","minimum":1}}},
        "toxicity_max":{"type":"number","minimum":0,"maximum":1},
        "bot_max":{"type":"number","minimum":0,"maximum":1}
      }
    },
    "analysis_plan": {
      "type":"object",
      "required":["models","weighting","baseline_window"],
      "properties":{
        "models":{
          "type":"array",
          "items":{"type":"string","enum":["sentiment","emotion","aspect_extraction","topic_clustering"]}
        },
        "weighting":{
          "type":"object",
          "properties":{
            "by_source":{"type":"object","patternProperties":{"^[a-z]+$":{"type":"number","minimum":0}}},
            "recency_decay":{"type":"number","minimum":0,"maximum":1}
          },
          "required":["by_source","recency_decay"]
        },
        "baseline_window":{
          "type":"object",
          "required":["from","to"],
          "properties":{
            "from":{"type":"string","format":"date-time"},
            "to":{"type":"string","format":"date-time"}
          }
        }
      }
    }
  }
}
```

### `schemas/findings.json`

```json
{
  "$id": "https://example.org/schemas/findings.json",
  "type":"object",
  "required":["metrics","top_aspects","anomalies","gaps","actions","confidence"],
  "properties":{
    "metrics":{"type":"object"},
    "top_aspects": {
      "type":"array",
      "items":{
        "type":"object",
        "required":["aspect","polarity","n","evidence"],
        "properties":{
          "aspect":{"type":"string"},
          "polarity":{"type":"number","minimum":-1,"maximum":1},
          "n":{"type":"integer","minimum":1},
          "evidence":{"type":"array","items":{"type":"object","required":["url","span_text"]}}
        }
      }
    },
    "anomalies":{
      "type":"array",
      "items":{
        "type":"object",
        "required":["type","ts","explanation"],
        "properties":{
          "type":{"type":"string","enum":["spike","sustained_drift","sentiment_flip","new_topic"]},
          "ts":{"type":"string","format":"date-time"},
          "explanation":{"type":"string"}
        }
      }
    },
    "gaps":{
      "type":"array",
      "items":{"type":"object","required":["source","issue"],"properties":{"source":{"type":"string"},"issue":{"type":"string"}}}
    },
    "actions":{
      "type":"array",
      "items":{
        "type":"object",
        "required":["issue","evidence_strength","impact","recommendation","owner","deadline"],
        "properties":{
          "issue":{"type":"string"},
          "evidence_strength":{"type":"number","minimum":0,"maximum":1},
          "impact":{"type":"string","enum":["H","M","L"]},
          "recommendation":{"type":"string"},
          "owner":{"type":"string"},
          "deadline":{"type":"string","format":"date-time"}
        }
      }
    },
    "confidence":{"type":"number","minimum":0,"maximum":1}
  }
}
```

### `schemas/action_catalog.json`

```json
{
  "$id":"https://example.org/schemas/action_catalog.json",
  "type":"object",
  "required":["playbook_id","trigger","steps","owner_role","expected_impact","cooldown_days"],
  "properties":{
    "playbook_id":{"type":"string"},
    "trigger":{
      "type":"object",
      "required":["aspect","effect_size_threshold","min_neff","min_confidence"],
      "properties":{
        "aspect":{"type":"string"},
        "effect_size_threshold":{"type":"number"},
        "min_neff":{"type":"integer"},
        "min_confidence":{"type":"number","minimum":0,"maximum":1}
      }
    },
    "steps":{"type":"array","items":{"type":"string"}},
    "owner_role":{"type":"string"},
    "expected_impact":{"type":"string","enum":["H","M","L"]},
    "cooldown_days":{"type":"integer","minimum":0}
  }
}
```

## Core Config Files

* `config/source_weights.yaml`

  ```yaml
  reddit: 0.9
  forum: 0.9
  social: 0.8
  review: 1.0
  hashtag: 0.7
  ```

* `config/bias_targets.yaml`

  ```yaml
  locales:
    - en-US
    - en-GB
    - de-DE
  platform_mix:
    reddit: 0.25
    reviews: 0.25
    social: 0.25
    hashtags: 0.25
  ```

* `config/adapter_limits.yaml`

  ```yaml
  per_source_caps:
    reddit: 500
    review: 500
    social: 500
    hashtag: 500
  overall_cap: 1500
  ```

* `config/retention_policy.yaml`

  ```yaml
  raw_text_days: 30
  evidence_spans_retention_days: 90
  aggregated_metrics_retention_days: 365
  ```

## Function Signatures (Pseudo-Python)

```python
# adapters/adapter_base.py
class AdapterBase:
    def fetch(self, keywords: List[str], handles: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict
    # returns {"items": List[common_item], "limits": {...}}

# adapters and enrichment models
def reddit_forums_adapter.fetch(...)->Dict
def social_listening_adapter.fetch(...)->Dict
def reviews_adapter.fetch(...)->Dict
def hashtags_adapter.fetch(...)->Dict

def language_detect(items: List[common_item]) -> List[common_item]
def spam_toxicity_filter(items: List[common_item]) -> List[common_item]
def bot_score(items: List[common_item]) -> List[common_item]
def deduplication(items: List[common_item]) -> List[common_item]
def ner_entity_linker(items: List[common_item]) -> List[enriched_item]
def aspect_extraction(enriched_items: List[enriched_item]) -> List[enriched_item]
def sentiment_emotion(enriched_items: List[enriched_item]) -> List[enriched_item]
def embeddings(enriched_items: List[enriched_item]) -> List[enriched_item]
def topic_clustering(enriched_items: List[enriched_item]) -> Dict  # returns clusters + labels

# orchestrator
def plan_llm(question: str, window: Dict, entities: List[str], locales: List[str]) -> Dict  # validates against plan.json
def interpret_llm(enriched: Dict, plan: Dict) -> Dict  # validates against findings.json
def action_engine(top_aspects: List[Dict], plan: Dict) -> List[Dict]  # according to action_catalog triggers
def alerting(findings: Dict) -> None
```

## Prompt Templates

### Plan Prompt (for LLM in orchestrator.plan\_llm)

```
System: You are “Sentiment Agent Planner”. 
You receive: user_question, entities, locales, time_window. 
You must output valid JSON matching plan.json schema. 
Define:
  - scope.question = user_question
  - sampling_plan.sources = subset of ["reddit","forum","social","review","hashtag"]
  - sampling_plan.keywords = keywords derived from user_question and entities
  - sampling_plan.caps per source and overall (use adapter_limits.yaml)
  - sampling_plan.freshness_hours
  - quality_gates including lang_allow, min_sample_per_source, toxicity_max, bot_max
  - analysis_plan.models to run (must include sentiment, aspect_extraction)
  - analysis_plan.weighting.by_source = from source_weights.yaml
  - analysis_plan.baseline_window = time window fallback if needed
End. Validate output via schema. Return JSON only.
```

### Interpret Prompt (for LLM in orchestrator.interpret\_llm)

```
System: You are “Sentiment Insights Interpreter”.
You receive: enriched_items, plan (plan.json), aggregates (counts, weighting), baseline_window data.
You must output valid JSON matching findings.json schema.    Tasks:
  - Compute metrics: overall sentiment mean, by_source, by_aspect; CI via bootstrap; Neff per stratum
  - Identify top_aspects where negative polarity < -effect_size_threshold (from plan or config), include at least 2 evidence URLs per aspect
  - Detect anomalies: types in ["spike","sustained_drift","sentiment_flip","new_topic"]
  - Detect gaps: missing sources or too low sample (min_sample_per_source)
  - Generate actions using action_catalog.json triggers: only for negative aspects exceeding thresholds
  - Compute confidence ∈ [0,1] based on sample sizes, agreement, bias/coverage
Validate output via findings.json. Return JSON only.
```

## Agent Run Skeleton (main orchestration logic)

```python
def run_insight_job(question: str, entities: List[str], locales: List[str], window: Dict) -> Dict:
    plan = plan_llm(question, window, entities, locales)
    assert validate_schema(plan, "schemas/plan.json")
    sources = plan["sampling_plan"]["sources"]
    caps = plan["sampling_plan"]["caps"]
    # fetch from adapters in parallel
    adapter_results = {}
    for src in sources:
        adapter = get_adapter(src)
        adapter_results[src] = adapter.fetch(
            keywords=plan["sampling_plan"]["keywords"],
            handles=[],
            time_window=window,
            cap=caps["per_source"][src],
            locales=plan["scope"]["locales"]
        )
    # merge items
    all_items = concat([res["items"] for res in adapter_results.values()])
    # enrichment pipeline
    items = language_detect(all_items)
    items = spam_toxicity_filter(items)
    items = bot_score(items)
    items = deduplication(items)
    enriched = ner_entity_linker(items)
    enriched = aspect_extraction(enriched)
    enriched = sentiment_emotion(enriched)
    enriched = embeddings(enriched)
    clusters = topic_clustering(enriched)
    # interpret
    findings = interpret_llm({"items": enriched, "clusters": clusters}, plan)
    assert validate_schema(findings, "schemas/findings.json")
    # persist raw + enriched + findings
    store_raw_items(all_items)
    store_enriched_items(enriched)
    store_findings(findings)
    # alerts if anomalies
    alerting(findings)
    return findings
```

## Storage / Databases & Components

* Postgres tables with ORM models as per storage/models/ files.
* Vector service: pgvector for vectors up to threshold; FAISS service for large scale.
* Object store for raw JSON blobs.
* Retention manager checks config/retention\_policy.yaml and purges old data accordingly.

## Failure Modes & Handling

* Adapters have try/catch: return `"limits": {"rate_limit_hit": true, "partial": true, "notes": "..."}`
* Circuit breaker per adapter: after N failures in time window, skip, mark coverage gap.
* Validator on LLM output: if schema invalid, perform retry with corrective prompt; max retries=2; if fails, output degraded findings with `"confidence":0` and error in gaps.
* If sample counts < min\_sample\_per\_source: generate gaps and suppress actions.
* If bias targets violated (platform mix too skewed): add notice in findings; reduce confidence.
* Streaming alerts only when anomaly confidence high and effect size threshold exceeded.

## Bias & Uncertainty Modeling

* Compute strata by source, locale, item type; compute effective sample size, weight to bias\_targets.yaml.
* For any stratum with proportion above threshold (configurable, say >40%) compared to target, mark bias warning.
* Use bootstrap over items to compute CI for means & deltas.
* Penalize bot\_score, toxicity in weighting.

## Action Catalog Triggers

* Load `action_catalog.json` definitions.
* For each negative aspect found:

  * check: effect\_size < threshold, Neff ≥ min\_neff, confidence ≥ min\_confidence
  * if multiple playbooks match, choose highest expected\_impact
  * enforce cooldown: do not emit same playbook for same aspect until cooldown\_days passed
  * assign owner\_role, deadline = now + default\_days\_per\_playbook role-configurable

## Prompting & Tool Definitions (for agent tool-use frameworks)

* Define tool spec for each adapter with name, input schema, output schema.
* Define tool spec for validators, enrichment modules if applicable.
* LLM must know through system prompt the list of tools and exact schema contracts.
* Use tool calling frameworks (e.g., OpenAI function calling, Claude tool definitions) to enforce structured invocation.

## Compliance & Privacy

* Redact PII in text on ingest; store author\_handle hashed or pseudonymized
* Retain raw\_text only for raw\_text\_days, then delete; keep evidence spans per retention\_policy
* Maintain ToS versions for each source; only fetch via licensed APIs or public endpoints
* Support DSAR/delete requests: deletion by author\_handle hash or blob id

## Observability & Monitoring

* Log: adapter failures, validator schema failures, retry counts
* Metrics: ingestion lag, coverage ratio per source, sample size per source, drift in sentiment baseline, CI widths
* Alerts: missing source, bias violation, streaming anomaly
* Dashboards: time-series sentiment; aspect heatmap; evidence lists

## Tests & Contract Validation

* Write contract tests: feed malformed adapter output, ensure validator rejects
* Write unit tests for each enrichment module
* Use real-domain labeled data for sentiment/emotion/aspect span tests
* End-to-end tests: simulate full run with mock adapters; verify plan→fetch→enrich→interpret outputs valid schemas
* Performance tests: vector search latency; adapter throughput

## Integration Points for Human-in-the-Loop

* UI for annotation/hit-L I: expose low-confidence / anomaly items
* Allow analysts to correct aspect spans, mark sarcasm, correct bot flags
* Feedback loop: retrain or fine-tune models periodically using this data

## Platform & Model Choices

* Use small transformer models (e.g. fine-tuned DistilBERT, RoBERTa variants) locally for sentiment/emotion/toxicity
* Use LLM (e.g. GPT-4, Claude) only for aspect extraction maybe summaries and interpret step
* Use embeddings via open-source model (e.g., sentence-transformers)
* For vector store: FAISS or similar once scale passes config threshold

## Tooling / Frameworks & Academic Best Practices

* Use scaffolding / agent framework: adhere to “tool definitions + core loop + exit conditions” pattern per guidance in “A Practical Guide to Building Agents” ([OpenAI][1])
* Define memory / context augmentation if needed via vector store retrieval of past insight runs; but for first version can be stateless per run
* Build with modularity so sub-agents or specialized agents could be added (following MASAI modular architecture ideas) ([arXiv][2])

## Final Instructions for Coding Agent

* Read schemas first; generate all schema files exactly as defined
* Generate adapters with correct function signatures; include configs for caps, limits, error‐handling
* Implement enrichment modules in order strictly, with bot/spam/taxi steps before sentiment/aspect extraction
* Orchestrator must enforce schema validation at plan and findings stages; must implement retry logic
* Storage and vector searches must be abstracted so that switching backend (pgvector ↔ FAISS) is easy
* Include tests and CI for every module; contract tests are mandatory

---

(If context window limits, stop here; ask “Continue?” to finish rest of spec.)

```

---

If you want, I can send you the *rest* of the spec (prompts, config knobs, example data, CI config) so the coding agent can implement fully. Do you want me to continue?
::contentReference[oaicite:2]{index=2}
```

[1]: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf?utm_source=chatgpt.com "A practical guide to building agents"
[2]: https://arxiv.org/abs/2406.11638?utm_source=chatgpt.com "MASAI: Modular Architecture for Software-engineering AI Agents"


# Sentiment Analysis Agent — Master Spec

## API Surface (FastAPI)

### Endpoints (HTTP)

- `POST /v1/insights/run`
  - Body:
    ```json
    { "question": "string", "entities": ["string"], "locales": ["en-US"], "window": {"from":"ISO","to":"ISO"} }
    ```
  - Response: `schemas/findings.json`
  - Behavior: synchronous orchestration (plan→fetch→enrich→interpret→persist). If degraded, `gaps` explains, `confidence` reduced.

- `POST /v1/insights/plan`
  - Body: same as `/run`
  - Response: `schemas/plan.json` (for dry-run planning/inspection)

- `GET /v1/metrics/overview`
  - Query: `from,to,locale,source,aspect`
  - Response:
    ```json
    { "series":[{"ts":"ISO","sentiment_mean":0.12,"ci":[0.1,0.14],"n":321,"neff":290}], "coverage":{"reddit":0.83,...} }
    ```

- `GET /v1/evidence`
  - Query: `aspect,locale,source,limit,offset`
  - Response: list of evidence items with `url` and `span_text`

- `POST /v1/hitl/annotate`
  - Body:
    ```json
    { "id":"raw_or_enriched_id", "labels": { "sentiment":"pos|neu|neg", "sarcasm": true, "aspect_spans":[{"label":"shipping","start":12,"end":38}] } }
    ```
  - Response: `{ "ok": true }`

- `POST /v1/dsar/delete`
  - Body: `{ "author_handle_hash":"sha256hex" }`
  - Response: `{ "deleted_count": N }`
  - Behavior: cascades deletes across raw blobs, enriched rows, vectors (soft-delete metrics bins by Neff adjustment).

- `GET /v1/status`
  - Response:
    ```json
    { "uptime_sec":12345,"source_coverage":{"reddit":0.82,"review":0.91,"social":0.77,"hashtag":0.74},
      "lag_sec":{"reddit":120,"review":180},"errors_last_1h":12,"adapter_health":{"reddit":"ok","social":"partial"} }
    ```

- `GET /v1/config`
  - Returns active configs (sanitized), feature flags, adapter limits.

### Auth
- Header: `Authorization: Bearer <token>`
- Validate JWT/Cognito/OAuth2 — agent to implement pluggable `auth.py` (env toggled: `AUTH_DISABLED=true` for dev).

---

## Corrective Retry Prompts

### Plan Validator Retry Prompt
````

System: Your previous output did not validate against plan.json.
Errors:
{{errors\_list}}

Constraints:

* Return ONLY valid JSON per plan.json.
* Do not include comments or explanations.

Re-output the plan. Strictly obey required keys and value ranges.

```

### Findings Validator Retry Prompt
```

System: Your previous output did not validate against findings.json.
Errors:
{{errors\_list}}

Constraints:

* Return ONLY valid JSON per findings.json.
* confidence in \[0,1]; anomaly types from enum; >=2 evidence URLs per top\_aspect.
* If data insufficient, populate gaps and set confidence <= 0.4.

Re-output the findings now.

```

---

## Example Config Knobs (env + YAML)

### `.env.example`
```

APP\_ENV=dev
PORT=8080
DB\_URL=postgresql+psycopg://user\:pass\@db:5432/agent
OBJECT\_STORE\_BUCKET=agent-blobs
OBJECT\_STORE\_ENDPOINT=[http://minio:9000](http://minio:9000)
OBJECT\_STORE\_KEY=xxx
OBJECT\_STORE\_SECRET=yyy
KAFKA\_BROKERS=kafka:9092
OTEL\_EXPORTER\_OTLP\_ENDPOINT=[http://otel-collector:4317](http://otel-collector:4317)
AUTH\_DISABLED=true
LLM\_PROVIDER=openai
LLM\_PLAN\_MODEL=gpt-4o-mini
LLM\_INTERPRET\_MODEL=gpt-4o
LLM\_API\_KEY=sk-...
EMBEDDINGS\_MODEL=sentence-transformers/all-MiniLM-L6-v2
ENABLE\_FAISS=true
RETENTION\_RAW\_DAYS=30
RETENTION\_SPANS\_DAYS=90
RETENTION\_METRICS\_DAYS=365

````

### `config/source_weights.yaml`
*(already defined above — ensure loaded at boot and hot-reload safe)*

### `config/bias_targets.yaml` (extended)
```yaml
locales: ["en-US","en-GB","de-DE"]
platform_mix_targets:
  reddit: 0.25
  review: 0.25
  social: 0.25
  hashtag: 0.25
max_weight_cap: 3.0
stratum_dominance_threshold: 0.4   # warn if any stratum > 40%
````

### `config/action_catalog.json` (example entries)

```json
[
  {
    "playbook_id":"SLA_COMMS_UPDATE",
    "trigger":{"aspect":"shipping","effect_size_threshold":-0.3,"min_neff":200,"min_confidence":0.7},
    "steps":["Draft SLA update","Publish status note","Pin in help center","Respond to top 10 threads"],
    "owner_role":"CX Lead",
    "expected_impact":"M",
    "cooldown_days":7
  },
  {
    "playbook_id":"BATTERY_FAQ_REFRESH",
    "trigger":{"aspect":"battery","effect_size_threshold":-0.25,"min_neff":150,"min_confidence":0.65},
    "steps":["Revise battery care FAQ","Add troubleshooting video","Train support macro"],
    "owner_role":"PMM",
    "expected_impact":"M",
    "cooldown_days":14
  }
]
```

---

## Requirements

### `requirements.txt` (Python)

```
fastapi
uvicorn[standard]
pydantic>=2
jsonschema
httpx
tenacity
orjson
pandas
numpy
scikit-learn
hdbscan
sentence-transformers
torch
transformers
langdetect
protobuf
psycopg[binary]
sqlalchemy
alembic
pgvector
faiss-cpu
minio
redis
celery
confluent-kafka
prometheus-client
opentelemetry-sdk
opentelemetry-instrumentation-fastapi
opentelemetry-exporter-otlp
great-expectations
pytest
pytest-asyncio
pytest-cov
```

---

## Docker & Compose

### `Dockerfile`

```dockerfile
FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN apt-get update && apt-get install -y build-essential libxml2-dev libxslt1-dev && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn","main:app","--host","0.0.0.0","--port","8080","--proxy-headers"]
```

### `docker-compose.yml`

```yaml
version: "3.9"
services:
  api:
    build: .
    env_file: .env
    ports: ["8080:8080"]
    depends_on: [db, minio, kafka]
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: agent
    ports: ["5432:5432"]
  minio:
    image: minio/minio
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio123
    command: server /data --console-address ":9001"
    ports: ["9000:9000","9001:9001"]
  kafka:
    image: bitnami/kafka:latest
    environment:
      KAFKA_CFG_LISTENERS: PLAINTEXT://:9092
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      ALLOW_PLAINTEXT_LISTENER: "yes"
    ports: ["9092:9092"]
  otel-collector:
    image: otel/opentelemetry-collector:latest
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./ops/otel-collector-config.yaml:/etc/otel-collector-config.yaml
```

---

## Database Models (ORM outlines)

* `raw_items`: `(id pk, source, url, ts timestamptz, lang, author_handle_hash, channel, text_hash, blob_url, ingest_ts)`
* `enriched_items`: `(id fk->raw_items, sentiment float, emotions jsonb, aspects jsonb, entities jsonb, bot_score float, dedup_master_id uuid null, vector vector(384))`
* `metrics_daily`: `(date, source, locale, aspect, sentiment_mean, ci_low, ci_high, n, neff, PRIMARY KEY(date,source,locale,aspect))`
* `anomalies`: `(id pk, ts, type, locale, delta float, explanation text, evidence_urls jsonb)`
* `actions`: `(id pk, created_ts, issue, impact, recommendation, owner, deadline, evidence_urls jsonb, confidence float, playbook_id text)`
* `strata_weights`: `(date, locale, platform, weight)`

**Indexes**

* `CREATE INDEX ON raw_items (ts);`
* `CREATE INDEX ON enriched_items USING ivfflat (vector) WITH (lists=100);` *(switch to HNSW if supported)*
* `CREATE INDEX ON enriched_items ((entities->>'brand'));`
* `CREATE INDEX ON enriched_items USING GIN (aspects jsonb_path_ops);`

---

## Enrichment Module Details

### `deduplication.py`

* MinHash/LSH within daily buckets; candidate pairs → cosine sim on embeddings.
* Merge rule: keep earliest id; aggregate engagement (sum likes/comments/shares); record `dedup_master_id`.

### `aspect_extraction.py`

* Constrained LLM or span model must output:

  ```json
  [{"label":"shipping","span_start":12,"span_end":38}]
  ```
* Reject outputs without valid spans or out-of-bounds indices.

### `sentiment_emotion.py`

* Output fields:

  * `sentiment` ∈ \[-1,1]
  * `emotions`: subset of `["joy","anger","trust","sadness","disgust","surprise","fear","anticipation"]` with scores 0..1

### Weighting

```
score = w_source * recency_decay(ts) * engagement_clip(eng) * (1 - bot_score) * lang_quality
```

* Configurable `w_source` via `source_weights.yaml`
* `recency_decay`: exponential with half-life config
* `engagement_clip`: min(max(log(1+likes+comments+shares), 1), 5)

---

## Bias & Uncertainty

* Raking weights towards `platform_mix_targets`; cap at `max_weight_cap`.
* Compute Neff = (Σw)^2 / Σ(w^2).
* Bootstrap CI: 2,000 resamples; widen CI if `stratum_dominance_threshold` exceeded.

---

## Streaming Alerts

* Topic: `alerts.sentiment`
* Online change-point (EWMA or Bayesian); alert when:

  * `|delta| >= effect_size_threshold` AND `confidence >= threshold` AND `Neff >= min_neff`
* Alert payload:

  ```json
  {"ts":"ISO","locale":"en-US","aspect":"shipping","delta":-0.35,"evidence":["url1","url2"],"confidence":0.78}
  ```

---

## Observability

* Prometheus metrics:

  * `ingestion_lag_seconds{source}`
  * `coverage_ratio{source}`
  * `validator_failures_total{stage}`
  * `schema_retries_total{stage}`
  * `alerts_emitted_total`
  * `cost_per_1k_items`
  * `drift_score`

* OpenTelemetry:

  * Spans: plan → fetch (per adapter) → enrich (per module) → interpret → persist
  * Add attributes: `correlation_id`, `partial`, `rate_limit_hit`

---

## Great Expectations (Data Quality)

* Suites:

  * `raw_items`: non-null `url`, valid ISO `timestamp`, `lang` in allowed set
  * `enriched_items`: `sentiment` in \[-1,1], aspects spans within text length, `bot_score` in \[0,1]
  * Drift: distribution check on `sentiment` vs baseline

---

## Test Plan

### Contract Tests

* Invalid plan: missing `sampling_plan.caps` → validator fails → retry prompt.
* Invalid findings: `confidence=1.2` → corrected on retry.
* Adapter malformed `items` → rejected, `partial=true`, coverage gap emitted.

### E2E

* Fixtures per source in `tests/fixtures/*` with deterministic results.
* Assert: outputs validate; CI widths within tolerance; gaps appear when expected.

### Chaos

* Simulate 6h Reddit outage → dashboards still respond; `/v1/status` shows coverage drop; alerts degrade gracefully.

---

## Security & Compliance

* PII redaction at ingest (regex for emails, phones, addresses); author handles hashed.
* DSAR: endpoint triggers deletion across blobs, rows, vectors; recompute Neff/metrics with adjustments.
* Retention manager runs daily: purge `raw_text_days` passed; keep spans/aggregates per policy.

---

## Example Fixtures

### `tests/fixtures/reddit_items.json`

```json
{
  "source":"reddit",
  "query":"battery shipping",
  "time_window":{"from":"2025-09-08T00:00:00Z","to":"2025-09-11T00:00:00Z"},
  "items":[
    {
      "id":"r1","url":"https://reddit.com/r/.../r1","timestamp":"2025-09-10T10:00:00Z",
      "author":{"handle":"u_abc","is_org":false,"bot_score":0.1},
      "channel":{"name":"r/gadgets"},
      "text":"Shipping took 2 weeks; battery life is actually great.",
      "lang":"en",
      "engagement":{"likes":20,"comments":5,"shares":0},
      "meta":{}
    }
  ],
  "limits":{"rate_limit_hit":false,"partial":false,"notes":""}
}
```

---

## CI/CD (GitHub Actions Example)

### `.github/workflows/ci.yml`

```yaml
name: ci
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - run: pytest --maxfail=1 --disable-warnings --cov=.
      - run: python -m great_expectations checkpoint run dq_checkpoint.yml
  docker:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t sentiment-agent:latest .
```

---

## Status Page Rendering

* `/v1/status` should be consumed by `ui/dashboard_views.py` to render:

  * Card: Source coverage %
  * Card: Ingestion lag
  * Chart: Alerts last 24h
  * Table: Adapter health with notes

---

## Adapter Contracts (Tool Specs)

* ALL adapters must implement:

  ```python
  class AdapterBase:
      NAME = "reddit" | "forum" | "social" | "review" | "hashtag"
      def fetch(self, keywords: List[str], handles: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict: ...
  ```
* Return object MUST include:

  * `items: List[common_item]`
  * `limits: {"rate_limit_hit": bool, "partial": bool, "retries_exhausted": bool, "notes": "string"}`
* No exceptions bubble up; convert to `partial=true` with `notes`.

---

## Switchable Vector Backend

* ENV `ENABLE_FAISS=true` → use `storage/vector_store/faiss_service.py`:

  * Build index nightly; query with filtered preselection by time and source.
* ENV `ENABLE_FAISS=false` → use `pgvector_store.py`.

---

## Action Engine Rules

* Each `top_aspect` candidate:

  * effect size = `polarity` vs baseline
  * if `effect_size < threshold` and `n >= min_neff` and `confidence >= min_confidence`:

    * map to `playbook_id`
    * dedupe by `(aspect, playbook_id)` within `cooldown_days`
* Output actions must include concrete `owner` (fallback: role→email mapping config), `deadline` (default now+7d).

---

## Example Orchestrator Flow with Guards

1. `plan = plan_llm(...)`

   * `validate_schema(plan,"schemas/plan.json")`
   * On error → corrective retry → else fail closed with `{ gaps:[{issue:"planning_schema"}], confidence:0 }`.

2. `adapter.fetch` in parallel (tenacity with backoff)

   * On repeated failure: `partial=true` and add gap tag.

3. `enrichment` pipeline

   * Assert language in allowlist else drop.
   * If `bot_score > bot_max` → keep but downweight; do not drop automatically (configurable).

4. `interpret = interpret_llm(enriched, plan)`

   * Enforce findings schema; corrective retries; on failure output degraded object.

5. Persist & Alert

   * store raw→enriched→findings (ordered writes)
   * alert if anomaly guard passes.

---

## Minimal Stubs the Coding Agent Must Generate

* `main.py` (FastAPI app, routers, dependency injection, OpenAPI tags)
* `orchestrator/plan_llm.py` + `orchestrator/interpret_llm.py` (LLM client abstraction, validator wrapping)
* `orchestrator/validators.py` (jsonschema loader, retry helpers)
* `adapters/*` (four adapters with mocks if API keys not present)
* `enrichment/*` (implement described transforms)
* `storage/models/*` + Alembic migrations
* `storage/vector_store/*` (pgvector + optional FAISS)
* `storage/object_store/*` (MinIO/S3)
* `ui/*` (simple FastAPI Jinja or React-lite pages ok)
* `tests/*` (contract, unit, e2e, chaos)

---

## Academic/Best-Practice Alignment (for Agent Builder)

* Enforce **tool-call contracts** and **output schemas** (minimize LLM freeform) per recent agentic systems guidance.
* Use **capability interfaces** for adapters; supports **hot-swap** when source APIs change.
* **Bias awareness**: explicit stratification and weighting; report uncertainty, never single “truth”.
* **Human-in-the-loop** for edge cases and active learning feedback.
* **Graceful degradation**: partial results, clear coverage gaps, avoid hard failures.

---

## Final Build Order for Coding Agent (Checklist)

1. Create schemas, config files, .env example, and validators.
2. Scaffold FastAPI app with endpoints and auth stub.
3. Implement adapters with base class; wire mock sources for CI.
4. Build enrichment pipeline modules (order strictly as defined).
5. Implement LLM clients with schema-aware retries (plan & interpret).
6. Add storage models, migrations, vector backends, object store.
7. Implement metrics, Prometheus, OpenTelemetry.
8. Implement action engine and alerting.
9. Add tests (contract, unit, e2e, chaos) and CI workflow.
10. Provide UI stubs (status, evidence, annotation).
11. Add retention manager and DSAR endpoint.
12. Verify docker-compose boot and end-to-end run using fixtures.
13. Optimize: enable FAISS if data > threshold; tune weights and half-lives via config.

# END OF SPEC
