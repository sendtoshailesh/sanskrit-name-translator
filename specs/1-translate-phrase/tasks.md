# Tasks: Translate English Phrase to Sanskrit Name

**Input**: Design documents from `/specs/1-translate-phrase/`  
**Prerequisites**: ✅ spec.md, ✅ plan.md, ✅ research.md, ✅ data-model.md, ✅ contracts/  
**Tests**: Test-first (TDD) - tests written FIRST per constitution principle III  
**Organization**: Tasks grouped by user story (P1, P2, P2, P3) for independent implementation

---

## Format Reference

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[US1], [US2], [US3], [US4]**: User story identifier
- **Paths**: All relative to repository root (`src/`, `tests/`)

---

## Phase 1: Setup & Project Initialization

**Purpose**: Repository structure, dependencies, configuration framework

- [ ] T001 Create project structure per plan.md (src/, tests/, scripts/) in repository root
- [ ] T002 [P] Initialize pyproject.toml with Poetry dependencies (click, azure-identity, azure-ai-inference, pydantic, pytest, tenacity, python-json-logger)
- [ ] T003 [P] Create .env.example template with required env vars (AZURE_ENDPOINT, AZURE_MODEL_NAME)
- [ ] T004 [P] Create scripts/ directory with setup_env.sh, run_tests.sh, setup_fixtures.sh
- [ ] T005 [P] Setup linting (black, flake8, isort) and configure pytest.ini for 80%+ coverage gate
- [ ] T006 Create .gitignore with .env, __pycache__, .pytest_cache, .coverage, htmlcov/, cache files
- [ ] T007 [P] Initialize src/__init__.py and tests/__init__.py

**Checkpoint**: Project structure ready; dependencies declarable via `poetry install`

---

## Phase 2: Foundational Infrastructure (Blocking Prerequisites)

**Purpose**: Core infrastructure that ALL user stories depend on

**⚠️ CRITICAL**: No user story implementation can begin until this phase is 100% complete

### Configuration & Environment Management

- [ ] T008 Implement src/config.py module to load and validate env vars (AZURE_ENDPOINT, AZURE_MODEL_NAME, optional SANSKRIT_CACHE_DIR, VERBOSE)
  - Fail fast if required vars missing (clear error messages)
  - Export Config dataclass for type-safe access
  - Reference: research.md #11, plan.md Technical Context

### Pydantic Models & Schema Validation

- [ ] T009 [P] Create src/models.py with Pydantic v2 schema definitions:
  - TranslationRequest(english_input: str, normalized_key: str derived)
  - TranslationResponse(english_input, sanskrit_name, meaning, transliteration, source, created_at)
  - CacheEntry(normalized_key, response, accessed_count, last_accessed)
  - Validation constraints: meaning 10-500 chars, transliteration ASCII-only, source enum
  - Validate against contracts/translation-response.schema.json
  - Reference: data-model.md entities 1-3, contracts/

### Structured JSON Logging

- [ ] T010 [P] Implement src/services/logger.py with structured JSON logging:
  - Setup logging to stderr (not stdout, per constitution)
  - Use python-json-logger formatter
  - Include timestamp, level, message, context fields
  - Respect --verbose flag to control DEBUG vs INFO level
  - Validate log format: {"timestamp": "...", "level": "...", "message": "...", "context": {...}}
  - Reference: research.md #5, constitution principle V

### Azure Authentication & Client Setup

- [ ] T011 [P] Implement src/services/translator.py stub with Azure authentication:
  - Use azure-identity.AzureCliCredential for `az login` credential sharing
  - Initialize ChatCompletionsClient with endpoint from config
  - Fail gracefully if not authenticated (suggest `az login`)
  - Stub for LLM calls (to be implemented in US1)
  - Reference: research.md #1, #7, plan.md

### Cache Management Layer

