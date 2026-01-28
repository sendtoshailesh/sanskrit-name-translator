# Data Model: Translate English Phrase to Sanskrit Name

**Phase**: 1 (Design & Contracts)  
**Date**: 2026-01-28  
**Input**: Feature specification + Research findings  
**Output**: Data models, entities, domain constraints, schema definitions

---

## Core Domain Entities

### 1. TranslationRequest

**Purpose**: Represents a user's request to translate an English phrase.

**Fields**:
```python
class TranslationRequest(BaseModel):
    english_input: str
        # Constraint: non-empty, min 2 words, max 500 chars
        # Example: "flowing river", "warrior of truth"
    
    normalized_key: str
        # Derived from english_input: lowercase + strip whitespace
        # Used as cache key; generated automatically
        # Example: "flowing river" → "flowing river"
```

**Validation Rules**:
- `english_input` must be non-empty string (raises: "Phrase cannot be empty")
- Must contain at least 2 words (raises: "Phrase must contain at least 2 words")
- Max 500 chars (raises: "Phrase too long (max 500 characters)")
- Special characters allowed (numbers, punctuation); no validation on these

**Usage**:
```python
request = TranslationRequest(english_input="flowing river")
# auto-computed: normalized_key = "flowing river"
```

---

### 2. TranslationResponse

**Purpose**: LLM-generated translation with Sanskrit name, meaning, and transliteration.

**Fields**:
```python
class TranslationResponse(BaseModel):
    english_input: str
        # Echo back the user's input
        # Example: "flowing river"
    
    sanskrit_name: str
        # Sanskrit name in Devanagari script (Unicode)
        # Example: "नदी" (Nadi - river)
        # Constraint: non-empty, max 100 chars
    
    meaning: str
        # 1-2 sentence definition capturing Sanskrit root + English interpretation
        # Example: "Water in motion; represents continuous change and life force"
        # Constraint: 10-500 chars (enforces 1-2 sentence constraint)
    
    transliteration: str
        # Romanized transliteration (IAST or similar Latin script)
        # Example: "nadi" (for नदी)
        # Constraint: ASCII only, max 100 chars
    
    source: str
        # "api" or "cache" - indicates origin of response
        # Used for debugging/metrics
    
    created_at: datetime
        # ISO 8601 timestamp when response generated
        # Used for cache expiry (future enhancement)
```

**Validation Rules**:
- `english_input`: Must match request phrase (not validated; set by translator)
- `sanskrit_name`: Non-empty, max 100 chars, Devanagari Unicode (no validation on script; visual inspection during testing)
- `meaning`: 10-500 chars (enforces 1-2 sentences); no special char restrictions
- `transliteration`: ASCII-only, max 100 chars (no numerals, no diacritics)
- `source`: Enum["api", "cache"] - enforced by Pydantic
- `created_at`: ISO format datetime; auto-set by translator

**JSON Schema** (for OpenAPI/contracts):
```json
{
  "type": "object",
  "required": ["english_input", "sanskrit_name", "meaning", "transliteration", "source", "created_at"],
  "properties": {
    "english_input": {"type": "string", "minLength": 1, "maxLength": 500},
    "sanskrit_name": {"type": "string", "minLength": 1, "maxLength": 100},
    "meaning": {"type": "string", "minLength": 10, "maxLength": 500},
    "transliteration": {"type": "string", "minLength": 1, "maxLength": 100, "pattern": "^[a-zA-Z\\s-']+$"},
    "source": {"enum": ["api", "cache"]},
    "created_at": {"type": "string", "format": "date-time"}
  }
}
```

**Example**:
```json
{
  "english_input": "flowing river",
  "sanskrit_name": "नदी",
  "meaning": "Water in motion; represents continuous change and the life force of nature.",
  "transliteration": "nadi",
  "source": "api",
  "created_at": "2026-01-28T10:30:45.123Z"
}
```

---

### 3. CacheEntry

**Purpose**: Stores a cached translation for quick retrieval.

**Fields**:
```python
class CacheEntry(BaseModel):
    normalized_key: str
        # Lowercase, trimmed version of english_input
        # Primary key for cache lookup
        # Example: "flowing river"
    
    response: TranslationResponse
        # Full translation response (embedded in cache entry)
        # Includes source="cache" when retrieved
    
    accessed_count: int
        # Number of times this entry has been retrieved from cache
        # Used for metrics/debugging (future: cache eviction strategy)
    
    last_accessed: datetime
        # ISO 8601 timestamp of most recent access
        # Used for metrics (future: cache invalidation)
```

