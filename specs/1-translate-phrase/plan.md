# Implementation Plan: Translate English Phrase to Sanskrit Name

**Branch**: `1-translate-phrase` | **Date**: 2026-01-28 | **Spec**: [specs/1-translate-phrase/spec.md](../../specs/1-translate-phrase/spec.md)  
**Input**: Feature specification from `/specs/1-translate-phrase/spec.md`  
**Status**: Phase 0 - Research Initiated

## Summary

Build a Python 3.11+ CLI application that translates English phrases to Sanskrit names using Azure AI Foundry LLM. MVP focuses on single-phrase translation (P1) with optional caching (P2) and error handling (P2). Users authenticate via `az login`; responses validated against JSON schema; file-based cache with manual invalidation via `--flush-cache` command. Accuracy measured against pre-approved test fixture (20-30 phrases).

## Technical Context

**Language/Version**: Python 3.11+ (aligned with constitution, modern stdlib features)  
**Primary Dependencies**: 
- `click` (CLI framework - lightweight, built-in help/validation)
- `azure-identity` (Azure CLI credential sharing via `az login`)
- `azure-ai-inference` (Azure AI Foundry client library)
- `pydantic` (request/response schema validation)
- `pytest` (testing - constitution requires TDD & 80% coverage)
- `pytest-cov` (coverage measurement)

**Storage**: File-based cache (JSON) at `~/.sanskrit_translator/cache.json` (no external DB required for MVP)  
**Testing**: pytest + pytest-cov with unit/integration/contract test separation  
**Target Platform**: Linux/macOS CLI (scriptable, supports shell piping stdin/stdout/stderr)  
**Project Type**: Single project (CLI-only, no web/mobile components)  
**Performance Goals**: <2s for cached, <5s for API calls (per SC-001)  
**Constraints**: <100ms cache lookup (per US2); 80%+ code coverage (per constitution); retry on transient failures (3x exponential backoff)  
**Scale/Scope**: MVP ~500-800 LOC; test fixture 20-30 phrases; no concurrency in Phase 1 (SC-002 deferred to P2)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Verification |
|-----------|--------|--------------|
| **I. CLI-First** | ✅ PASS | CLI entry point via `click`; stdin/args input; JSON + text output to stdout; errors to stderr |
| **II. LLM Integration** | ✅ PASS | Azure AI Foundry with explicit prompt; JSON schema validation (pydantic); env vars for endpoint/model |
| **III. Test-First (NON-NEGOTIABLE)** | ✅ PASS | Plan includes test fixtures, test directory structure, pytest setup, 80% coverage gate |
| **IV. Caching & Performance** | ✅ PASS | File-based cache with normalization (lowercase, trim); <100ms lookup; manual `--flush-cache` |
| **V. Error Handling & Observability** | ✅ PASS | Structured JSON logging, verbose flag, stderr for errors, retry logic (3x exponential backoff) |
| **Platform: Azure serverless** | ⚠️ CLARIFY | CLI deployment model confirmed (local); serverless deployment deferred to Phase 2 (P3) |
| **Secrets Management** | ✅ PASS | Azure CLI credential cache (no env vars for secrets); endpoints/model names only via env |

**Gate Result**: 🟢 **PASS** - Proceed with Phase 0 research.

## Project Structure

### Documentation (this feature)

```text
specs/1-translate-phrase/
├── spec.md              # Feature specification (DONE)
├── plan.md              # This file
├── research.md          # Phase 0 output (TO DO)
├── data-model.md        # Phase 1 output (TO DO)
├── quickstart.md        # Phase 1 output (TO DO)
├── contracts/           # Phase 1 output (TO DO)
│   ├── llm-request.schema.json
│   ├── llm-response.schema.json
│   └── cache-entry.schema.json
└── checklists/
    └── requirements.md
```

### Source Code (repository root)

```text
src/
├── __init__.py
├── cli.py                   # Main CLI entry point (click app)
├── models.py                # Pydantic models for request/response schemas
├── services/
│   ├── __init__.py
│   ├── translator.py        # Core translation logic (LLM calls)
│   ├── cache.py             # Cache management (file-based JSON)
│   └── logger.py            # Structured JSON logging
├── config.py                # Configuration (env vars)
└── prompts/
    └── translation_prompt.py # LLM prompt templates

tests/
├── __init__.py
├── fixtures/
│   ├── approved_translations.json   # Test fixture (20-30 phrases)
│   └── sample_responses.json        # Mock LLM responses for unit tests
├── unit/
│   ├── test_translator.py           # Translation logic, schema validation
│   ├── test_cache.py                # Cache reads, writes, normalization
│   ├── test_models.py               # Pydantic model validation
│   └── test_logger.py               # Logging format validation
├── integration/
│   ├── test_cli.py                  # CLI argument parsing, output formatting
│   ├── test_end_to_end.py           # Full workflow (CLI → cache/API → output)
│   └── test_azure_integration.py    # Azure AI Foundry API integration (mocked for tests)
└── contract/
    └── test_schemas.py              # Schema compliance tests vs fixtures

scripts/
├── setup_env.sh                     # Local dev setup (create cache dir, env vars)
├── run_tests.sh                     # Run test suite with coverage
└── setup_fixtures.sh                # Initialize approved_translations.json

pyproject.toml                        # Poetry config with dependencies
poetry.lock                           # Locked versions
.env.example                          # Template for environment variables
```

**Structure Decision**: Single project (Option 1) - CLI-only application; all code in `src/`, tests in `tests/` with unit/integration/contract separation per constitution testing requirements.

## Phases Overview

### Phase 0: Research (CURRENT)
- Research best practices: Azure AI Foundry integration, Python CLI patterns, JSON caching, error handling
- Identify patterns for: Pydantic schema validation, Azure identity integration, structured logging
- Document: LLM prompt engineering, cache performance optimization, retry strategies
- **Output**: research.md

### Phase 1: Design & Contracts
- Define data models: TranslationRequest, TranslationResponse, CacheEntry (Pydantic)
- Generate API contracts: LLM request/response schemas, cache structure
- Create domain model: Cache key normalization, meaning field constraints
- Write quickstart: Developer setup, local testing, env var configuration
- **Output**: data-model.md, contracts/*.schema.json, quickstart.md

### Phase 2: Implementation (FUTURE - `/speckit.tasks`)
- Task 1: Core translator service (LLM calls, schema validation, retry logic)
- Task 2: Cache layer (file I/O, normalization, lookup performance)
- Task 3: CLI interface (argument parsing, output formatting, --verbose flag)
- Task 4: Error handling (user-friendly messages, structured logging)
- Task 5: Test suite (unit, integration, contract tests; 80%+ coverage)
- Task 6: Documentation (docstrings, examples, troubleshooting)

## Known Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|-----------|
| Azure AI Foundry API changes | Low | Medium | Abstract LLM client; contract-based testing; fallback prompt versions |
| Cache file corruption | Low | Low | Atomic writes (JSON.dump with temp file + rename); validation on read |
| LLM rate limiting | Medium | Medium | Exponential backoff (3x retries); cache hit optimization; user communication |
| Schema validation overhead | Low | Low | Pydantic is optimized; profile in Phase 2 if needed |
| Poor translation quality | Medium | High | Pre-approved test fixture (20-30 phrases); expert review gate before release |

## Complexity Tracking

No constitution violations identified. All design decisions align with core principles (CLI-first, LLM integration, test-first, caching, error handling, Azure platform).

## Next Action

→ Proceed with **Phase 0: Research** (`/speckit.plan` → generates `research.md`)
