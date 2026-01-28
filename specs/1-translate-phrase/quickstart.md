# Quickstart: Sanskrit Name Translator

**For**: Developers implementing the Sanskrit name translation CLI  
**Phase**: 1 (Post-design, pre-implementation)  
**Status**: Ready for Phase 2 implementation tasks

---

## Project Overview

A Python 3.11+ CLI tool that translates English phrases to Sanskrit names using Azure AI Foundry LLM. Supports caching, verbose logging, and multiple output formats.

**Example Usage**:
```bash
# Basic translation
$ cli translate "flowing river"
{
  "english_input": "flowing river",
  "sanskrit_name": "नदी",
  "meaning": "Water in motion; represents continuous change and life force.",
  "transliteration": "nadi",
  "source": "api",
  "created_at": "2026-01-28T10:30:45.123Z"
}

# Human-readable format
$ cli translate --format text "warrior of truth"
Sanskrit Name: सत्य योद्धा (satya yoddha)
Meaning: One who defends truth; embodies justice and righteousness.

# Clear cache
$ cli translate --flush-cache
Cache cleared (removed ~/.sanskrit_translator/cache.json)

# Verbose mode (includes structured logs to stderr)
$ cli translate --verbose "flowing river"
```

---

## Local Development Setup

### 1. Prerequisites

- **Python 3.11+** (check: `python3 --version`)
- **Azure CLI** (`az` command available; check: `az --version`)
- **Poetry** (Python dependency manager; check: `poetry --version`)

### 2. Clone & Install

```bash
# Clone repository
git clone <repo-url>
cd spec2

# Install dependencies (Poetry creates virtual env automatically)
poetry install

# Verify installation
poetry run python -c "import click; print(f'Click version: {click.__version__}')"
```

### 3. Azure Setup

```bash
# Authenticate with Azure (one-time per machine)
az login

# Set environment variables for Azure AI Foundry
export AZURE_ENDPOINT="https://your-resource.openai.azure.com/"
export AZURE_MODEL_NAME="gpt-4"  # or "gpt-35-turbo"

# Verify credentials are accessible
az account show  # Should display current Azure account
```

**Tip**: Save env vars in `.env` file (excluded from git):
```bash
# .env
AZURE_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_MODEL_NAME=gpt-4
```

Then load: `source .env` (or `poetry` auto-loads from `.env` if using `python-dotenv`).

### 4. Test the Installation

```bash
# Run the translator
poetry run python -m src.cli translate "flowing river"

# Or create an alias for convenience
alias translate='poetry run python -m src.cli translate'
translate "flowing river"
```

---

## Project Structure

```
src/
├── __init__.py
├── cli.py                      # Main CLI entry point (@click.command)
├── models.py                   # Pydantic models (TranslationRequest, Response, etc.)
├── config.py                   # Configuration (env var loading)
├── services/
│   ├── __init__.py
│   ├── translator.py           # Core translation logic (LLM calls + retry)
│   ├── cache.py                # Cache management (file I/O, normalization)
│   └── logger.py               # Structured JSON logging to stderr
├── prompts/
│   └── translation_prompt.py   # LLM prompt templates

tests/
├── __init__.py
├── fixtures/
│   ├── approved_translations.json  # 20-30 pre-approved phrases (TEST DATA)
│   └── sample_responses.json       # Mock LLM responses
├── unit/
│   ├── test_translator.py          # Schema validation, error handling
│   ├── test_cache.py               # Cache read/write, normalization
│   ├── test_models.py              # Pydantic model validation
│   └── test_logger.py              # JSON log format validation
├── integration/
│   ├── test_cli.py                 # CLI argument parsing, output formatting
│   ├── test_end_to_end.py          # Full workflow (CLI → cache/API → output)
│   └── test_azure_integration.py   # Azure API integration (mocked)
└── contract/
    └── test_schemas.py             # Schema compliance vs. fixture

contracts/                     # OpenAPI/JSON schema definitions
├── translation-response.schema.json
├── llm-request.schema.json
└── cache-entry.schema.json

scripts/
├── setup_env.sh               # Initialize env, create cache dir
├── run_tests.sh               # Run tests with coverage report
└── setup_fixtures.sh          # Create approved_translations.json

pyproject.toml                 # Poetry config + dependencies
poetry.lock                    # Locked versions (committed to git)
.env.example                   # Template for env vars (checked in)
```

---

## Development Workflow

### 1. Before You Start

Ensure all environment is set up:
```bash
poetry install
source .env  # or export AZURE_ENDPOINT, AZURE_MODEL_NAME
az login     # verify Azure credentials
```

