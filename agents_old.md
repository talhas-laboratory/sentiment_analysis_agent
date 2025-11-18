
# AGENTS.md

**For AI Coding Agents** — instructions to guide project building, testing, and ongoing documentation. Agents should read this file first.

---

## Project Purpose & Overview

- This project is a **modular sentiment-analysis agent** in research mode (zero cost), using local fixtures and the Google AI Labs free API key for planning/interpretation.
- All components (LLM provider, source providers, sentiment/aspect/embedding providers, storage) are swappable via provider interfaces-config in `config/app.yaml`.
- No paid or external APIs (besides Google free key) in research mode. All data sources are local fixtures. Storage is SQLite or JSONL.

---

## Build & Test Commands

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

# Validate schema on fixtures
pytest tests/test_contracts.py

# Run the research mode pipeline with sample inputs
python main.py

# (Optional) Run API for manual exploration
uvicorn api.http_app:app --reload --port 8080
````

---

## Providers & Configuration

* Config file: `config/app.yaml`
* Keys you can set to swap parts:

| Component         | Config key                 | Options                                                                                         |
| ----------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
| LLM               | `providers.llm`            | `google_free`, `noop_local`                                                                     |
| Source providers  | `providers.sources.<name>` | `reddit_local`, `reviews_local`, `social_local`, `hashtags_local`, (future: real-API providers) |
| Sentiment         | `providers.sentiment`      | `lexicon_vader` or custom                                                                       |
| Aspect extraction | `providers.aspect`         | `llm_constrained` or `regex_rules`                                                              |
| Embedding         | `providers.embedding`      | `dummy_hash` or `sentence_tfm_local` if installed locally                                       |
| Toxicity          | `providers.toxicity`       | `rule_fast` by default                                                                          |

* Change config and run tests to validate swaps.

---

## Coding Style & Conventions

* Python 3.11+
* Type hints mandatory on all function signatures in `providers/`, `enrichment/`, `orchestrator/`
* Snake\_case for file, function, variable names; class names in PascalCase
* Keep module responsibilities small (one provider or one enrichment task per file)
* Line length max 88 chars
* For LLM-call files, limit context/prompt size; restrict output to JSON only when required

---

## Schema & Validation

* Schema files: `/schemas/common_item.json`, `/schemas/plan.json`, `/schemas/findings.json`
* Always validate provider outputs against `common_item.json`
* Planner must output a JSON matching `plan.json`
* Interpreter (final insights) must output JSON matching `findings.json`
* On validation failure: retry once with error-injection prompt; if still invalid, degrade: include `gaps`, set `confidence ≤ 0.4`

---

## Error / Bug Documentation & Self-Updating Docs

Agents are required to:

1. Maintain a file `docs/error_log.md` documenting every error or bug encountered: name, description, steps to reproduce, what was tried, how it was fixed.
2. When an error is solved, update `docs/error_log.md` with “Resolved on <date>” and details of isolation + fix.
3. Agents must check `docs/error_log.md` before each session to avoid duplicating known bugs.

---

## Building Diary & Scratchpad

* For each coding session/task, agent must append a summary to `docs/building_diary.md`: what was worked on, what was added or changed, open issues.
* Maintain a folder `scratchpad/` at project root. For each session, create `scratchpad/session_<timestamp>.md` with notes you used: ideas, temporary sketches, failed experiments etc. The agent should refer to previous scratchpad entries if relevant.

---

## Data Sources & Fixtures

* Use local fixtures in `tests/fixtures/*.jsonl` as data sources.
* Search keywords filtering done on these fixtures.
* No external scraping unless provider is swapped via config and approved.

---

## Storage & Persistence

* Default storage: `sqlite_local` or `jsonl_only` providers.
* Save raw batches, enriched items, findings under storage providers.
* Blob/data files to go into directories configured in `config/app.yaml` (`blobs_dir`, etc.)
* No cloud storage cost in research mode.

---

## Action Engine & Findings