- [ ] T012 [P] Implement src/services/cache.py with file-based cache:
  - Cache file location: ~/.sanskrit_translator/cache.json
  - Key normalization function: lowercase + strip whitespace
  - Read cache: load JSON, validate structure, return entry or None
  - Write cache: atomic writes (temp file + rename to prevent corruption)
  - Clear cache (--flush-cache): delete cache file
  - Update access metrics: increment accessed_count, update last_accessed
  - Validate against contracts/cache-entry.schema.json
  - Reference: research.md #4, data-model.md section 3

### Test Fixtures & Accuracy Reference

- [ ] T013 [P] Create tests/fixtures/approved_translations.json with 20-30 pre-approved phrases:
  - Each entry: english_input, approved_sanskrit_name, approved_meaning, approved_transliteration
  - Expert review: verified by Sanskrit scholar
  - Used for accuracy regression tests (SC-005, SC-009)
  - Example: "flowing river" → नदी, "Water in motion; represents continuous change..."
  - Reference: data-model.md section "Accuracy Test Fixture"

### Unit Tests for Foundation (TDD - Write FIRST)

- [ ] T014 [P] Create tests/unit/test_models.py - Pydantic model validation tests:
  - Test TranslationResponse field validation (meaning length, transliteration ASCII)
  - Test invalid data rejection (missing required fields, wrong types)
  - Test constraints (meaning < 10 chars rejected, > 500 rejected, etc.)
  - Ensure 100% coverage of models.py
  - Reference: quickstart.md "Writing Code (Test-First)"

- [ ] T015 [P] Create tests/unit/test_logger.py - JSON logging format validation:
  - Verify log output is valid JSON
  - Check all required fields present (timestamp, level, message, context)
  - Test --verbose flag controls DEBUG vs INFO level
  - Reference: research.md #5

- [ ] T016 [P] Create tests/unit/test_cache.py - Cache operations:
  - Test cache key normalization (lowercase, trim whitespace)
  - Test cache file read/write/delete
  - Test atomic write prevents corruption
  - Test accessed_count increment
  - Test invalid cache file recovery (corrupt JSON handling)
  - Reference: research.md #4, data-model.md section 3

- [ ] T017 [P] Create tests/unit/test_config.py - Configuration loading:
  - Test required env vars loaded correctly
  - Test missing env vars fail with clear message
  - Test optional vars with defaults
  - Reference: research.md #11

**Checkpoint**: Foundation complete; all infrastructure layers tested and validated

---

## Phase 3: User Story 1 - Single Phrase Translation (Priority: P1) 🎯 MVP

**Goal**: User provides English phrase via CLI; receives Sanskrit translation (JSON or text format) with schema validation

**Independent Test**: `cli translate "flowing river"` returns valid JSON with sanskrit_name, meaning, transliteration; `--format text` displays readable output

**Dependencies**: All Phase 2 tasks must be complete before starting

### Contract Tests for US1 (Write FIRST, Fail, Then Implement)

- [ ] T018 [P] [US1] Create tests/contract/test_llm_response.py - LLM response schema validation:
  - Test LLM response matches translation-response.schema.json (required fields, types, constraints)
  - Test malformed response rejection (missing fields, wrong field types)
  - Test response edge cases: empty meaning, non-ASCII transliteration, etc.
  - Reference: contracts/translation-response.schema.json, data-model.md

- [ ] T019 [P] [US1] Create tests/contract/test_accuracy.py - Accuracy regression against fixture:
  - Test system translations vs. approved_translations.json fixture
  - Measure accuracy: count matches, assert >= 95% (SC-005)
  - Log mismatches for debugging
  - Reference: data-model.md "Accuracy Test Fixture"

### Integration Tests for US1 (Write FIRST, Fail, Then Implement)

- [ ] T020 [P] [US1] Create tests/integration/test_cli_basic.py - CLI parsing & output:
  - Test CLI accepts argument: `cli translate "flowing river"`
  - Test CLI accepts stdin: `echo "phrase" | cli translate`
  - Test JSON output format (default)
  - Test --format text output format (readable display)
  - Test validation error on empty input
  - Reference: spec.md US1 acceptance scenarios

