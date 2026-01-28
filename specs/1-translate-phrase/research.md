# Research: Translate English Phrase to Sanskrit Name

**Phase**: 0 (Research)  
**Date**: 2026-01-28  
**Input**: Implementation Plan requirements + Constitution principles  
**Output**: Technology decisions, best practices, patterns for Phase 1 design

---

## 1. Azure AI Foundry Integration

### Decision: `azure-ai-inference` client library for LLM calls

**Rationale**: Official Microsoft SDK for Azure AI Foundry; handles authentication via `azure-identity` (supports CLI credential sharing); built-in retries; well-documented.

**Alternatives Considered**:
- ❌ OpenAI SDK: Would require separate API key management; less Azure integration
- ❌ Direct HTTP calls: Lower-level, more error-prone, authentication complexity
- ✅ `azure-ai-inference`: Aligns with constitution (Azure platform, externalized secrets)

**Implementation Pattern**:
```python
from azure.ai.inference import ChatCompletionsClient
from azure.identity import AzureCliCredential

# Credentials via 'az login' - no hardcoded keys
client = ChatCompletionsClient(
    endpoint=os.getenv("AZURE_ENDPOINT"),
    credential=AzureCliCredential()
)
```

**Best Practice**: Cache the credential object; don't re-authenticate per request.

---

## 2. Python CLI Framework

### Decision: `click` for CLI argument parsing

**Rationale**: Lightweight, standard in Python community; excellent help/error messages; decorators for commands/options; built-in validation.

**Alternatives Considered**:
- ❌ argparse: More verbose, harder to extend
- ❌ typer: Newer, adds FastAPI complexity (out of scope for CLI-only)
- ✅ `click`: Mature, Pythonic, perfect for CLI tools

**Implementation Pattern**:
```python
import click

@click.command()
@click.argument('phrase')
@click.option('--format', type=click.Choice(['json', 'text']), default='json')
@click.option('--verbose', is_flag=True, help='Enable verbose logging')
def translate(phrase, format, verbose):
    """Translate English phrase to Sanskrit name."""
    # implementation
```

**Best Practice**: Use `click.echo()` for stdout, `click.echo(msg, err=True)` for stderr.

---

## 3. Request/Response Schema Validation

### Decision: `pydantic` v2 for schema validation

**Rationale**: Runtime validation of LLM responses against expected schema; clear error messages; JSON serialization built-in; widely adopted.

**Alternatives Considered**:
- ❌ JSONSchema library: Verbose, harder to integrate with business logic
- ❌ `dataclasses`: No validation; requires manual checks
- ✅ `pydantic` v2: Fast (Rust-based), comprehensive, excellent DX

**Implementation Pattern**:
```python
from pydantic import BaseModel, Field

class TranslationResponse(BaseModel):
    english_input: str
    sanskrit_name: str
    meaning: str  # 1-2 sentences per spec
    transliteration: str
    
    model_config = ConfigDict(strict=True)  # Reject extra fields

# Validate LLM response
response_data = json.loads(llm_response)
validated = TranslationResponse(**response_data)
```

**Best Practice**: Use `model_validate()` with error handling; log validation failures with full context.

---

## 4. File-Based Caching

### Decision: JSON file at `~/.sanskrit_translator/cache.json` with atomic writes

**Rationale**: No external DB needed (per constitution); human-readable for debugging; atomic writes prevent corruption; simple key lookup.

**Alternatives Considered**:
- ❌ SQLite: Overkill for MVP; adds dependency
- ❌ In-memory only: Loses cache across sessions
- ❌ Redis: Requires daemon; breaks offline-first principle
- ✅ File-based JSON: Simple, debuggable, atomic

**Implementation Pattern**:
```python
import json
from pathlib import Path

CACHE_DIR = Path.home() / ".sanskrit_translator"
CACHE_FILE = CACHE_DIR / "cache.json"

def write_cache(key: str, value: dict):
    """Atomic write to prevent corruption."""
    CACHE_DIR.mkdir(parents=True, exist_ok=True)
    temp_file = CACHE_FILE.with_suffix('.tmp')
    with open(temp_file, 'w') as f:
        json.dump({key: value}, f)
    temp_file.replace(CACHE_FILE)  # Atomic rename

def read_cache(key: str) -> dict | None:
    """Read from cache; validate structure."""
    if not CACHE_FILE.exists():
        return None
    with open(CACHE_FILE, 'r') as f:
        cache = json.load(f)
    return cache.get(key)
```

