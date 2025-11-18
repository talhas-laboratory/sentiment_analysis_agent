## 📁 `pyproject.toml`

```toml
[project]
name = "sentiment-agent-research"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "fastapi",
  "uvicorn[standard]",
  "pydantic>=2",
  "jsonschema",
  "orjson",
  "numpy",
  "pandas",
  "scikit-learn",
  "nltk",
  "langdetect",
  "tenacity",
  "sqlalchemy",
]

[tool.pytest.ini_options]
addopts = "-q"
pythonpath = ["."]
```

## 📁 `requirements.txt`

```txt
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

## 📁 `config/app.yaml`

```yaml
research_mode: true

providers:
  llm: google_free          # options: google_free | noop_local
  storage: sqlite_local     # options: sqlite_local | jsonl_only
  sentiment: lexicon_vader  # options: lexicon_vader
  aspect: llm_constrained   # options: llm_constrained | regex_rules
  embedding: dummy_hash     # options: dummy_hash | sentence_tfm_local
  toxicity: rule_fast       # options: rule_fast

sources:
  enabled: ["reddit","review","social","hashtag"]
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

## 📁 `config/source_weights.yaml`

```yaml
reddit: 0.9
forum: 0.9
social: 0.8
review: 1.0
hashtag: 0.7
```

## 📁 `config/bias_targets.yaml`

```yaml
locales: ["en-US","en-GB","de-DE"]
platform_mix_targets:
  reddit: 0.25
  review: 0.25
  social: 0.25
  hashtag: 0.25
max_weight_cap: 3.0
stratum_dominance_threshold: 0.4
```

## 📁 `config/action_catalog.json`

```json
[
  {
    "playbook_id": "SLA_COMMS_UPDATE",
    "trigger": {
      "aspect": "shipping",
      "effect_size_threshold": -0.3,
      "min_neff": 200,
      "min_confidence": 0.7
    },
    "steps": [
      "Draft SLA update",
      "Publish status note",
      "Pin in help center",
      "Respond to top 10 threads"
    ],
    "owner_role": "CX Lead",
    "expected_impact": "M",
    "cooldown_days": 7
  }
]
```

---

## 📁 `schemas/common_item.json`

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

## 📁 `schemas/plan.json`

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

## 📁 `schemas/findings.json`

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

## 📁 `providers/llm/base.py`

```python
from typing import Dict, List

class LLMProvider:
    def plan(self, question: str, window: Dict, entities: List[str], locales: List[str]) -> Dict:
        raise NotImplementedError

    def interpret(self, enriched_payload: Dict, plan: Dict) -> Dict:
        raise NotImplementedError
```

## 📁 `providers/llm/noop_local.py`

```python
from typing import Dict, List
from .base import LLMProvider
import datetime as dt

class NoopLocalLLM(LLMProvider):
    def plan(self, question: str, window: Dict, entities: List[str], locales: List[str]) -> Dict:
        # Minimal valid plan using defaults
        return {
            "scope": {
                "question": question,
                "window": window,
                "entities": entities,
                "locales": locales
            },
            "sampling_plan": {
                "sources": ["reddit","review","social","hashtag"],
                "keywords": entities + [w for w in question.split() if len(w) > 3],
                "caps": {"per_source": {"reddit":200,"review":200,"social":200,"hashtag":200}, "overall": 400},
                "freshness_hours": 72
            },
            "quality_gates": {
                "lang_allow": ["en","de"],
                "min_sample_per_source": {"reddit":30,"review":30,"social":30,"hashtag":30},
                "toxicity_max": 0.9,
                "bot_max": 0.9
            },
            "analysis_plan": {
                "models": ["sentiment","aspect_extraction"],
                "weighting": {"by_source": {"reddit":0.9,"forum":0.9,"social":0.8,"review":1.0,"hashtag":0.7}, "recency_decay": 0.8},
                "baseline_window": window
            }
        }

    def interpret(self, enriched_payload: Dict, plan: Dict) -> Dict:
        items = enriched_payload.get("items", [])
        n = max(1, len(items))
        mean = sum(i.get("sentiment", 0.0) for i in items) / n
        # Naive: first two items as evidence for top aspect if present
        evidence = []
        for it in items[:2]:
            evidence.append({"url": it.get("url",""), "span_text": it.get("text","")[:140]})
        top_aspects = []
        # Fallback: one pseudo aspect if any exists
        if items:
            top_aspects.append({"aspect": "generic", "polarity": mean, "n": n, "evidence": evidence})
        return {
            "metrics": {"overall": {"sentiment_mean": mean, "n": n}},
            "top_aspects": top_aspects,
            "anomalies": [],
            "gaps": [],
            "actions": [],
            "confidence": 0.4 if n < 50 else 0.6
        }
```

## 📁 `providers/llm/google_free.py`