### 2. Writing Code (Test-First per Constitution)

**Step 1: Write test first**
```python
# tests/unit/test_translator.py
def test_schema_validation_rejects_missing_meaning():
    """TranslationResponse validation fails if 'meaning' field missing."""
    malformed_response = {
        "english_input": "river",
        "sanskrit_name": "नदी",
        # missing: "meaning", "transliteration"
    }
    with pytest.raises(ValidationError):
        TranslationResponse(**malformed_response)
```

**Step 2: Run test (RED)**
```bash
poetry run pytest tests/unit/test_translator.py::test_schema_validation_rejects_missing_meaning -v
# FAILED tests/unit/test_translator.py::test_schema_validation_rejects_missing_meaning
```

**Step 3: Implement code (GREEN)**
```python
# src/models.py
from pydantic import BaseModel, Field

class TranslationResponse(BaseModel):
    english_input: str
    sanskrit_name: str
    meaning: str = Field(min_length=10, max_length=500)
    transliteration: str
    source: str  # "api" or "cache"
    created_at: datetime
```

**Step 4: Run test again (GREEN)**
```bash
poetry run pytest tests/unit/test_translator.py::test_schema_validation_rejects_missing_meaning -v
# PASSED tests/unit/test_translator.py::test_schema_validation_rejects_missing_meaning
```

### 3. Running Tests

```bash
# Run all tests with coverage
poetry run pytest --cov=src tests/ --cov-report=term-missing

# Run specific test file
poetry run pytest tests/unit/test_cache.py -v

# Run tests matching pattern
poetry run pytest -k "cache" -v

# Run with detailed output (useful for debugging)
poetry run pytest tests/unit/test_translator.py -vv -s
```

**Coverage Gate**: Must reach 80%+ on `src/` (constitution requirement)
```bash
# Check coverage report
poetry run pytest --cov=src --cov-report=html
# Open htmlcov/index.html in browser
```

### 4. Testing with Mock Azure API

In tests, mock Azure calls to avoid hitting real API:

```python
# tests/unit/test_translator.py
from unittest.mock import patch, MagicMock

@patch('src.services.translator.ChatCompletionsClient')
def test_translator_handles_api_timeout(mock_client):
    """Translator retries on timeout."""
    # Setup mock to raise timeout on first call, succeed on retry
    mock_client.return_value.complete.side_effect = [
        TimeoutError("API timeout"),
        {"choices": [{"message": {"content": '{"english_input": "...", ...'}}]}
    ]
    
    result = translate("flowing river")
    assert result.source == "api"
    assert mock_client.return_value.complete.call_count == 2  # Called twice (retry)
```

### 5. Debugging & Logging

```bash
# Enable verbose logging
export VERBOSE=true
poetry run python -m src.cli translate "flowing river" --verbose

# Check logs in stderr (structured JSON)
# Example: {"timestamp": "2026-01-28T10:30:45.123Z", "level": "INFO", "message": "Cache hit", "phrase": "flowing river"}
```

---

## Key Design Decisions (from research.md & data-model.md)

| Decision | Why | Reference |
|----------|-----|-----------|
| **CLI Framework: click** | Lightweight, Pythonic, excellent help messages | research.md #2 |
| **Azure SDK: azure-ai-inference** | Official, supports `az login` credential sharing | research.md #1 |
| **Schema Validation: Pydantic v2** | Runtime validation, excellent error messages, JSON serialization | research.md #3 |
| **Cache: File-based JSON** | Simple, debuggable, no external DB, atomic writes | research.md #4 |
| **Logging: python-json-logger** | Structured logs for observability, parseable by tools | research.md #5 |
| **Retry: Exponential backoff** | Standard pattern, prevents overwhelming API (3 retries, max 5s) | research.md #6 |
| **Cache Key: Lowercase + trim** | Improves hit rate in interactive scenarios (US2) | data-model.md: Constraints |
| **Meaning: 1-2 sentences max** | Balances completeness with response size (spec clarification) | data-model.md: Constraints |

---

## Common Development Tasks

### Add a New CLI Flag

```python
# src/cli.py
@click.command()
@click.argument('phrase')
@click.option('--format', default='json', help='Output format')
@click.option('--no-cache', is_flag=True, help='Skip cache, always call API')  # NEW
def translate(phrase, format, no_cache):
    """Translate phrase to Sanskrit name."""
    if no_cache:
        # Force API call, skip cache
        response = translator.translate(phrase, use_cache=False)
    else:
        response = translator.translate(phrase)
    ...
```