**Cache Key Normalization**: `key = phrase.lower().strip()`

**Performance**: File I/O is fast for small caches (<100MB); JSON parsing negligible for <1000 entries.

**Best Practice**: Lock file or version number to handle concurrent writes (future enhancement).

---

## 5. Structured JSON Logging

### Decision: `python-json-logger` or `structlog` with stderr output

**Rationale**: Constitution requires structured logs (timestamp, level, message, context); JSON format enables log aggregation tools; `--verbose` flag controls output.

**Alternatives Considered**:
- ❌ stdlib logging: Text-based, harder to parse
- ❌ Simple print(): No structure, no timestamp
- ✅ JSON logging: Meets observability principle; parseable by external systems

**Implementation Pattern**:
```python
import logging
import json
from pythonjsonlogger import jsonlogger

def setup_logging(verbose: bool = False):
    """Setup JSON logging to stderr."""
    logger = logging.getLogger(__name__)
    handler = logging.StreamHandler(sys.stderr)
    
    formatter = jsonlogger.JsonFormatter()
    handler.setFormatter(formatter)
    logger.addHandler(handler)
    logger.setLevel(logging.DEBUG if verbose else logging.INFO)
    
    return logger

# Usage
logger.info("Translation completed", extra={
    "phrase": phrase,
    "cache_hit": True,
    "duration_ms": 15
})
```

**Best Practice**: Use `extra={}` dict for context; never log sensitive data (API keys, auth tokens).

---

## 6. Error Handling & Retry Logic

### Decision: Exponential backoff (3 retries, max 5 seconds) for transient failures

**Rationale**: Constitution requires retry logic; exponential backoff prevents overwhelming API; 3 retries balances latency vs. reliability; max 5s total prevents hanging.

**Alternatives Considered**:
- ❌ No retries: Fails on transient network blips
- ❌ Linear backoff: Inefficient under load
- ✅ Exponential backoff: Industry standard (AWS, GCP, Azure SDKs)

**Implementation Pattern**:
```python
import tenacity

@tenacity.retry(
    wait=tenacity.wait_exponential(multiplier=1, min=1, max=5),
    stop=tenacity.stop_after_attempt(3),
    retry=tenacity.retry_if_exception_type((ConnectionError, TimeoutError))
)
def call_llm(phrase: str) -> dict:
    """Call Azure AI Foundry with retry."""
    # LLM API call
    pass
```

**Mapping to HTTP status codes**:
- Retry: 429 (rate limit), 503 (service unavailable), timeout
- Don't retry: 400 (bad request), 401 (auth), 404 (not found)

**Best Practice**: Log retry attempts with attempt number and backoff time.

---

## 7. Azure Authentication Best Practice

### Decision: Use `AzureCliCredential` to share credentials from `az login`

**Rationale**: Users authenticate once; no long-lived tokens in app; aligns with Azure CLI ecosystem; clear error if not authenticated.

**Alternatives Considered**:
- ❌ API key in env var: Less secure, manual rotation burden
- ❌ Service Principal: Requires credential file; overhead for CLI users
- ✅ Azure CLI credential: Convenient, secure, leverages existing auth

**Implementation Pattern**:
```python
from azure.identity import AzureCliCredential
from azure.core.exceptions import ClientAuthenticationError

def get_azure_client():
    """Get authenticated client; fail with clear message if not logged in."""
    try:
        credential = AzureCliCredential()
        client = ChatCompletionsClient(
            endpoint=os.getenv("AZURE_ENDPOINT"),
            credential=credential
        )
        return client
    except ClientAuthenticationError:
        raise SystemExit(
            "❌ Not authenticated. Please run: az login\n"
            "   Then try your command again."
        )
```

**Error Message**: Clear, actionable; directs user to `az login`.

---

## 8. LLM Prompt Engineering

### Decision: Structured prompt with JSON output specification

**Rationale**: Forces LLM to produce consistent JSON; reduces parsing errors; enables schema validation.

**Alternatives Considered**:
- ❌ Natural language prompt: Unpredictable output format
- ❌ Simple instruction: May hallucinate extra fields
- ✅ JSON-format prompt: Consistent, parseable

