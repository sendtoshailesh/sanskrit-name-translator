# Feature Specification: Translate English Phrase to Sanskrit Name

**Feature Branch**: `1-translate-phrase`  
**Created**: 2026-01-28  
**Status**: Draft  
**Input**: User description: "CLI app to input a phrase and get sanskrit name"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Single Phrase Translation (Priority: P1)

A user provides an English phrase (e.g., "flowing river", "warrior of truth") via command-line argument or stdin, and receives a Sanskrit name with meaning and transliteration. This is the core MVP functionality.

**Why this priority**: This is the essential feature that defines the entire application. Without it, the app has no value. All other features build upon this capability.

**Independent Test**: Can be fully tested by invoking the CLI with a phrase argument (`cli translate "flowing river"`) and verifying the output contains a Sanskrit name, meaning, and transliteration. Delivers immediate user value.

**Acceptance Scenarios**:

1. **Given** a user has the CLI installed, **When** they run `cli translate "flowing river"`, **Then** the system returns a JSON object with fields: `english_input`, `sanskrit_name`, `meaning`, and `transliteration`
2. **Given** a user provides a phrase via stdin, **When** they pipe text to the CLI (`echo "warrior of truth" | cli translate`), **Then** the system processes it and outputs the Sanskrit translation
3. **Given** valid input, **When** the LLM generates a Sanskrit name, **Then** the system validates the response matches the expected JSON schema before returning it to the user
4. **Given** a user requests human-readable output, **When** they use the `--format text` flag, **Then** the system displays the Sanskrit name prominently with meaning and transliteration below it

---

### User Story 2 - Caching for Repeated Queries (Priority: P2)

When a user translates the same phrase multiple times, the system returns the cached result instead of calling the LLM again. This improves performance and reduces API costs.

**Why this priority**: High-value efficiency feature. Repeated translations are common in interactive use; caching eliminates redundant API calls and provides instant responses for known phrases.

**Independent Test**: Can be tested independently by: (1) translating a phrase, (2) translating the identical phrase again, (3) verifying the second call is instant and uses the cached value (no API call made). Delivers measurable performance improvement.

**Acceptance Scenarios**:

1. **Given** a phrase has been translated before, **When** a user requests the same phrase again, **Then** the system returns the cached result within <100ms
2. **Given** a new phrase, **When** the user translates it, **Then** the system caches the result for future use
3. **Given** two phrases that normalize to the same value (e.g., different whitespace), **When** a user translates both, **Then** the system recognizes the cache key and returns the cached result for the second query
4. **Given** a user runs the CLI with `--no-cache` flag, **When** they translate a cached phrase, **Then** the system bypasses the cache and calls the LLM

---

### User Story 3 - Robust Error Handling & Debugging (Priority: P2)

When errors occur (network failures, malformed LLM responses, invalid input), the system provides clear, actionable error messages. Developers can enable verbose logging to debug issues.

**Why this priority**: Critical for reliability and operability. Users need to understand what went wrong; developers need logs to diagnose production issues. Non-negotiable per constitution.

**Independent Test**: Can be tested independently by: (1) simulating network timeouts, (2) providing invalid input (empty string, etc.), (3) injecting malformed API responses, (4) verifying error messages are clear and stderr output includes structured logs when `--verbose` flag is used.

**Acceptance Scenarios**:

1. **Given** the LLM API is unreachable, **When** a user requests a translation, **Then** the system returns error message "Unable to reach translation service. Please check your internet connection and API key." to stderr
2. **Given** invalid input (empty phrase or numbers only), **When** a user submits it, **Then** the system returns error "Invalid input: phrase must contain at least 2 words" to stderr
3. **Given** the LLM returns a malformed response, **When** the system validates it, **Then** it rejects the response and returns error "Translation service returned invalid response. Please try again." to stderr
4. **Given** a user runs with `--verbose` flag, **When** an error occurs, **Then** stderr includes structured JSON log with timestamp, error code, full API request/response, and context for debugging

---

### User Story 4 - Batch Translation (Priority: P3)

A user provides multiple phrases (via file or repeated arguments) and receives multiple Sanskrit translations in a single run.

**Why this priority**: Nice-to-have convenience feature for power users and automation workflows. Can be implemented after core translation works. Independent of other stories.

**Independent Test**: Can be tested independently by: (1) providing multiple phrases via `cli translate --file phrases.txt`, (2) verifying output contains translations for all phrases, (3) ensuring cache is used for any repeated phrases.

**Acceptance Scenarios**:

1. **Given** a file contains multiple phrases (one per line), **When** a user runs `cli translate --file phrases.txt`, **Then** the system outputs JSON array with one entry per phrase
2. **Given** a user provides multiple arguments, **When** they run `cli translate "phrase 1" "phrase 2" "phrase 3"`, **Then** the system returns translations for all three
3. **Given** batch mode, **When** one phrase fails translation, **Then** the system continues processing other phrases and reports the failure in the results

---

## Clarifications

### Session 2026-01-28