```python
import os
from typing import Dict, List
from tenacity import retry, stop_after_attempt, wait_exponential
from .base import LLMProvider

# NOTE: This is a placeholder stub. The coding agent should wire the real Google AI Labs client here.
# Must: keep prompts tiny; return JSON strictly. Use env var GOOGLE_LABS_API_KEY.

class GoogleFreeLLM(LLMProvider):
    def __init__(self, plan_model: str, interpret_model: str, max_tokens_out: int):
        self.key = os.getenv("GOOGLE_LABS_API_KEY", "")
        self.plan_model = plan_model
        self.interpret_model = interpret_model
        self.max_tokens_out = max_tokens_out

    @retry(stop=stop_after_attempt(2), wait=wait_exponential(min=0.5, max=2))
    def plan(self, question: str, window: Dict, entities: List[str], locales: List[str]) -> Dict:
        # Build minimal system prompt and call provider (pseudo)
        # Replace with actual Google call; ensure JSON only.
        # Fallback: delegate to NoopLocalLLM style if key missing.
        if not self.key:
            from .noop_local import NoopLocalLLM
            return NoopLocalLLM().plan(question, window, entities, locales)
        # PSEUDO IMPLEMENTATION → coding agent: replace with real client
        from .noop_local import NoopLocalLLM
        return NoopLocalLLM().plan(question, window, entities, locales)

    @retry(stop=stop_after_attempt(2), wait=wait_exponential(min=0.5, max=2))
    def interpret(self, enriched_payload: Dict, plan: Dict) -> Dict:
        if not self.key:
            from .noop_local import NoopLocalLLM
            return NoopLocalLLM().interpret(enriched_payload, plan)
        # PSEUDO IMPLEMENTATION → coding agent: replace with real client
        from .noop_local import NoopLocalLLM
        return NoopLocalLLM().interpret(enriched_payload, plan)
```

---

## 📁 `providers/sources/base.py`

```python
from typing import Dict, List

class SourceProvider:
    NAME: str = "base"
    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        """
        Returns:
        {
          "source": self.NAME,
          "query": " ".join(keywords),
          "time_window": time_window,
          "items": [common_item, ...],
          "limits": {"partial": bool, "notes": str}
        }
        """
        raise NotImplementedError
```

## 📁 `providers/sources/reddit_local.py`

```python
import json
from typing import Dict, List
from .base import SourceProvider

class RedditLocal(SourceProvider):
    NAME = "reddit"

    def __init__(self, fixture_path: str):
        self.fixture_path = fixture_path

    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        items = []
        with open(self.fixture_path, "r", encoding="utf-8") as f:
            for line in f:
                try:
                    rec = json.loads(line)
                except Exception:
                    continue
                txt = (rec.get("text") or "").lower()
                if all(k.lower() in txt for k in keywords[:3]):  # light filter
                    items.append(rec)
                if len(items) >= cap:
                    break
        return {
            "source": self.NAME,
            "query": " ".join(keywords),
            "time_window": time_window,
            "items": items,
            "limits": {"partial": False, "notes": "local fixture"}
        }
```

## 📁 `providers/sources/reviews_local.py`

```python
import json
from typing import Dict, List
from .base import SourceProvider

class ReviewsLocal(SourceProvider):
    NAME = "review"

    def __init__(self, fixture_path: str):
        self.fixture_path = fixture_path

    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        items = []
        with open(self.fixture_path, "r", encoding="utf-8") as f:
            for line in f:
                try:
                    rec = json.loads(line)
                except Exception:
                    continue
                txt = (rec.get("text") or "").lower()
                if any(k.lower() in txt for k in keywords[:5]):
                    items.append(rec)
                if len(items) >= cap:
                    break
        return {
            "source": self.NAME,
            "query": " ".join(keywords),
            "time_window": time_window,
            "items": items,
            "limits": {"partial": False, "notes": "local fixture"}
        }
```

## 📁 `providers/sources/social_local.py`

```python
import json
from typing import Dict, List
from .base import SourceProvider

class SocialLocal(SourceProvider):
    NAME = "social"

    def __init__(self, fixture_path: str):
        self.fixture_path = fixture_path

    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        items = []
        with open(self.fixture_path, "r", encoding="utf-8") as f:
            for line in f:
                try:
                    rec = json.loads(line)
                except Exception:
                    continue
                txt = (rec.get("text") or "").lower()
                if any(k.lower() in txt for k in keywords[:5]):
                    items.append(rec)
                if len(items) >= cap:
                    break
        return {
            "source": self.NAME,
            "query": " ".join(keywords),
            "time_window": time_window,
            "items": items,
            "limits": {"partial": False, "notes": "local fixture"}
        }
```

## 📁 `providers/sources/hashtags_local.py`

```python
import json
from typing import Dict, List
from .base import SourceProvider

class HashtagsLocal(SourceProvider):
    NAME = "hashtag"

    def __init__(self, fixture_path: str):
        self.fixture_path = fixture_path

    def fetch(self, keywords: List[str], time_window: Dict, cap: int, locales: List[str]) -> Dict:
        items = []
        with open(self.fixture_path, "r", encoding="utf-8") as f:
            for line in f:
                try:
                    rec = json.loads(line)
                except Exception:
                    continue
                txt = (rec.get("text") or "").lower()
                if any(k.lower() in txt for k in keywords[:5]):
                    items.append(rec)
                if len(items) >= cap:
                    break
        return {
            "source": self.NAME,
            "query": " ".join(keywords),
            "time_window": time_window,
            "items": items,
            "limits": {"partial": False, "notes": "local fixture"}
        }
```