- [ ] T021 [P] [US1] Create tests/integration/test_translator_e2e.py - End-to-end translation (no cache):
  - Test translation request → Azure API call → response validation → user output
  - Mock Azure API to return valid response
  - Verify response validation catches schema violations
  - Test retry logic on transient failures (timeout, rate limit)
  - Reference: research.md #6 (exponential backoff)

### Implementation for US1

- [ ] T022 [P] [US1] Create src/prompts/translation_prompt.py - LLM prompt template:
  - Define TRANSLATION_PROMPT with structured JSON output specification
  - Include constraints: meaning 1-2 sentences, transliteration IAST, fields required
  - Example phrases used for prompt engineering validation
  - Reference: research.md #8, data-model.md section 4

- [ ] T023 [P] [US1] Implement translator.translate() in src/services/translator.py:
  - Accept english_input: str
  - Call Azure AI Foundry with TRANSLATION_PROMPT + phrase
  - Parse LLM response JSON
  - Validate against TranslationResponse schema (pydantic)
  - Return TranslationResponse with source="api"
  - Raise ValidationError with clear message if schema invalid
  - Reference: research.md #1, #8, #9 (TDD)

- [ ] T024 [P] [US1] Implement retry logic in src/services/translator.py with tenacity:
  - Exponential backoff (multiplier=1, min=1s, max=5s)
  - Max 3 retries (total max ~7-8 seconds)
  - Retry on: ConnectionError, TimeoutError, 429 (rate limit), 503 (service unavailable)
  - Don't retry: 400 (bad request), 401 (auth), 404 (not found)
  - Log retry attempts with attempt number and backoff time
  - Reference: research.md #6

- [ ] T025 [US1] Implement CLI translate command in src/cli.py:
  - @click.command() with @click.argument('phrase') and @click.option flags
  - --format option (default 'json', choices ['json', 'text'])
  - --verbose flag for debug logging
  - --no-cache flag to skip cache (store_true)
  - Accept phrase from argument or stdin (if no argument, read from stdin)
  - Call translator.translate(phrase)
  - Return response to user (stdout for response, stderr for errors)
  - Reference: research.md #2, spec.md US1

- [ ] T026 [US1] Implement output formatting in src/cli.py:
  - JSON format: pretty-print TranslationResponse as JSON to stdout
  - Text format: display Sanskrit name prominently, meaning indented, transliteration noted
  - Example text output:
    ```
    Sanskrit Name: नदी (nadi)
    Meaning: Water in motion; represents continuous change and life force.
    ```
  - Reference: spec.md US1 AS4

- [ ] T027 [US1] Add error handling & user-friendly messages in src/cli.py:
  - Empty/whitespace input: "Invalid input: phrase must contain at least 2 words"
  - API unreachable: "Unable to reach translation service. Check internet and API key."
  - LLM response invalid: "Translation service returned invalid response. Try again."
  - Not authenticated: "Not authenticated. Please run: az login"
  - Write errors to stderr, not stdout
  - Include JSON structured log with --verbose
  - Reference: spec.md US3, constitution principle V

- [ ] T028 [US1] Add integration with foundation layers (logger, config) in src/cli.py:
  - Initialize logger with --verbose flag
  - Load config (Azure endpoint, model name)
  - Log start, cache check, API call, response validation
  - Log errors with full context for debugging
  - Reference: research.md #5

**Checkpoint**: US1 (MVP) is fully functional; `cli translate "phrase"` works end-to-end

---

## Phase 4: User Story 2 - Caching for Repeated Queries (Priority: P2)

**Goal**: Repeated translations return cached results without LLM call (<100ms per SC-001); cache persists across sessions

**Independent Test**: (1) translate phrase, (2) translate same phrase again, (3) verify <100ms response and no API call made; `--no-cache` bypasses cache

**Dependencies**: All Phase 2 + all Phase 3 (US1) tasks must be complete

### Contract Tests for US2 (Write FIRST)