- Q: Cache lifecycle and invalidation strategy? → A: Version-based invalidation with manual flush; user runs `cli translate --flush-cache` to clear; cache persists across sessions until manually cleared.
- Q: Azure deployment target & authentication method? → A: Local CLI with Azure authentication; users install Python CLI locally, authenticate once with `az login`, app reuses Azure CLI credentials for API calls to Azure AI Foundry.
- Q: "Typical usage patterns" definition for cache hit rate? → A: Interactive translator scenario; user translates same 10-20 phrases repeatedly with variations (e.g., "fast river" → "mighty river"); 80% cache hit rate means 80% of queries reuse cached results.
- Q: "Meaning" field scope & content? → A: Brief definition (1-2 sentences) capturing Sanskrit root and English interpretation; e.g., "flowing river" → meaning: "Water in motion; represents continuous change and life force."
- Q: Accuracy testing & validation method? → A: Test set with pre-approved translations; maintain fixture of 20-30 common phrases with approved Sanskrit names/meanings for automated regression testing.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST accept English phraseswith a well-defined prompt requesting JSON output with fields: `english_input`, `sanskrit_name`, `meaning` (1-2 sentence brief definition capturing Sanskrit root and English interpretation), and `transliteration` (Roman script)
- **FR-002**: System MUST call Azure AI Foundry (or configured LLM provider) with a well-defined prompt requesting JSON output with fields: `english_input`, `sanskrit_name`, `meaning`, `transliteration`
- **FR-003**: System MUST validate all LLM responses against expected JSON schema before returning to user
- **FR-004**: System MUST support JSON output format (default) and human-readable text format (via `--format text` flag)
- **FR-005**: System MUST cache translations with English phrase (normalized) as cache key and store in file-based cache persisted across CLI invocations
- **FR-006**: System MUST check cache before calling LLM; if cache hit, return cached result immediately
- **FR-007**: System MUST provide `--no-cache` flag to bypass cache and force LLM call
- **FR-007a**: System MUST provide `--flush-cache` command to clear all cached translations; allows users to update translations when Sanskrit definitions evolve
- **FR-008**: System MUST handle errors (network timeout, invalid LLM response, missing API key) gracefully with clear error messages to stderr
- **FR-009**: System MUST authenticate to Azure AI Foundry using shared Azure CLI credentials (via `az login`); if credentials unavailable, provide clear error directing users to run `az login` first
- **FR-011**: System MUST externalize Azure AI Foundry endpoint and model name via environment variables (`AZURE_ENDPOINT`, `AZURE_MODEL_NAME`); API key obtained from Azure CLI credential cache
- **FR-012**: System MUST normalize input phrases (trim whitespace, lowercase) for cache key consistency
- **FR-013**: System MUST normalize input phrases (trim whitespace, lowercase) for cache key consistency
- **FR-012**: System MUST implement retry logic for transient API failures (max 3 retries with exponential backoff)

### Key Entities

- **Translation Request**: English input phrase, normalized key, cache status
- **Translation Response**: Sanskrit name, meaning in English, transliteration (Roman script), timestamp, source (cache or API)
- **Cache Entry**: Normalized phrase key, Sanskrit name, meaning, transliteration, created_at, accessed_count

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can translate an English phrase to Sanskrit name and receive output in <2 seconds for cached phrases and <5 seconds for API calls
- **SC-002**: System successfullyinteractive translator (same 10-20 phrases repeated with variations) reaches 80%+ across typical user sessions; 80% means 80% of queries reuse cached results from prior translatio errors or timeouts
- **SC-003**: Cache hit rate for repeated phrases reaches 80%+ in typical usage patterns
- **SC-004**: Error messages are clear and actionable; 90% of users can troubleshoot issues without external help; meaning (1-2 sentences) accurately captures Sanskrit root significance and connection to English phrase
- **SC-005**: System correctly translates common English phrases (tested against manual Sanskrit references) with 95%+ accuracy in meaning preservation
- **SC-006**: Verbose mode provides sufficient context for developers to diagnose any failure within 5 minutes of log analysis
- **SC-007**: Code coverage for translator core and LLM interface reaches 80%+
- **SC-008**: All acceptance scenarios pass automated tests before feature merge
- **SC-009**: Accuracy regression test suite (20-30 pre-approved phrases) runs on every commit; 95%+ of test set translations match approved Sanskrit names/meanings

## Testing & Validation

### Accuracy Test Fixture

The system maintains a curated test set of 20-30 common English phrases with pre-approved Sanskrit name translations and meanings. This fixture is used for:
- Automated regression testing on every build (SC-009)
- Baseline accuracy measurement (SC-005)
- Quality gate validation before release

**Test fixture maintenance**:
- Approved by domain expert (Sanskrit scholar) during initial phase
- Updated quarterly or when Sanskrit definitions evolve
- Located in `tests/fixtures/approved_translations.json`
- Format: Array of objects with fields: `english_input`, `approved_sanskrit_name`, `approved_meaning`, `approved_transliteration`

## Edge Cases

- What happens when a user provides an empty string or only whitespace?
- How does the system handle phrases with numbers, special characters, or non-ASCII characters?
- What happens when the LLM API returns a response that doesn't match the expected schema?
- How long is cache retained? What triggers cache invalidation?
- How does the system behave when the API rate limit is exceeded?
- What if the user provides a phrase longer than the model's token limit?
- How does the system handle network timeouts during API calls?

## Assumptions

- **Azure AI Foundry Integration**: The project assumes Azure AI Foundry is the preferred LLM provider (per updated constitution). Configuration details (endpoint, model name, API key) are provided via environment variables.
- **Cache Storage**: For MVP, cache can be simple file-based (JSON file) or in-memory. Persistence across CLI invocations is a reasonable default for CLI tools.
- **Error Messages**: Clear, user-friendly error messages are assumed to be more valuable than error codes. Stderr is used for all error output.
- **Normalization**: Input phrase normalization (trim, lowercase) is assumed to improve cache hit rates. Case-insensitive matching is reasonable for Sanskrit translation.
- **Output Schema**: The JSON output schema (english_input, sanskrit_name, meaning, transliteration) aligns with constitution principle II (LLM Integration Standards).