---

## 📁 `providers/nlp/sentiment/base.py`

```python
class SentimentProvider:
    def score(self, text: str, lang: str) -> float:
        raise NotImplementedError
```

## 📁 `providers/nlp/sentiment/lexicon_vader.py`

```python
import math
from .base import SentimentProvider

# Zero-dep lightweight lexicon-ish sentiment:
NEG_WORDS = {"bad","terrible","awful","late","delay","broken","hate","angry"}
POS_WORDS = {"good","great","awesome","love","excellent","fast","happy","amazing"}

class LexiconSentiment(SentimentProvider):
    def score(self, text: str, lang: str) -> float:
        t = (text or "").lower()
        pos = sum(1 for w in POS_WORDS if w in t)
        neg = sum(1 for w in NEG_WORDS if w in t)
        raw = pos - neg
        # squash to [-1,1]
        return max(-1.0, min(1.0, raw / 5.0))
```

## 📁 `providers/nlp/aspect/base.py`

```python
from typing import List, Dict

class AspectProvider:
    def extract(self, text: str, lang: str) -> List[Dict]:
        raise NotImplementedError
```

## 📁 `providers/nlp/aspect/regex_rules.py`

```python
import re
from typing import List, Dict
from .base import AspectProvider

RULES = {
  "shipping": r"\b(ship(ping)?|delivery|delivered|arriv(ed|al))\b",
  "battery": r"\b(battery|charge|charging|mah|drain)\b",
  "support": r"\b(support|help|service|rma|refund|return)\b"
}

class RegexAspect(AspectProvider):
    def extract(self, text: str, lang: str) -> List[Dict]:
        spans = []
        for label, pat in RULES.items():
            m = re.search(pat, text or "", flags=re.I)
            if m:
                spans.append({"label": label, "span_start": m.start(), "span_end": m.end()})
        return spans
```

## 📁 `providers/nlp/aspect/llm_constrained.py`

```python
from typing import List, Dict
from .base import AspectProvider

# Uses the configured LLM provider through a passed-in handle (in enrichment/aspects.py)
class LLMConstrainedAspect(AspectProvider):
    def __init__(self, llm_client):
        self.llm = llm_client

    def extract(self, text: str, lang: str) -> List[Dict]:
        # For research mode: keep local regex as fallback to minimize tokens.
        from .regex_rules import RegexAspect
        spans = RegexAspect().extract(text, lang)
        return spans
```

## 📁 `providers/nlp/embedding/base.py`

```python
from typing import List
import numpy as np

class EmbeddingProvider:
    def embed(self, texts: List[str]) -> "np.ndarray":
        raise NotImplementedError
```

## 📁 `providers/nlp/embedding/dummy_hash.py`

```python
from typing import List
import numpy as np
import hashlib

DIM = 64

class DummyHashEmbedding:
    def embed(self, texts: List[str]) -> "np.ndarray":
        vecs = []
        for t in texts:
            h = hashlib.sha256((t or "").encode("utf-8")).digest()
            # map to DIM floats
            arr = np.frombuffer(h[:DIM], dtype=np.uint8).astype(np.float32)
            arr = (arr - 127.5) / 127.5
            vecs.append(arr)
        return np.vstack(vecs) if vecs else np.zeros((0, DIM), dtype=np.float32)
```

## 📁 `providers/nlp/toxicity/base.py`

```python
class ToxicityProvider:
    def score(self, text: str, lang: str) -> float:
        raise NotImplementedError
```

## 📁 `providers/nlp/toxicity/rule_fast.py`

```python
from .base import ToxicityProvider

BAD = {"idiot","stupid","dumb","hate","kill","trash"}

class RuleFastToxicity(ToxicityProvider):
    def score(self, text: str, lang: str) -> float:
        t = (text or "").lower()
        hits = sum(1 for w in BAD if w in t)
        return min(1.0, hits / 3.0)
```

## 📁 `enrichment/language_detect.py`

```python
from langdetect import detect
from typing import List, Dict

def lang_detect(items: List[Dict], allow: list[str]) -> List[Dict]:
    out = []
    for it in items:
        lang = it.get("lang")
        if not lang:
            try:
                lang = detect(it.get("text","")[:200])
            except Exception:
                lang = "xx"
        it["lang"] = lang
        if lang.split("-")[0] in [a.split("-")[0] for a in allow]:
            out.append(it)
    return out
```

## 📁 `enrichment/spam_toxicity.py`

```python
from typing import List, Dict
from providers.nlp.toxicity.base import ToxicityProvider

def spam_toxicity(items: List[Dict], tox_provider: ToxicityProvider, max_tox: float) -> List[Dict]:
    out = []
    for it in items:
        t = it.get("text","")
        score = tox_provider.score(t, it.get("lang","en"))
        it["toxicity"] = float(score)
        if score <= max_tox:
            out.append(it)
    return out
```