- [ ] T029 [P] [US2] Create tests/contract/test_cache_structure.py - Cache file structure validation:
  - Validate cache.json file structure: keys are normalized phrases, values are CacheEntry objects
  - Verify CacheEntry schema compliance (contracts/cache-entry.schema.json)
  - Test cache entry has updated accessed_count and last_accessed after read
  - Reference: contracts/cache-entry.schema.json

### Integration Tests for US2 (Write FIRST)

- [ ] T030 [P] [US2] Create tests/integration/test_caching.py - Cache hit/miss scenarios:
  - Test cache MISS: first translation calls API, stores result
  - Test cache HIT: second translation returns cached result immediately (<100ms)
  - Test cache hit does NOT call API (mock to verify)
  - Test cache key normalization: "Flowing River", "  flowing river  " → same cache key
  - Test --no-cache flag bypasses cache and calls API
  - Reference: spec.md US2, research.md #4

- [ ] T031 [P] [US2] Create tests/integration/test_cache_metrics.py - Access metrics:
  - Verify accessed_count increments on each cache hit
  - Verify last_accessed timestamp updates
  - Test multiple reads update last_accessed each time
  - Reference: data-model.md CacheEntry

### Implementation for US2

- [ ] T032 [US2] Integrate cache check in translator.translate() (modify T023):
  - Before calling API, check cache.get(normalized_key)
  - If hit: return cached response (source remains "cache"), log cache hit
  - If miss: call API, validate, cache result, return response
  - Modify signature to accept use_cache: bool parameter
  - Reference: data-model.md state transitions

- [ ] T033 [US2] Integrate cache.update_metrics() in src/services/cache.py:
  - On cache hit, increment accessed_count
  - On cache hit, update last_accessed timestamp
  - Write updated entry back to cache file (atomic)
  - Reference: data-model.md CacheEntry

- [ ] T034 [US2] Add --no-cache CLI flag implementation in src/cli.py:
  - Pass --no-cache flag to translator.translate(use_cache=False)
  - Log when cache is bypassed
  - Reference: spec.md US2 AS4, research.md #2

- [ ] T035 [US2] Add cache performance validation in tests:
  - Measure cache lookup time; assert < 100ms (SC-001)
  - Profile cache.json read time for 100+ entries
  - Reference: SC-001, plan.md constraints

**Checkpoint**: US2 complete; caching works; cache hit rate achievable for interactive use

---

## Phase 4b: User Story 3 - Robust Error Handling & Debugging (Priority: P2)

**Goal**: Errors are clear, actionable (stdout), and developers can debug via --verbose flag (stderr structured logs)

**Independent Test**: (1) Test network timeout with clear error, (2) Test invalid input with guidance, (3) Test --verbose shows full logs

**Dependencies**: All Phase 2 + all Phase 3 (US1) tasks must be complete

### Contract Tests for US3 (Write FIRST)

- [ ] T036 [P] [US3] Create tests/contract/test_error_messages.py - Error message validation:
  - Test error messages are user-friendly (no stack traces, no technical jargon)
  - Test error messages to stderr (not stdout)
  - Test errors include actionable guidance (e.g., "run: az login")
  - Test --verbose logs include full context (request, response, stack trace)
  - Reference: spec.md US3 acceptance scenarios

### Integration Tests for US3 (Write FIRST)

- [ ] T037 [P] [US3] Create tests/integration/test_error_handling.py - Error scenarios:
  - Test LLM API unreachable (ConnectionError) → user message + stderr
  - Test LLM API timeout (TimeoutError) → retry, then timeout message
  - Test invalid input (empty string, 1 word) → validation error
  - Test malformed LLM response (missing fields) → schema validation error
  - Test rate limiting (429 response) → user message + retry in background
  - Test auth failure (no `az login`) → clear "run: az login" message
  - Reference: spec.md US3 acceptance scenarios, research.md #6