* Configure `config/action_catalog.json` for playbooks and triggers.
* Findings must include: `metrics`, `top_aspects`, `anomalies`, `gaps`, `actions`, `confidence`.
* Actions generated only when trigger thresholds satisfied.
* Agent must include source of evidence (URLs or fixture IDs + span text) for each `top_aspect`.

---

## Bias & Uncertainty Calculation

* Weights per source via `config/source_weights.yaml`
* Compute effective sample size (Neff) and CI via bootstrap
* If any source dominates above `stratum_dominance_threshold`, agent should add a warning in `findings.gaps` or so
* Confidence metric must reflect coverage, Neff, and CI width

---

## Session & Version Awareness

* Agent must keep itself updated with SDKs, dependencies, library docs when generating code (via checking package docs or online sources).
* Always check version numbers in `requirements.txt` or pyproject; use publicly available stable APIs in LLM provider.

---

## Error Handling & Failure Modes

* For provider fetch errors: mark partial, record `limits.partial = true`, notes; do not crash
* For schema validation failures: perform resources above
* For missing config or missing fixtures: fallback to defaults; log gap
* For LLM key absence: fallback to `noop_local` and set low confidence

---

## Reading & Prioritizing AGENTS.md

* Always load AGENTS.md at session start
* Nearest AGENTS.md (in same folder or above) takes precedence
* Do not act on outdated instructions (commands must match actual files present)

---

## Examples (Minimal Example)

```markdown
# AGENTS.md

## Build & Test
- `python3 -m venv .venv && source .venv/bin/activate`
- `pip install -r requirements.txt`
- `pytest tests/test_contracts.py`
- `python main.py`

## Providers & Config
- LLM provider: `google_free`; fallback `noop_local` if key missing
- Sources: use [reddit_local, reviews_local, social_local, hashtag_local]
- Sentiment: `lexicon_vader`
- Aspect: `regex_rules` or `llm_constrained`

## Code Style
- Python 3.11+, type hints
- Snake_case, PascalCase for classes
- Module per function

## Error / Bug Docs
- Maintain `docs/error_log.md`, update on fix

## Diary & Scratchpad
- `docs/building_diary.md`
- `scratchpad/session_<timestamp>.md`

## Schema Validation
- Use schema files in `/schemas`
- Retry on failure, degrade if still invalid

```

---

## Maintenance & Updates

* AGENTS.md itself must be version-controlled: update whenever config, schema, or build/test commands change
* Agent must check for updates (e.g. compare commit SHA or diff) before session start
* If AGENTS.md changed, agent should adapt to new rules

---

## Commit & Pull-Request Guidelines

* Commit messages: `feat: …`, `fix: …`, `docs: …`, etc.
* If agent makes changes, include in commit message reference to AGENTS.md rule violated or followed
* Always run Build & Test commands before merge

---

## Security Considerations

* Never expose secrets (e.g. API keys) in code
* Redact PII in text before sending to LLM
* Keep minimal logs of sensitive data; hash/anonymous author handles

---

## Open-Ended Tasks

* If agent is uncertain about a decision (e.g. no evidence or low sample), agent should ask “Need clarification” rather than guessing
* If adding new provider type, agent should generate stub + tests + config entries

---

[1]: https://www.builder.io/blog/agents-md?utm_source=chatgpt.com "Improve your AI code output with AGENTS.md (+ my best ..."
[2]: https://medium.com/%40danushidk507/agents-md-a-comprehensive-guide-to-agentic-ai-collaboration-571df0e78ccc?utm_source=chatgpt.com "Agents.md: A Comprehensive Guide to Agentic AI ..."
[3]: https://research.aimultiple.com/agents-md/?utm_source=chatgpt.com "Agents.md: The README for Your AI Coding Agents"
[4]: https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com "Building Effective AI Agents"
[5]: https://www.anthropic.com/engineering/claude-code-best-practices?utm_source=chatgpt.com "Claude Code: Best practices for agentic coding"
[6]: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf?utm_source=chatgpt.com "A practical guide to building agents"
