# Sanskrit Name Translator Constitution

## Core Principles

### I. CLI-First Design
The Sanskrit name translator is fundamentally a command-line application. All features must be accessible and testable via CLI. The application accepts English phrases via arguments or stdin and outputs Sanskrit names via stdout in both JSON and human-readable formats. Error messages must go to stderr for proper piping and scripting support.

### II. LLM Integration Standards
LLM calls are the core translation mechanism. All requests to language models MUST include explicit prompts defining the output format (JSON with fields: english_input, sanskrit_name, meaning, transliteration). Responses must be validated against expected schema before use. API keys and endpoints are externalized via environment variables; no hardcoded credentials allowed.

### III. Test-First for Translation Logic (NON-NEGOTIABLE)
TDD mandatory: Test cases written first for translation quality, error handling, and API integration. Tests MUST cover: valid English phrases, edge cases (numbers, special characters), API timeouts, rate limiting, malformed LLM responses. Red-Green-Refactor cycle strictly enforced before feature merge.

### IV. Caching & Performance
Repeated queries for identical English phrases MUST return cached Sanskrit translations without re-invoking the LLM. Cache key is the normalized English input; cache storage can be in-memory or file-based. Cache invalidation policy must be documented. This reduces costs and latency.

### V. Robust Error Handling & Observability
All errors (network failures, LLM API errors, invalid input, cache issues) must be reported with structured logging (JSON format with timestamp, level, message, context). Users see clear, actionable error messages. Debugging is enabled via verbose flag; logs include request/response payloads when in debug mode.

## Technical Constraints

**Platform: use strctly Azure platform with most of serverless services
**Language/Runtime**: Python 3.11+ (or language specified in plan.md)  
**LLM Provider**: Azure AI Foundry (or compatible provider; endpoint/model configurable via environment)  
**Input/Output Format**: Text (stdin/args) → JSON or pretty-printed human-readable output  
**Storage**: Optional file-based cache for translations (optional, no external database required for MVP)  
**Dependency Management**: Use poetry/pip with pinned versions; lock file required in repository  
**Secrets Management**: follow best practices on Azure 

## Development Workflow

**Code Organization**: Single project structure with `src/`, `tests/`, `scripts/` directories at repository root  
**Branch Naming**: Feature branches use format `[###-feature-name]`; commits must reference task IDs  
**Testing Gates**: All features require 80%+ code coverage (translator core, LLM interface, cache layer); integration tests for end-to-end CLI flow required before merge  
**Review Process**: All PRs must verify: (1) Tests pass and coverage maintained, (2) Error handling complete, (3) Backward compatibility or migration documented  

## Governance

This constitution supersedes all ad-hoc development practices. Amendments require:
- Documentation of the rationale (what principle changed and why)
- Approval from project maintainers
- Propagation to affected templates (plan, spec, tasks) with explicit migration notes

All PRs/code reviews MUST verify compliance with these principles. Use `.specify/templates/commands/` guidance for runtime development workflow.

**Version**: 1.0.0 | **Ratified**: 2026-01-28 | **Last Amended**: 2026-01-28