- [ ] T038 [P] [US3] Create tests/integration/test_verbose_logging.py - Verbose mode:
  - Test --verbose flag enables DEBUG level logging
  - Test logs include timestamp, level, message, context (JSON format)
  - Test logs include request/response payloads in verbose mode
  - Test errors log stack trace in verbose mode
  - Reference: spec.md US3 AS4, research.md #5

### Implementation for US3

- [ ] T039 [US3] Enhance error handling in src/services/translator.py:
  - Catch API exceptions with context
  - Log full error details for debugging (stacktrace in verbose mode)
  - Return user-friendly error message (no internals)
  - Reference: research.md #6 (retry strategy)

- [ ] T040 [US3] Enhance error handling in src/cli.py:
  - Wrap translator.translate() with try/except
  - Catch ValidationError, ConnectionError, TimeoutError, etc.
  - Format user-friendly error message
  - Write to stderr with click.echo(msg, err=True)
  - Suggest next action (e.g., "run: az login", "check internet")
  - Log full context in verbose mode
  - Reference: constitution principle V, research.md #5

- [ ] T041 [US3] Implement --verbose flag logging in src/cli.py:
  - Pass verbose flag to logger.setup_logging(verbose)
  - DEBUG level enables full request/response logging
  - INFO level for normal operation (no verbose)
  - Include context dict in all log calls (phrase, cache_hit, duration, error_code)
  - Reference: research.md #5, spec.md US3

- [ ] T042 [US3] Add user guidance in error messages:
  - API errors: "Unable to reach translation service. Please check your internet connection and API key."
  - Auth errors: "Not authenticated. Please run: az login"
  - Input errors: "Invalid input: phrase must contain at least 2 words"
  - Schema errors: "Translation service returned invalid response. Please try again."
  - Reference: spec.md US3 acceptance scenarios

**Checkpoint**: US3 complete; errors are clear, helpful, and developers can debug

---

## Phase 5: User Story 4 - Batch Translation (Priority: P3)

**Goal**: Users provide multiple phrases (via file or args); receive translations for all in one run (deferred for P3; may reuse US1-3 components)

**Independent Test**: `cli translate --file phrases.txt` returns JSON array; `cli translate "phrase1" "phrase2"` returns array

**Dependencies**: All Phase 2-4 tasks; can be implemented after P1-P2 are deployed

### Contract Tests for US4 (Write FIRST)

- [ ] T043 [P] [US4] Create tests/contract/test_batch_response.py - Batch response schema:
  - Test batch response is JSON array of TranslationResponse objects
  - Test each element matches translation-response.schema.json
  - Test error handling in array (partial failures reported)
  - Reference: data-model.md

### Integration Tests for US4 (Write FIRST)

- [ ] T044 [P] [US4] Create tests/integration/test_batch_translation.py - Batch workflows:
  - Test --file flag with phrases.txt (one per line)
  - Test multiple arguments: `cli translate "p1" "p2" "p3"`
  - Test cache used for repeated phrases in batch
  - Test partial failure: one phrase fails, others processed
  - Test array output format (JSON)
  - Reference: spec.md US4 acceptance scenarios

### Implementation for US4

- [ ] T045 [P] [US4] Extend CLI to support batch mode in src/cli.py:
  - Add --file option to read phrases from file (one per line)
  - Support multiple phrase arguments: `cli translate arg1 arg2 arg3`
  - Detect batch mode (multiple inputs); return array instead of single object
  - Reference: spec.md US4 AS1, AS2