## 📁 `enrichment/bot_heuristics.py`

```python
from typing import List, Dict

def bot_heuristics(items: List[Dict]) -> List[Dict]:
    for it in items:
        author = it.get("author",{}) or {}
        handle = (author.get("handle") or "").lower()
        score = 0.0
        if any(x in handle for x in ["bot","promo","deal","newsfeed"]):
            score += 0.4
        if (it.get("engagement",{}).get("shares",0) == 0 and it.get("engagement",{}).get("comments",0) == 0):
            score += 0.2
        author["bot_score"] = min(1.0, max(0.0, score))
        it["author"] = author
        it["bot_score"] = author["bot_score"]
    return items
```

## 📁 `enrichment/dedup.py`

```python
from typing import List, Dict
import hashlib

def _hash_text(t: str) -> str:
    return hashlib.sha256((t or "").encode("utf-8")).hexdigest()

def dedup(items: List[Dict]) -> List[Dict]:
    seen = {}
    out = []
    for it in items:
        h = _hash_text(it.get("text",""))
        it["text_hash"] = h
        if h in seen:
            # merge engagement
            a = it.get("engagement",{}) or {}
            b = seen[h].get("engagement",{}) or {}
            b["likes"] = int(b.get("likes",0)) + int(a.get("likes",0))
            b["comments"] = int(b.get("comments",0)) + int(a.get("comments",0))
            b["shares"] = int(b.get("shares",0)) + int(a.get("shares",0))
            seen[h]["engagement"] = b
            continue
        seen[h] = it
        out.append(it)
    return out
```

## 📁 `enrichment/ner_link.py`

```python
# research-mode placeholder: pass-through with simple brand keyword tagging
from typing import List, Dict

def ner_link(items: List[Dict], entities: list[str]) -> List[Dict]:
    ents = [e.lower() for e in (entities or [])]
    for it in items:
        text = (it.get("text") or "").lower()
        hits = [e for e in ents if e in text]
        it["entities"] = hits
    return items
```

## 📁 `enrichment/aspects.py`

```python
from typing import List, Dict
from providers.nlp.aspect.base import AspectProvider

def aspects(items: List[Dict], provider: AspectProvider) -> List[Dict]:
    for it in items:
        it["aspects"] = provider.extract(it.get("text",""), it.get("lang","en")) or []
    return items
```

## 📁 `enrichment/sentiment.py`

```python
from typing import List, Dict
from providers.nlp.sentiment.base import SentimentProvider

def sentiment(items: List[Dict], provider: SentimentProvider) -> List[Dict]:
    for it in items:
        it["sentiment"] = float(provider.score(it.get("text",""), it.get("lang","en")))
    return items
```

## 📁 `enrichment/embeddings.py`

```python
from typing import List, Dict
from providers.nlp.embedding.base import EmbeddingProvider

def embeddings(items: List[Dict], provider: EmbeddingProvider) -> List[Dict]:
    texts = [it.get("text","") for it in items]
    mat = provider.embed(texts)
    for it, vec in zip(items, mat):
        it["vector"] = [float(x) for x in (vec.tolist() if hasattr(vec, "tolist") else vec)]
    return items
```

## 📁 `enrichment/topic_cluster.py`

```python
from typing import List, Dict, Tuple

def topic_cluster(items: List[Dict]) -> Tuple[List[Dict], Dict]:
    # research-mode: simple keyword bins from aspects
    bins = {}
    for it in items:
        labels = [a["label"] for a in (it.get("aspects") or [])]
        for lab in labels or ["misc"]:
            bins.setdefault(lab, 0)
            bins[lab] += 1
    aggregates = {"topic_bins": bins}
    return items, aggregates
```

## 📁 `orchestrator/validate.py`

```python
import jsonschema, json
from typing import Dict, Callable

def _validate(obj: Dict, schema: Dict):
    jsonschema.validate(instance=obj, schema=schema)

def validate_or_retry(make_call: Callable[[], Dict], schema: Dict, build_retry_prompt: Callable[[str], None], retries: int = 1) -> Dict:
    try:
        out = make_call()
        _validate(out, schema)
        return out
    except Exception as e:
        if retries <= 0:
            raise
        # Let caller reconfigure prompt/call if needed
        build_retry_prompt(str(e))
        out = make_call()
        _validate(out, schema)
        return out
```

## 📁 `orchestrator/planner.py`

```python
from typing import Dict, List
from providers.llm.base import LLMProvider
from .validate import validate_or_retry
import json, pathlib

PLAN_SCHEMA = json.loads(pathlib.Path("schemas/plan.json").read_text(encoding="utf-8"))

class Planner:
    def __init__(self, llm: LLMProvider, schema_retries: int = 1):
        self.llm = llm
        self.schema_retries = schema_retries

    def plan(self, question: str, window: Dict, entities: List[str], locales: List[str]) -> Dict:
        def call():
            return self.llm.plan(question, window, entities, locales)
        def on_err(errmsg: str):
            # the LLM provider should internally adjust prompt; here we just allow second attempt
            pass
        return validate_or_retry(call, PLAN_SCHEMA, on_err, retries=self.schema_retries)
```