**Cache File Structure** (`~/.sanskrit_translator/cache.json`):
```json
{
  "flowing river": {
    "normalized_key": "flowing river",
    "response": {
      "english_input": "flowing river",
      "sanskrit_name": "नदी",
      "meaning": "Water in motion; represents continuous change and life force.",
      "transliteration": "nadi",
      "source": "cache",
      "created_at": "2026-01-28T10:30:45.123Z"
    },
    "accessed_count": 5,
    "last_accessed": "2026-01-28T11:15:30.456Z"
  },
  "warrior of truth": {
    ...
  }
}
```

**Validation Rules**:
- `normalized_key` must match the key in the JSON object (enforced by cache manager)
- `response.source` must be "cache" when loaded from cache
- `accessed_count` auto-incremented on each read
- `last_accessed` auto-updated on each read

---

### 4. LLMRequest (Internal)

**Purpose**: Represents the structured request sent to Azure AI Foundry.

**Fields** (not exposed to user):
```python
class LLMRequest(BaseModel):
    messages: list[dict]
        # OpenAI chat format
        # Example: [{"role": "user", "content": "Translate: flowing river..."}]
    
    model: str
        # Model name from AZURE_MODEL_NAME env var
        # Example: "gpt-4"
    
    temperature: float = 0.3
        # Lower temperature for more deterministic translations (0.0-0.5)
    
    max_tokens: int = 200
        # Constrain response length (estimate 20 tokens per field)
```

**Prompt Format** (from research.md):
```
Translate the following English phrase to a Sanskrit name.

English phrase: "{phrase}"

Respond ONLY with valid JSON in this exact format (no markdown, no extra text):
{
  "english_input": "{phrase}",
  "sanskrit_name": "<Sanskrit name in Devanagari>",
  "meaning": "<1-2 sentences>",
  "transliteration": "<Roman script>"
}
```

**Temperature Rationale**: Lower than default (0.7) to reduce hallucination; maintain some variation for different phrases.

---

## Domain Constraints & Rules

### Cache Key Normalization

**Rule**: Cache keys are **case-insensitive, whitespace-trimmed** English phrases.

**Normalization Function**:
```python
def normalize_cache_key(phrase: str) -> str:
    """
    Returns: lowercase, stripped phrase
    Example:
      "  Flowing River  " → "flowing river"
      "WARRIOR OF TRUTH" → "warrior of truth"
    """
    return phrase.lower().strip()
```

**Rationale** (from spec clarification):
- "Two phrases that normalize to the same value (e.g., different whitespace), system recognizes cache key and returns cached result"
- Improves cache hit rate in interactive scenarios

### Meaning Field Constraints

**Rule**: Meaning must be **1-2 sentences** (10-500 characters).

**Character Range Justification**:
- Min 10 chars: Single word insufficient (e.g., "Life" is too brief)
- Max 500 chars: Roughly 50-75 words = 1-2 sentences
- Example (acceptable):
  - ✅ "Water in motion; represents change and life force." (51 chars)
  - ✅ "A powerful leader who defends justice. Symbol of strength and wisdom." (70 chars)
  - ❌ "W" (too short)
  - ❌ "This is a very long multi-sentence etymology of the Sanskrit root..." (>500 chars)

**Enforcement**: Pydantic `Field(min_length=10, max_length=500)` in TranslationResponse.

### Transliteration Constraints

**Rule**: ASCII-only Roman script (IAST standard or similar).

**Character Set**: a-z, A-Z, spaces, hyphens, apostrophes only.

**Validation Regex**: `^[a-zA-Z\s-']+$`

**Examples**:
- ✅ "nadi" (नदी)
- ✅ "arjuna" (अर्जुन)
- ✅ "sri-krishna" (श्रीकृष्ण)
- ❌ "nadi-2" (contains numeral)
- ❌ "naḍī" (contains diacritic; use "nadi")

**Rationale**: ASCII simplifies copy-paste, email, filenames; diacritics optional.

---

## State Transitions & Workflows

### Single Translation Workflow (User Story 1)

