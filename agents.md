# AGENTS.md

**For AI Coding Agents** — instructions to guide project building, testing, and ongoing documentation. Agents should read this file first.

---

## Project Purpose & Overview

- This project is a **modular sentiment-analysis agent** in research mode (zero cost), using local fixtures and the Google AI Labs free API key for planning/interpretation.
- All components (LLM provider, source providers, sentiment/aspect/embedding providers, storage) are swappable via provider interfaces-config in `config/app.yaml`.
- No paid or external APIs (besides Google free key) in research mode. All data sources are local fixtures. Storage is SQLite or JSONL.

---

## Environment Setup (Cross-Platform)

Preferred:
- **Docker/devcontainer**: run `.devcontainer` or `docker compose up dev`
- **Python (cross-platform)**:
  - Unix/macOS:
    ```bash
    python3 -m venv .venv && source .venv/bin/activate
    ```
  - Windows:
    ```bash
    py -3.11 -m venv .venv && .venv\Scripts\activate
    ```
- Install deps:
  ```bash
  pip install -r requirements.txt
````

Run validator:

```bash
python scripts/bootstrap.py
```

Checks: Python version (>=3.11,<3.13), required commands, writable dirs, optional deps availability. Emits fallback plan if missing.

---

## Build & Test Commands

```bash
# Validate schema on fixtures
pytest tests/test_contracts.py

# Run the research mode pipeline with sample inputs
python main.py