## 📁 `orchestrator/interpreter.py`

```python
from typing import Dict
from providers.llm.base import LLMProvider
from .validate import validate_or_retry
import json, pathlib

FINDINGS_SCHEMA = json.loads(pathlib.Path("schemas/findings.json").read_text(encoding="utf-8"))

class Interpreter:
    def __init__(self, llm: LLMProvider, schema_retries: int = 1):
        self.llm = llm
        self.schema_retries = schema_retries

    def interpret(self, enriched_payload: Dict, plan: Dict) -> Dict:
        def call():
            return self.llm.interpret(enriched_payload, plan)
        def on_err(errmsg: str):
            pass
        return validate_or_retry(call, FINDINGS_SCHEMA, on_err, retries=self.schema_retries)
```

## 📁 `providers_registry.py`

```python
import yaml
from typing import Dict
from providers.llm.google_free import GoogleFreeLLM
from providers.llm.noop_local import NoopLocalLLM
from providers.sources.reddit_local import RedditLocal
from providers.sources.reviews_local import ReviewsLocal
from providers.sources.social_local import SocialLocal
from providers.sources.hashtags_local import HashtagsLocal
from providers.nlp.sentiment.lexicon_vader import LexiconSentiment
from providers.nlp.aspect.regex_rules import RegexAspect
from providers.nlp.aspect.llm_constrained import LLMConstrainedAspect
from providers.nlp.embedding.dummy_hash import DummyHashEmbedding
from providers.nlp.toxicity.rule_fast import RuleFastToxicity

def load_app_cfg(path="config/app.yaml") -> Dict:
    return yaml.safe_load(open(path,"r",encoding="utf-8"))

def make_llm(cfg: Dict):
    key = cfg["providers"]["llm"]
    if key == "google_free":
        return GoogleFreeLLM(
            plan_model=cfg["llm"]["plan_model"],
            interpret_model=cfg["llm"]["interpret_model"],
            max_tokens_out=cfg["llm"]["max_tokens_out"],
        )
    return NoopLocalLLM()

def make_sources(cfg: Dict):
    fixtures = cfg["fixtures"]
    return {
        "reddit": RedditLocal(fixtures["reddit"]),
        "review": ReviewsLocal(fixtures["review"]),
        "social": SocialLocal(fixtures["social"]),
        "hashtag": HashtagsLocal(fixtures["hashtag"]),
    }

def make_sentiment(cfg: Dict):
    return LexiconSentiment()

def make_aspect(cfg: Dict, llm):
    mode = cfg["providers"]["aspect"]
    if mode == "llm_constrained":
        return LLMConstrainedAspect(llm)
    return RegexAspect()

def make_embedding(cfg: Dict):
    return DummyHashEmbedding()

def make_toxicity(cfg: Dict):
    return RuleFastToxicity()
```

## 📁 `utils/weights.py`

```python
from typing import List, Dict
import math, datetime as dt

def recency_decay(ts_iso: str, now_iso: str, decay: float) -> float:
    try:
        t0 = dt.datetime.fromisoformat(ts_iso.replace("Z","+00:00"))
        t1 = dt.datetime.fromisoformat(now_iso.replace("Z","+00:00"))
        days = max(0.0, (t1 - t0).total_seconds() / 86400.0)
        return decay ** days
    except Exception:
        return 1.0

def engagement_clip(eng: Dict) -> float:
    likes = int(eng.get("likes",0))
    comments = int(eng.get("comments",0))
    shares = int(eng.get("shares",0))
    val = max(1.0, min(5.0, math.log1p(likes+comments+shares)))
    return float(val)

def apply_weights(items: List[Dict], cfg: Dict, now_iso: str) -> List[Dict]:
    base = cfg["by_source"]
    decay = float(cfg["recency_decay"])
    for it in items:
        w0 = float(base.get(it.get("source","social"), 0.8))
        w1 = recency_decay(it.get("timestamp",""), now_iso, decay)
        w2 = engagement_clip(it.get("engagement",{}) or {})
        b  = 1.0 - float(it.get("bot_score",0.0))
        it["weight"] = float(w0 * w1 * w2 * b)
    return items
```

## 📁 `orchestrator/pipeline.py`