```
User Input (CLI) 
  ↓
[Validate: non-empty, 2+ words, <500 chars]
  ↓
TranslationRequest created
  ↓
[Normalize key]
  ↓
Check Cache
  ├─ HIT: Return CacheEntry.response (update accessed_count, last_accessed)
  └─ MISS: ↓
     [Call Azure AI Foundry]
       ↓
     [Validate response: schema, meaning length, transliteration ASCII]
       ↓
     TranslationResponse created (source="api")
       ↓
     [Save to CacheEntry]
       ↓
     Return TranslationResponse
  ↓
Format Output (JSON or text)
  ↓
User Output (stdout)
```

### Error Handling Workflow

```
Any step → Error
  ↓
[Log error with context (JSON structured log)]
  ↓
[Format user-friendly message]
  ↓
[Write to stderr]
  ↓
Exit with status code
```

---

## Accuracy Test Fixture

### Structure

**File**: `tests/fixtures/approved_translations.json`

**Format** (array of pre-approved translations):
```json
[
  {
    "english_input": "flowing river",
    "approved_sanskrit_name": "नदी",
    "approved_meaning": "Water in motion; represents continuous change and life force.",
    "approved_transliteration": "nadi"
  },
  {
    "english_input": "warrior of truth",
    "approved_sanskrit_name": "सत्य योद्धा",
    "approved_meaning": "One who defends truth; embodies justice and righteousness.",
    "approved_transliteration": "satya yoddha"
  },
  ...20-30 total phrases...
]
```

**Approval Process**:
- Phrases reviewed by Sanskrit domain expert during Phase 2
- Names must be culturally appropriate + linguistically accurate
- Meanings must be 1-2 sentences + capture Sanskrit root significance
- Transliterations validated against IAST standard

**Usage in Tests**:
```python
def test_accuracy_against_fixture():
    """System translations match approved fixture with 95%+ accuracy."""
    fixture = json.load(open("tests/fixtures/approved_translations.json"))
    
    matches = 0
    for entry in fixture:
        result = translator.translate(entry["english_input"])
        if result.sanskrit_name == entry["approved_sanskrit_name"]:
            matches += 1
    
    accuracy = matches / len(fixture)
    assert accuracy >= 0.95, f"Accuracy {accuracy*100:.1f}% < 95%"
```

---

## Schema Versioning

**Current Version**: 1.0.0

**Versioning Strategy** (for future breaking changes):
- Patch version (1.0.1): Bug fixes, field additions (backward-compatible)
- Minor version (1.1.0): New optional fields, new enums
- Major version (2.0.0): Removed/renamed fields, breaking changes

**Example Migration**:
- 1.0 → 1.1: Add `language` field (optional, defaults to "en")
- 1.0 → 2.0: Remove `transliteration` field (breaking)

---

## Example Data Flows

### Flow 1: Cache Hit (Interactive Translator)

**Input**: User runs `cli translate "flowing river"` (second time)

**Data Flow**:
```
TranslationRequest: { english_input: "flowing river", normalized_key: "flowing river" }
  ↓
Cache hit: CacheEntry { accessed_count: 2, last_accessed: "2026-01-28T11:20:00Z" }
  ↓
TranslationResponse: { source: "cache", sanskrit_name: "नदी", ... }
  ↓
Output: { "english_input": "flowing river", "sanskrit_name": "नदी", ..., "source": "cache" }
```

### Flow 2: Cache Miss → API Call (With Retry)

**Input**: User runs `cli translate "warrior of light"` (first time)

**Data Flow**:
```
TranslationRequest: { english_input: "warrior of light", normalized_key: "warrior of light" }
  ↓
Cache miss
  ↓
[Retry loop: up to 3 attempts with exponential backoff]
  ├─ Attempt 1: API timeout → wait 1s → retry
  ├─ Attempt 2: API timeout → wait 2s → retry
  ├─ Attempt 3: API success
  ↓
LLMRequest sent to Azure AI Foundry
  ↓
LLMResponse: { english_input: "...", sanskrit_name: "योद्धा", meaning: "...", transliteration: "yoddha" }
  ↓
[Schema validation: pydantic TranslationResponse]
  ↓
TranslationResponse: { source: "api", created_at: "2026-01-28T11:25:00Z", ... }
  ↓
[Save to CacheEntry]
  ↓
Output to user
```

---

## Next Action

→ Proceed with contract definitions (`contracts/*.schema.json`) and quickstart guide