- [ ] T046 [US4] Implement batch processing logic in src/services/translator.py:
  - Process multiple phrases (reuse translate() method)
  - Cache used for repeated phrases within batch
  - Continue on error (one failure doesn't stop batch)
  - Return array of TranslationResponse objects
  - Log batch metrics (total, succeeded, failed)
  - Reference: spec.md US4

- [ ] T047 [US4] Add batch error handling & reporting in src/cli.py:
  - If batch mode, return array even with errors
  - Include error field in array items for failures
  - Log batch summary (X succeeded, Y failed)
  - Reference: spec.md US4 AS3

**Checkpoint**: US4 (P3 feature) complete; batch translation works

---

## Phase 6: Polish & Cross-Cutting Concerns

### Documentation & Code Quality

- [ ] T048 Add comprehensive docstrings to all src/ modules:
  - Module-level docstrings explaining purpose
  - Function docstrings with Args, Returns, Raises, Examples
  - Clear explanations for complex logic (cache normalization, retry backoff)
  - Reference: quickstart.md development standards

- [ ] T049 [P] Add type hints to all src/ code (Python 3.11+ native types):
  - Use str, int, dict, list, Optional[T], Literal, Enum types
  - Enable mypy type checking (strict mode)
  - Reference: plan.md Python 3.11+

- [ ] T050 [P] Validate code style with linting:
  - black (code formatter) - run on all src/, tests/
  - flake8 (style checker) - max line length 100
  - isort (import sorter) - organize imports alphabetically
  - No warnings in linting report
  - Reference: plan.md linting

### Testing & Coverage

- [ ] T051 Add remaining unit tests for edge cases:
  - Empty phrase, phrase with numbers, special characters
  - Cache file corruption recovery
  - Concurrent cache writes (future enhancement)
  - Reference: spec.md edge cases

- [ ] T052 Measure and report test coverage:
  - Run: `poetry run pytest --cov=src --cov-report=html`
  - Verify 80%+ coverage on src/ (constitution gate)
  - Identify uncovered lines
  - Add tests for any uncovered code
  - Generate coverage report for documentation

### Configuration & Deployment

- [ ] T053 [P] Create scripts/setup_env.sh for local development:
  - Create ~/.sanskrit_translator cache directory
  - Validate Azure CLI installation
  - Prompt for AZURE_ENDPOINT, AZURE_MODEL_NAME
  - Test `az login` works
  - Initialize poetry environment
  - Reference: quickstart.md setup

- [ ] T054 [P] Create scripts/run_tests.sh for CI/testing:
  - Install dependencies: `poetry install`
  - Run linting: black, flake8, isort
  - Run tests: `poetry run pytest --cov=src`
  - Report coverage (80%+ gate)
  - Exit with error if coverage < 80%
  - Reference: quickstart.md testing

- [ ] T055 Create .env.example template:
  - List required vars: AZURE_ENDPOINT, AZURE_MODEL_NAME
  - Provide example values
  - Document optional vars (SANSKRIT_CACHE_DIR, VERBOSE)
  - Include instructions for obtaining AZURE_ENDPOINT
  - Reference: plan.md, quickstart.md

### Final Validation

- [ ] T056 Integration test suite runs end-to-end:
  - All user stories tested independently
  - All acceptance scenarios from spec.md pass
  - Accuracy >= 95% (SC-005) on approved fixture
  - Coverage >= 80% (SC-007)
  - No linting errors
  - All tests pass: `poetry run pytest tests/ -v`
  - Reference: spec.md success criteria

- [ ] T057 [P] Create README.md for project:
  - Quick start (install, `az login`, first translation)
  - Feature overview (US1-4)
  - Architecture overview (src/ layout, dependencies)
  - Local development (setup, run tests, debugging)
  - Links to design docs (spec, plan, research, data-model)
  - Known limitations (P3 batch feature not yet deployed, etc.)
  - Reference: plan.md, quickstart.md

- [ ] T058 Create CHANGELOG.md and version (1.0.0-beta):
  - Document completed features (US1, US2, US3, US4)
  - Document deferred features (P3, serverless deployment)
  - Version: 1.0.0-beta (MVP ready for testing)
  - Reference: data-model.md versioning

**Checkpoint**: Project complete, tested, documented, ready for release

---

## Dependencies & Parallelization

### Task Dependencies (Critical Path)

```
Phase 1: Setup (T001-T007)
  ↓
Phase 2: Foundation (T008-T017) ← Must complete before any user story
  ├─→ Phase 3: US1 (T018-T028) ← MVP
  │     ↓
  │     Phase 4: US2 (T029-T035) ← Caching
  │     Phase 4b: US3 (T036-T042) ← Error handling
  │     ├─→ Phase 5: US4 (T043-T047) ← Batch (can defer)
  │
  └─→ Phase 6: Polish (T048-T058)
```

### Parallelization Opportunities

**Phase 1 (Setup)**:
- Tasks T002-T007 can run in parallel (different files)
- ~2 hours total (can parallelize)

**Phase 2 (Foundation)**:
- Tasks T009-T013 can run in parallel (models, logger, auth, cache, fixtures)
- Tasks T014-T017 (unit tests) can run in parallel with above
- ~8-10 hours total (high parallelization)

**Phase 3 (US1)**:
- Tests T018-T021 can run in parallel (different test files)
- Implementation T022-T028 depends on T023 (translator), then can parallelize
- ~12-15 hours total (test-first adds time)

**Phase 4 (US2 + US3)**:
- US2 and US3 are independent (different features)
- US2 tests/implementation can parallel with US3 tests/implementation
- ~8-10 hours each
- ~16-20 hours total for both

**Phase 5 (US4)**:
- Can run in parallel with other user stories after foundation
- ~6-8 hours

**Phase 6 (Polish)**:
- Can parallelize T049-T050, T053-T054
- ~8-10 hours

### Recommended Implementation Order (for single developer)

1. **Phase 1** (2h): Setup, structure, dependencies
2. **Phase 2** (10h): Foundation (tests first, then implementation)
3. **Phase 3** (15h): US1 MVP (tests first, then CLI + translator)
4. **Phase 4** (20h): US2 + US3 (can sequence or parallelize with second dev)
5. **Phase 5** (8h): US4 (after MVP proven)
6. **Phase 6** (10h): Polish (concurrent with testing)

**Total Estimate**: 65 hours (8-10 weeks at 10h/week, or 2-3 weeks at 30h/week)

---

## User Story Completion Criteria

### US1 Complete When:
✅ T028 merged + all T018-T021 tests passing + `cli translate "phrase"` works + JSON/text output both work

### US2 Complete When:
✅ T035 merged + cache hit <100ms + --no-cache works + test coverage 80%+

### US3 Complete When:
✅ T042 merged + error messages clear + --verbose logs show full context

### US4 Complete When:
✅ T047 merged + `cli translate file.txt` and `cli translate p1 p2` both work

### MVP Complete When:
✅ US1, US2, US3 all done + coverage 80%+ + all tests pass

### Release Candidate When:
✅ US1-4 all done + documentation complete + linting passes + README complete

---

## Success Metrics

| Metric | Target | How to Verify |
|--------|--------|---------------|
| **Code Coverage** | 80%+ | `poetry run pytest --cov=src` |
| **Test Pass Rate** | 100% | `poetry run pytest tests/ -v` |
| **Accuracy (SC-005)** | 95%+ | `pytest tests/contract/test_accuracy.py` |
| **Cache Hit Speed** | <100ms | Manual: time second request for same phrase |
| **Linting Pass** | 0 issues | `black src/ && flake8 src/ && isort src/` |
| **Type Checking** | strict | `mypy src/ --strict` |
| **Documentation** | 100% | All modules have docstrings |
| **Acceptance Scenarios** | 100% pass | Spec.md scenarios tested |

---

## Next Steps

1. **Begin Phase 1**: Create project structure, install dependencies
2. **Begin Phase 2**: Write unit tests for models, logger, cache (TDD)
3. **Begin Phase 3**: Write integration tests, then implement US1
4. **Review Progress**: After US1 done, decide whether to parallelize US2+US3
5. **Deploy MVP**: After US1+US2+US3 pass all tests (defer US4 if time constraint)
6. **Polish**: Documentation, coverage report, linting, README

---

**Estimated Start**: Immediately (Phase 1, ~2h setup)  
**Estimated MVP Completion**: 3-4 weeks with single developer, 1-2 weeks with pair  
**Release Target**: US1-3 complete, tested, documented (1.0.0-beta)