```python
from typing import Dict, List
import datetime as dt

from providers_registry import (
    load_app_cfg, make_llm, make_sources, make_sentiment, make_aspect, make_embedding, make_toxicity
)
from orchestrator.planner import Planner
from orchestrator.interpreter import Interpreter

from enrichment.language_detect import lang_detect
from enrichment.spam_toxicity import spam_toxicity
from enrichment.bot_heuristics import bot_heuristics
from enrichment.dedup import dedup
from enrichment.ner_link import ner_link
from enrichment.aspects import aspects as aspects_step
from enrichment.sentiment import sentiment as sentiment_step
from enrichment.embeddings import embeddings as embeddings_step
from enrichment.topic_cluster import topic_cluster
from utils.weights import apply_weights

# storage will be wired in Part 3; here we define simple no-op placeholders to avoid import errors
class _NoStorage:
    def save_raw(self, batch): pass
    def save_enriched(self, items): pass
    def save_findings(self, findings): pass

_storage = _NoStorage()

def set_storage(storage_provider):  # called by main once storage is created
    global _storage
    _storage = storage_provider

def run(question: str, entities: List[str], locales: List[str], window: Dict) -> Dict:
    cfg = load_app_cfg()
    llm = make_llm(cfg)
    sources = make_sources(cfg)
    sent = make_sentiment(cfg)
    asp  = make_aspect(cfg, llm)
    emb  = make_embedding(cfg)
    tox  = make_toxicity(cfg)

    planner = Planner(llm, schema_retries=cfg["llm"]["schema_max_retries"])
    interpreter = Interpreter(llm, schema_retries=cfg["llm"]["schema_max_retries"])

    plan = planner.plan(question, window, entities, locales)

    enabled = plan["sampling_plan"]["sources"]
    capmap  = plan["sampling_plan"]["caps"]["per_source"]
    batches = []
    for src in enabled:
        prov = sources[src]
        batch = prov.fetch(plan["sampling_plan"]["keywords"], window, capmap.get(src, 50), locales)
        batches.append(batch)

    items = [it for b in batches for it in b.get("items",[])]
    items = lang_detect(items, allow=cfg["quality_gates"]["lang_allow"])
    items = spam_toxicity(items, tox, cfg["quality_gates"]["toxicity_max"])
    items = bot_heuristics(items)
    items = dedup(items)
    items = ner_link(items, entities)
    items = aspects_step(items, asp)
    items = sentiment_step(items, sent)
    items = embeddings_step(items, emb)
    items, aggregates = topic_cluster(items)

    now_iso = dt.datetime.utcnow().isoformat()+"Z"
    items = apply_weights(items, cfg["weights"], now_iso)

    enriched_payload = {"items": items, "aggregates": aggregates}
    findings = interpreter.interpret(enriched_payload, plan)

    _storage.save_raw({"batches": batches})
    _storage.save_enriched(items)
    _storage.save_findings(findings)
    return findings
```

## 📁 `providers/storage/base.py`

```python
from typing import Dict, List, Any

class StorageProvider:
    def save_raw(self, batch: Dict[str, Any]) -> None: ...
    def save_enriched(self, items: List[Dict[str, Any]]) -> None: ...
    def save_findings(self, findings: Dict[str, Any]) -> None: ...
```

## 📁 `providers/storage/sqlite_local.py`

```python
import os, json, datetime as dt
from typing import Dict, List, Any
from sqlalchemy import create_engine, text
from .base import StorageProvider

DDL = """
CREATE TABLE IF NOT EXISTS raw_batches (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts TEXT NOT NULL,
  source_counts TEXT NOT NULL,
  blob_path TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS enriched_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts TEXT NOT NULL,
  source TEXT,
  url TEXT,
  lang TEXT,
  sentiment REAL,
  weight REAL,
  aspects TEXT,
  entities TEXT
);
CREATE TABLE IF NOT EXISTS findings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts TEXT NOT NULL,
  payload TEXT NOT NULL
);
"""

class SQLiteStorage(StorageProvider):
    def __init__(self, sqlite_path: str, blobs_dir: str):
        self.sqlite_path = sqlite_path
        self.blobs_dir = blobs_dir
        os.makedirs(self.blobs_dir, exist_ok=True)
        self.engine = create_engine(f"sqlite:///{self.sqlite_path}")
        with self.engine.begin() as conn:
            for stmt in DDL.strip().split(";"):
                s = stmt.strip()
                if s:
                    conn.execute(text(s))

    def save_raw(self, batch: Dict[str, Any]) -> None:
        ts = dt.datetime.utcnow().isoformat() + "Z"
        # write blob
        pth = os.path.join(self.blobs_dir, f"raw_{ts.replace(':','-')}.json")
        with open(pth, "w", encoding="utf-8") as f:
            json.dump(batch, f, ensure_ascii=False)
        # counts by source
        counts = {}
        for b in batch.get("batches", []):
            src = b.get("source") or "unknown"
            counts[src] = counts.get(src, 0) + len(b.get("items", []))
        with self.engine.begin() as conn:
            conn.execute(
                text("INSERT INTO raw_batches (ts, source_counts, blob_path) VALUES (:ts,:c,:p)"),
                {"ts": ts, "c": json.dumps(counts), "p": pth}
            )

    def save_enriched(self, items: List[Dict[str, Any]]) -> None:
        ts = dt.datetime.utcnow().isoformat() + "Z"
        rows = []
        for it in items:
            rows.append({
                "ts": ts,
                "source": it.get("source"),
                "url": it.get("url"),
                "lang": it.get("lang"),
                "sentiment": float(it.get("sentiment", 0.0)),
                "weight": float(it.get("weight", 1.0)),
                "aspects": json.dumps(it.get("aspects", []), ensure_ascii=False),
                "entities": json.dumps(it.get("entities", []), ensure_ascii=False),
            })
        if not rows:
            return
        with self.engine.begin() as conn:
            conn.execute(text("""
                INSERT INTO enriched_items (ts, source, url, lang, sentiment, weight, aspects, entities)
                VALUES (:ts,:source,:url,:lang,:sentiment,:weight,:aspects,:entities)
            """), rows)

    def save_findings(self, findings: Dict[str, Any]) -> None:
        ts = dt.datetime.utcnow().isoformat() + "Z"
        payload = json.dumps(findings, ensure_ascii=False)
        with self.engine.begin() as conn:
            conn.execute(
                text("INSERT INTO findings (ts, payload) VALUES (:ts,:p)"),
                {"ts": ts, "p": payload}
            )
```