### Update the LLM Prompt

```python
# src/prompts/translation_prompt.py
TRANSLATION_PROMPT_V2 = """
Translate the following English phrase to a Sanskrit name.
Add cultural context if relevant (e.g., mythology, philosophy).

English phrase: "{phrase}"

Respond ONLY with valid JSON:
{{
  "english_input": "{phrase}",
  "sanskrit_name": "<Sanskrit name>",
  "meaning": "<1-2 sentences including cultural context>",
  "transliteration": "<Roman script>"
}}
"""
```

**Before deploying new prompt**: Test against approved_translations.json fixture; ensure 95%+ still match.

### Add a Test for a New Edge Case

```python
# tests/unit/test_translator.py
def test_translator_handles_phrase_with_numbers():
    """Translator accepts numbers in phrase (e.g., '5-fold path')."""
    response = translate("5-fold path")
    assert response.english_input == "5-fold path"
    assert response.sanskrit_name  # Should be non-empty
```

---

## Troubleshooting

### "Not authenticated. Please run: az login"

**Error**: CLI fails with auth error

**Fix**:
```bash
az login  # Authenticate with Azure
az account show  # Verify login success
```

### "Unable to reach translation service"

**Error**: API call fails (timeout, network error)

**Debug**:
```bash
# Check Azure endpoint is valid
echo $AZURE_ENDPOINT

# Check network connectivity
curl -I https://$(echo $AZURE_ENDPOINT | cut -d/ -f3)

# Run with verbose logging
poetry run python -m src.cli translate "test" --verbose 2>&1 | grep -i error
```

### Cache file corrupted

**Error**: JSON parse error when reading cache

**Fix**:
```bash
# Backup old cache
mv ~/.sanskrit_translator/cache.json ~/.sanskrit_translator/cache.json.backup

# Clear cache
poetry run python -m src.cli translate --flush-cache

# Try again
poetry run python -m src.cli translate "flowing river"
```

### Test coverage below 80%

**Error**: `AssertionError: coverage below 80%`

**Debug**:
```bash
# Generate HTML coverage report
poetry run pytest --cov=src --cov-report=html

# Open in browser
open htmlcov/index.html

# Find uncovered lines (marked in red)
# Add tests for those code paths
```

---

## Approved Test Fixture (20-30 Phrases)

These phrases are pre-approved and should pass accuracy tests (SC-005):

```json
[
  {
    "english_input": "flowing river",
    "approved_sanskrit_name": "नदी",
    "approved_meaning": "Water in motion; represents continuous change and the life force of nature.",
    "approved_transliteration": "nadi"
  },
  {
    "english_input": "warrior of truth",
    "approved_sanskrit_name": "सत्य योद्धा",
    "approved_meaning": "One who defends truth and justice; embodies righteousness and courage.",
    "approved_transliteration": "satya yoddha"
  },
  ...
]
```

**To add more phrases**:
1. Submit phrase + expected Sanskrit name + meaning to domain expert (Sanskrit scholar)
2. Get written approval (email or GitHub issue)
3. Add to `tests/fixtures/approved_translations.json`
4. Run accuracy tests: `poetry run pytest tests/contract/test_schemas.py -k accuracy`

---

## Next Steps (Phase 2 Implementation)

→ See [specs/1-translate-phrase/plan.md](plan.md) for Phase 2 tasks

Tasks will be generated by `/speckit.tasks` command and include:
- **Task 1**: Core translator service (translator.py)
- **Task 2**: Cache layer (cache.py)
- **Task 3**: CLI interface (cli.py)
- **Task 4**: Error handling & logging
- **Task 5**: Test suite (unit, integration, contract)
- **Task 6**: Documentation

Each task includes:
- Acceptance criteria from feature spec
- Links to relevant test files
- Architecture guidance (from design docs)
- Estimated LOC/complexity

---

## Resources

- **Feature Specification**: [specs/1-translate-phrase/spec.md](spec.md)
- **Research & Best Practices**: [specs/1-translate-phrase/research.md](research.md)
- **Data Models**: [specs/1-translate-phrase/data-model.md](data-model.md)
- **Contract Schemas**: [specs/1-translate-phrase/contracts/](contracts/)
- **Constitution**: [.specify/memory/constitution.md](../../.specify/memory/constitution.md)

---

## Questions or Issues?

- **For implementation questions**: Check research.md & data-model.md
- **For test setup issues**: See "Troubleshooting" section above
- **For Azure configuration**: Run `az login --help` or check [Azure CLI docs](https://learn.microsoft.com/cli/azure)