# (Optional) Run API for manual exploration
uvicorn api.http_app:app --reload --port 8080
```

---

## Providers & Configuration

Config file: `config/app.yaml`

| Component         | Config key                 | Options                                                                                         |
| ----------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
| LLM               | `providers.llm`            | `google_free`, `noop_local`                                                                     |
| Source providers  | `providers.sources.<name>` | `reddit_local`, `reviews_local`, `social_local`, `hashtags_local`, (future: real-API providers) |
| Sentiment         | `providers.sentiment`      | `lexicon_vader` or custom                                                                       |
| Aspect extraction | `providers.aspect`         | `llm_constrained`, `regex_rules`                                                                |
| Embedding         | `providers.embedding`      | `dummy_hash`, `sentence_tfm_local` if installed locally                                         |
| Toxicity          | `providers.toxicity`       | `rule_fast`                                                                                     |

Providers must run readiness probes (`providers/health.py`) and log to `docs/provider_readiness.md`. If unavailable → fallback (e.g. `noop_local`, `dummy_hash`). Abort if no fallback.

---

## Coding Style & Conventions

* Python 3.11+
* Type hints mandatory on all function signatures
* Snake\_case for functions/variables; PascalCase for classes
* One responsibility per module
* Line length ≤ 88
* LLM-call files: JSON-only output, context trimmed

---

## Schema & Validation

* Schemas in `/schemas`: `common_item.json`, `plan.json`, `findings.json`
* Validate provider outputs, planner, and interpreter
* On validation failure: retry once with error-injection prompt; if still invalid → degrade (`gaps`, `confidence ≤ 0.4`)

Config validation:

* Validate `config/app.yaml`, `config/source_weights.yaml`, `config/action_catalog.json` at startup against schemas.
* Fail fast with clear error if invalid.

---

## Error Handling & Failure Modes

Error policy:

* Max retries: 3, exponential backoff
* LLM timeout → retry → fallback `noop_local`
* Corrupted fixtures → skip line; if >5% corrupt, log gap
* Memory exhaustion → chunk items; fallback to `dummy_hash`
* Storage permission error → fallback to `./tmp`; if fails, abort
* Missing config/fixtures → fallback to defaults; log gap
* Network not allowed unless `ALLOW_NETWORK=true`

Escalation:

* If uncertain → append question to `docs/QUESTIONS.md`, stop with exit code 16
* If `HUMAN_ABSENT=true` → use safe defaults, note in `docs/building_diary.md`

---

## Error / Bug Documentation & Self-Updating Docs

* Maintain `docs/error_log.md` for every error/bug: description, repro, attempted fixes
* On resolution: mark “Resolved <date>” with details
* Agent must check this log before each session

---

## Building Diary & Scratchpad

* After each run, append summary to `docs/building_diary.md`
* Create `scratchpad/session_<timestamp>.md` with notes/ideas
* Use previous scratchpads for continuity

---

## Data Sources & Fixtures

* Use local fixtures in `tests/fixtures/*.jsonl`
* Filtering done on fixtures
* No scraping unless provider explicitly swapped & approved

---

## Storage & Persistence

* Default storage: `sqlite_local` or `jsonl_only`
* Migrate with `python scripts/migrate_storage.py --from sqlite --to jsonl`
* Record version in `docs/storage_version.md`
* Snapshots: `scripts/snapshot.sh` → saves commit + DB + blobs

---

## Action Engine & Findings

* Config in `config/action_catalog.json`
* Findings must include: `metrics`, `top_aspects`, `anomalies`, `gaps`, `actions`, `confidence`
* Action validation:

  * min\_confidence\_for\_actions: 0.6
  * required\_sample\_size: 50
  * max\_source\_dominance: 0.7
* Emit actions only if criteria met; avoid contradictions; honor cooldown
* Evidence required: 2 URLs/snippets per aspect

---

## Bias & Confidence Calculation

* Source weights: `config/source_weights.yaml`
* Compute Neff: (Σw)^2 / Σ(w^2)
* Bootstrap CI (1000 samples)
* Composite confidence formula:

  ```
  confidence = clamp(0.35*coverage + 0.25*neff_norm + 0.2*ciw + 0.1*recency + 0.1*reliability , 0, 1)
  ```

---

## Modes

* **research**: default, fixtures only, no network except LLM
* **staging**: small real API quotas, rate-limits, schema logging
* Switch in `config/app.yaml`

---

## Monitoring & Drift

* Write metrics to `run_metrics.json`
* Weekly drift check: compare sentiment distributions → `docs/drift_report.md`
* Log retries, degraded modes, avg latency

---

## Session & Version Awareness

* Always check latest SDKs/docs for providers
* Record dependency snapshot in `docs/deps_snapshot.md`
* Keep `requirements.txt` pinned

---

## Rollback & Recovery

* Snapshots stored in `/snapshots/<ts>/`
* Rollback code: `git checkout <tag>`
* Rollback data: restore snapshot DB/files

---

## Reading & Prioritizing AGENTS.md

* Load AGENTS.md at session start
* Nearest file takes precedence
* Update AGENTS.md if commands/config change

---

## Security Considerations

* Secrets only via env (e.g. GOOGLE\_LABS\_API\_KEY)
* Redact PII before LLM calls (`scripts/redact.py`)
* Keep audit trail: log LLM call metadata in `logs/llm_calls.jsonl`

---

## Commit & Pull-Request Guidelines

* Conventional commits: `feat:`, `fix:`, `docs:`
* Reference AGENTS.md rules in commit messages when relevant
* Run tests before merge

---

## Open-Ended Tasks

* If uncertain → log in `docs/QUESTIONS.md` (see escalation)
* For new providers → generate stub, schema, tests, config entries

---

## Examples (Minimal)

```markdown
# AGENTS.md

## Build & Test
- `python3 -m venv .venv && source .venv/bin/activate`
- `pip install -r requirements.txt`
- `pytest tests/test_contracts.py`
- `python main.py`

## Providers & Config
- LLM: google_free (fallback noop_local)
- Sources: reddit_local, reviews_local, social_local, hashtags_local
- Sentiment: lexicon_vader
- Aspect: regex_rules or llm_constrained

## Docs
- errors: docs/error_log.md
- diary: docs/building_diary.md
- scratchpad: scratchpad/session_<ts>.md

## Schema
- validate with schemas/*.json
```

---

## Maintenance & Updates

* Version-control AGENTS.md
* Check for updates before session
* Adapt to new rules

---

\[References: Builder.io, Medium, AI Multiple, Anthropic, OpenAI guides]

```