## 📁 `providers/storage/jsonl_only.py`

```python
import os, json, datetime as dt
from typing import Dict, List, Any
from .base import StorageProvider

class JSONLStorage(StorageProvider):
    def __init__(self, blobs_dir: str):
        self.dir = blobs_dir
        os.makedirs(self.dir, exist_ok=True)

    def _append(self, filename: str, obj: Any):
        p = os.path.join(self.dir, filename)
        with open(p, "a", encoding="utf-8") as f:
            f.write(json.dumps(obj, ensure_ascii=False) + "\n")

    def save_raw(self, batch: Dict[str, Any]) -> None:
        ts = dt.datetime.utcnow().strftime("%Y%m%d")
        self._append(f"raw_{ts}.jsonl", batch)

    def save_enriched(self, items: List[Dict[str, Any]]) -> None:
        ts = dt.datetime.utcnow().strftime("%Y%m%d")
        for it in items:
            self._append(f"enriched_{ts}.jsonl", it)

    def save_findings(self, findings: Dict[str, Any]) -> None:
        ts = dt.datetime.utcnow().strftime("%Y%m%d")
        self._append(f"findings_{ts}.jsonl", findings)
```

## 📁 `storage_registry.py`

```python
from typing import Dict
from providers.storage.sqlite_local import SQLiteStorage
from providers.storage.jsonl_only import JSONLStorage

def make_storage(cfg: Dict):
    key = cfg["providers"]["storage"]
    if key == "sqlite_local":
        return SQLiteStorage(cfg["storage"]["sqlite_path"], cfg["storage"]["blobs_dir"])
    return JSONLStorage(cfg["storage"]["blobs_dir"])
```

---

## 📁 `api/http_app.py`

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field
from typing import List, Dict, Any
import datetime as dt

from orchestrator.pipeline import run as run_pipeline
from storage_registry import make_storage
from providers_registry import load_app_cfg
from orchestrator.pipeline import set_storage as set_pipeline_storage

app = FastAPI(title="Sentiment Agent (Research Mode)")

class Window(BaseModel):
    from_: str = Field(alias="from")
    to: str

class RunBody(BaseModel):
    question: str
    entities: List[str]
    locales: List[str]
    window: Window

@app.on_event("startup")
def _startup():
    cfg = load_app_cfg()
    storage = make_storage(cfg)
    set_pipeline_storage(storage)

@app.post("/v1/insights/run")
def run_endpoint(body: RunBody) -> Dict[str, Any]:
    window = {"from": body.window.from_, "to": body.window.to}
    return run_pipeline(body.question, body.entities, body.locales, window)

@app.get("/healthz")
def healthz():
    return {"ok": True, "ts": dt.datetime.utcnow().isoformat() + "Z"}
```

---

## 📁 `tests/test_contracts.py`

```python
import json, pathlib
import jsonschema

COMMON = json.loads(pathlib.Path("schemas/common_item.json").read_text(encoding="utf-8"))
PLAN = json.loads(pathlib.Path("schemas/plan.json").read_text(encoding="utf-8"))
FIND = json.loads(pathlib.Path("schemas/findings.json").read_text(encoding="utf-8"))

def test_fixture_items_validate():
    for name in ["reddit","reviews","social","hashtags"]:
        p = pathlib.Path(f"tests/fixtures/{name}.jsonl")
        if not p.exists():
            continue
        with p.open("r", encoding="utf-8") as f:
            for line in f:
                obj = json.loads(line)
                jsonschema.validate(obj, COMMON)

def test_plan_and_findings_schema_examples():
    # Minimal dummy objects to assert schemas are usable
    plan = {
        "scope":{"question":"q","window":{"from":"2025-01-01T00:00:00Z","to":"2025-01-02T00:00:00Z"},"entities":[],"locales":["en-US"]},
        "sampling_plan":{"sources":["reddit"],"keywords":["q"],"caps":{"per_source":{"reddit":10},"overall":10},"freshness_hours":48},
        "quality_gates":{"lang_allow":["en"],"min_sample_per_source":{"reddit":1},"toxicity_max":0.9,"bot_max":0.9},
        "analysis_plan":{"models":["sentiment","aspect_extraction"],"weighting":{"by_source":{"reddit":0.9},"recency_decay":0.8},"baseline_window":{"from":"2024-12-01T00:00:00Z","to":"2024-12-31T00:00:00Z"}}
    }
    jsonschema.validate(plan, PLAN)

    findings = {
      "metrics":{},
      "top_aspects":[{"aspect":"shipping","polarity":-0.3,"n":10,"evidence":[{"url":"https://x","span_text":"..."}]}],
      "anomalies":[],
      "gaps":[],
      "actions":[],
      "confidence":0.5
    }
    jsonschema.validate(findings, FIND)