**Prompt Template**:
```python
TRANSLATION_PROMPT = """
Translate the following English phrase to a Sanskrit name.

English phrase: "{phrase}"

Respond ONLY with valid JSON in this exact format (no markdown, no extra text):
{{
  "english_input": "{phrase}",
  "sanskrit_name": "<Sanskrit name in Devanagari script>",
  "meaning": "<1-2 sentence meaning capturing Sanskrit root and English interpretation>",
  "transliteration": "<Romanized transliteration (IAST or similar)>"
}}

Constraints:
- meaning must be 1-2 sentences max
- transliteration should use IAST standard
- all fields must be present
"""
```

**Best Practice**: Keep prompt concise; test with diverse phrases; version prompts in comments.

---

## 9. Testing Strategy (Constitution Principle III)

### Framework: pytest + pytest-cov for TDD

**Test Structure** (from plan.md):
- **Unit tests**: translator.py (schema validation), cache.py (file I/O), models.py (Pydantic)
- **Integration tests**: End-to-end flows (CLI → cache/API → output)
- **Contract tests**: Schemas vs. approved test fixture (20-30 phrases)

**Coverage Target**: 80%+ (constitution requirement)

**Best Practices**:
- Write tests FIRST; then implement (TDD)
- Mock Azure API calls in unit/integration tests
- Use approved_translations.json fixture for accuracy tests
- Test edge cases: empty input, special characters, rate limiting, network timeouts

**Example Test**:
```python
def test_schema_validation_rejects_missing_field():
    """Malformed LLM response rejected with clear error."""
    malformed = {"english_input": "river", "sanskrit_name": "Nadi"}  # missing meaning, transliteration
    with pytest.raises(ValidationError) as exc_info:
        TranslationResponse(**malformed)
    assert "meaning" in str(exc_info.value)

def test_cache_key_normalization():
    """Different whitespace/case → same cache key."""
    assert normalize_cache_key("Flowing River") == normalize_cache_key("  flowing river  ")
```

---

## 10. Dependency Management

### Decision: Poetry for dependency pinning & reproducibility

**Rationale**: Constitution requires pinned versions; Poetry provides lock file; deterministic installs; standard in Python.

**Dependencies** (from plan.md):
```
python = "^3.11"
click = "^8.1.0"           # CLI framework
azure-identity = "^1.14"   # Azure CLI credential
azure-ai-inference = "^1.0"  # LLM client
pydantic = "^2.5"          # Schema validation
python-json-logger = "^2.0" # JSON logging
tenacity = "^8.2"          # Retry logic
pytest = "^7.4"            # Testing
pytest-cov = "^4.1"        # Coverage measurement
```

**Best Practice**: Pin major.minor; allow patch updates (^version notation).

---

## 11. Configuration Management

### Decision: Environment variables only (no config files for MVP)

**Rationale**: Simple, CLI-friendly, aligns with 12-factor app principles.

**Required env vars**:
```bash
AZURE_ENDPOINT=https://your-azure-resource.openai.azure.com/
AZURE_MODEL_NAME=gpt-4  # or gpt-35-turbo
```

**Optional env vars**:
```bash
SANSKRIT_CACHE_DIR=~/.sanskrit_translator  # defaults to home dir
VERBOSE=true  # enables debug logging (overridden by --verbose flag)
```

**Validation**: Fail fast if required vars missing; clear error messages.

---

## Summary: Research Findings

| Area | Decision | Status |
|------|----------|--------|
| LLM Provider | `azure-ai-inference` + `AzureCliCredential` | ✅ Confirmed |
| CLI Framework | `click` | ✅ Confirmed |
| Schema Validation | `pydantic` v2 | ✅ Confirmed |
| Cache Storage | File-based JSON (atomic writes) | ✅ Confirmed |
| Logging | `python-json-logger` to stderr | ✅ Confirmed |
| Retry Logic | Exponential backoff (3x, max 5s) | ✅ Confirmed |
| Authentication | `AzureCliCredential` (share `az login`) | ✅ Confirmed |
| Prompt Format | Structured JSON template | ✅ Confirmed |
| Testing | pytest + 80% coverage gate | ✅ Confirmed |
| Dependencies | Poetry with pinned versions | ✅ Confirmed |

---

## Next Action

→ Proceed with **Phase 1: Design** (`/speckit.plan` → generates `data-model.md`, `contracts/`, `quickstart.md`)