```

## 📁 `tests/test_pipeline_research.py`

```python
import datetime as dt
from orchestrator.pipeline import run, set_storage
from providers.storage.jsonl_only import JSONLStorage

def test_pipeline_runs_minimal(tmp_path):
    set_storage(JSONLStorage(str(tmp_path)))
    q = "What are people saying about shipping and battery?"
    entities = ["BrandX","ModelY"]
    locales = ["en-US"]
    window = {"from": (dt.datetime.utcnow()-dt.timedelta(days=7)).isoformat()+"Z",
              "to": dt.datetime.utcnow().isoformat()+"Z"}
    res = run(q, entities, locales, window)
    assert "metrics" in res and "confidence" in res
```

---

## 📁 `tests/fixtures/reddit.jsonl`

```json
{"id":"r1","url":"https://reddit.com/r/x/r1","timestamp":"2025-09-09T12:00:00Z","source":"reddit","text":"Shipping was late but battery life is great.","lang":"en","engagement":{"likes":15,"comments":4,"shares":1},"author":{"handle":"u_alex","is_org":false,"bot_score":0.0},"channel":{"name":"r/gadgets"},"meta":{}}
{"id":"r2","url":"https://reddit.com/r/x/r2","timestamp":"2025-09-10T09:00:00Z","source":"reddit","text":"I love the product but delivery took 2 weeks.","lang":"en","engagement":{"likes":8,"comments":1,"shares":0},"author":{"handle":"u_bob","is_org":false,"bot_score":0.0},"channel":{"name":"r/tech"},"meta":{}}
```

## 📁 `tests/fixtures/reviews.jsonl`

```json
{"id":"v1","url":"https://shop.example/rev/1","timestamp":"2025-09-08T08:00:00Z","source":"review","text":"Verified purchase. Battery holds 2 days. Shipping slow.","lang":"en","engagement":{"likes":0,"comments":0,"shares":0},"author":{"handle":"cust123","is_org":false,"bot_score":0.0},"channel":{"name":"productA"},"meta":{"rating":4}}
{"id":"v2","url":"https://shop.example/rev/2","timestamp":"2025-09-11T08:00:00Z","source":"review","text":"Customer support helpful, but delivery failed first time.","lang":"en","engagement":{"likes":0,"comments":0,"shares":0},"author":{"handle":"cust456","is_org":false,"bot_score":0.0},"channel":{"name":"productA"},"meta":{"rating":3}}
```

## 📁 `tests/fixtures/social.jsonl`

```json
{"id":"s1","url":"https://x.example/s1","timestamp":"2025-09-10T10:00:00Z","source":"social","text":"battery solid, shipping meh","lang":"en","engagement":{"likes":3,"comments":0,"shares":0},"author":{"handle":"@mike","is_org":false,"bot_score":0.0},"channel":{"name":"x"},"meta":{}}
```

## 📁 `tests/fixtures/hashtags.jsonl`

```json
{"id":"h1","url":"https://ig.example/h1","timestamp":"2025-09-10T13:00:00Z","source":"hashtag","text":"#BrandX shipping delay but love #ModelY battery","lang":"en","engagement":{"likes":20,"comments":2,"shares":1},"author":{"handle":"@lisa","is_org":false,"bot_score":0.0},"channel":{"name":"#BrandX"},"meta":{}}
```

---

## 📁 `main.py`

```python
import os, json, datetime as dt
from orchestrator.pipeline import run, set_storage
from providers_registry import load_app_cfg
from storage_registry import make_storage

if __name__ == "__main__":
    cfg = load_app_cfg()
    storage = make_storage(cfg)
    set_storage(storage)

    question = os.getenv("DEMO_QUESTION", "What are people saying about shipping and battery?")
    entities = os.getenv("DEMO_ENTITIES", "BrandX,ModelY").split(",")
    locales = os.getenv("DEMO_LOCALES", "en-US").split(",")
    window = {
        "from": os.getenv("DEMO_FROM", (dt.datetime.utcnow()-dt.timedelta(days=7)).isoformat()+"Z"),
        "to":   os.getenv("DEMO_TO", dt.datetime.utcnow().isoformat()+"Z")
    }

    findings = run(question, entities, locales, window)
    print(json.dumps(findings, ensure_ascii=False, indent=2))
```

---

## ✔️ Quick Start (local, zero cost)

1. Save all files as shown (keep paths).
2. `python -m venv .venv && source .venv/bin/activate`
3. `pip install -r requirements.txt` (or `pip install -e .` with `pyproject.toml`)
4. Run CLI: `python main.py`
5. Or start API: `uvicorn api.http_app:app --reload --port 8080`
6. Test: `pytest -q`