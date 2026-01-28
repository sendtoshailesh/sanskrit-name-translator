# Specification Analysis Report: Consistency Review

**Analysis Date**: 2026-01-28  
**Scope**: Cross-document consistency check (spec.md, plan.md, tasks.md, constitution.md, data-model.md)  
**Status**: ⚠️ **READY WITH MANDATORY FIXES REQUIRED**

---

## Critical Issues (Blockers for Implementation)

### 🔴 D1: Duplicate Functional Requirements (FR-012, FR-013)

| Detail | Value |
|--------|-------|
| **Severity** | CRITICAL |
| **Location** | spec.md:L105, L106, L112 |
| **Issue** | **Three related problems**: (1) FR-012 appears twice (L105 and L112); (2) FR-013 duplicates FR-012 (both require "normalize input phrases"); (3) L112 conflates normalization with retry logic as single requirement |
| **Current Text** | `FR-012`: "System MUST normalize input phrases (trim whitespace, lowercase) for cache key consistency" (L105)<br/>`FR-013`: "System MUST normalize input phrases (trim whitespace, lowercase) for cache key consistency" (L106)<br/>`FR-012`: "System MUST implement retry logic for transient API failures..." (L112) |
| **Impact** | Specification ambiguity; unclear which requirement is authoritative; tasks.md cannot map consistently to duplicate FRs |
| **Recommendation** | **Consolidate into single FR-012**: "System MUST normalize input phrases (trim whitespace, lowercase) for cache consistency"; **Create new FR-013**: "System MUST implement retry logic for transient API failures (max 3 retries, exponential backoff)" |
| **Task Impact** | T012 (cache) and T024 (retry) exist, but FR mapping unclear |

---

### 🔴 A2: Corrupted Success Criterion (SC-002)

| Detail | Value |
|--------|-------|
| **Severity** | CRITICAL |
| **Location** | spec.md:L118 |
| **Issue** | Text is garbled and incoherent; missing verb; unclear meaning |
| **Current Text** | "System successfullyinteractive translator (same 10-20 phrases repeated with variations) reaches 80%+ across typical user sessions; 80% means 80% of queries reuse cached results from prior translatio errors or timeouts" |
| **Problems** | - "successfullyinteractive" is not a word (missing space/typo)<br/> - Sentence structure broken<br/> - References "prior translatio errors" (incomplete word "translatio")<br/> - Mixes cache hit rate with error handling<br/> - Incoherent logic ("80% means 80%...") |
| **Impact** | Specification quality gate failed; SC-002 is unmeasurable and untestable in current form; blocks clarity for all stakeholders |
| **Recommendation** | **Rewrite SC-002**: "Cache hit rate for repeated phrases reaches 80%+ in typical interactive translator sessions (10-20 phrases repeated with minor variations)" |
| **Task Impact** | T032 (cache hit rate measurement) cannot define clear acceptance criteria without fixed text |

---

### 🔴 I2: Constitution Alignment Violation (Auth Approach)

| Detail | Value |
|--------|-------|
| **Severity** | CRITICAL |
| **Location** | spec.md:L109 (FR-009) vs constitution.md:L17 |
| **Conflict** | **Spec requires**: "System MUST authenticate to Azure AI Foundry using shared Azure CLI credentials (via `az login`)"<br/> **Constitution requires**: "Secrets Management: follow best practices on Azure" (typically implies Key Vault or managed identity, NOT CLI credential cache) |
| **Issue** | Azure CLI credentials (`az login`) stored in cache are **not** considered "best practices" for production secrets; best practice is Key Vault or managed identity |
| **Implications** | - Implementation will violate constitution principle if using CLI credentials<br/> - Or spec needs updating if managed identity is correct approach<br/> - Both documents cannot be simultaneously satisfied without clarification |
| **Impact** | Blocks implementation until auth strategy is confirmed |
| **Recommendation** | **User decision required**: (1) If CLI credentials acceptable, update constitution.md L17 to explicitly permit: "Azure CLI credential cache is acceptable for local CLI tools"; (2) If Key Vault required, update spec.md FR-009 to: "System MUST authenticate to Azure AI Foundry using managed identity or Key Vault secrets (not CLI credential cache)" |
| **Task Impact** | T011 (auth setup) cannot proceed without confirmed approach |

---

## High-Priority Issues (Should Fix Before Implementation)

### A1: FR-001 Contains Implementation Leakage

| Detail | Value |
|--------|-------|
| **Severity** | HIGH |
| **Location** | spec.md:L93 |
| **Issue** | Requirement describes implementation detail (prompt format) instead of user-facing behavior |
| **Current Text** | "System MUST accept English phraseswith a well-defined prompt requesting JSON output with fields: `english_input`, `sanskrit_name`, `meaning`..." |
| **Problem** | "with a well-defined prompt" is NOT a user requirement—it's an implementation detail (belongs in research.md, not spec.md) |
| **Recommendation** | **Rewrite FR-001**: "System MUST accept English phrases via command-line argument or stdin and return Sanskrit translations" (remove prompt details) |
| **Spec Principle** | Success Criteria guidelines state: "No mention of frameworks, languages, databases, or tools" (prompts are implementation tools) |

---

### A3: SC-004 Mixes Two Distinct Concerns

| Detail | Value |
|--------|-------|
| **Severity** | HIGH |
| **Location** | spec.md:L124 |
| **Issue** | Single success criterion conflates error handling quality with meaning accuracy |
| **Current Text** | "Error messages are clear and actionable; 90% of users can troubleshoot issues without external help; meaning (1-2 sentences) accurately captures Sanskrit root significance and connection to English phrase" |
| **Problems** | - Two independent outcomes (error clarity ≠ meaning accuracy)<br/> - Different measurement approaches (user study vs translation accuracy)<br/> - Different phases (US3 error handling vs US1 translation quality)<br/> - Difficult to test independently |
| **Recommendation** | **Split into two criteria**:<br/> SC-004a: "Error messages are clear and actionable; 90% of users can troubleshoot issues without external help"<br/> SC-004b (move to accuracy section): "Meaning field accurately captures Sanskrit root significance in 1-2 sentences" |
| **Task Impact** | T037 (error handling tests) and T018 (accuracy tests) map to different concerns; current criterion confuses both |

---

### I1: FR-012/FR-013 Redundancy Not Addressed in Tasks

| Detail | Value |
|--------|-------|
| **Severity** | HIGH |
| **Location** | tasks.md Phase 2 vs spec.md requirements |
| **Issue** | T012 (cache implementation) should implement normalization, but unclear which FR it satisfies (FR-012 or FR-013?) due to duplicate FRs in spec |
| **Impact** | Traceability broken; code reviewers cannot verify requirement coverage |
| **Recommendation** | After consolidating FRs in spec.md, update tasks.md T012 description to explicitly reference: "T012 implements FR-012 (normalization for cache consistency)" |

---

### I3: FR Requirement Count Mismatch in Spec vs Tasks

| Detail | Value |
|--------|-------|
| **Severity** | MEDIUM |
| **Location** | spec.md vs tasks.md traceability |
| **Issue** | Spec lists 13 FRs (including duplicate FR-012 and variant FR-007a); tasks.md references only ~8 FRs by ID; no explicit FR→Task mapping table provided |
| **Impact** | Difficult to audit requirement coverage without manual cross-reference; code reviewers lack traceability matrix |
| **Recommendation** | Create explicit FR→Task mapping in tasks.md (after Phase 1 header):<br/> ```<br/> FR-001 → T023 (translator service), T025 (CLI input)<br/> FR-002 → T023, T024 (retry logic)<br/> FR-003 → T018 (schema validation)<br/> ...etc<br/> ``` |

---

## Medium-Priority Issues (Can Fix Before or During Implementation)

### D2: Duplicate FR-007 / FR-007a (Cache Flushing)

| Detail | Value |
|--------|-------|
| **Severity** | HIGH |
| **Location** | spec.md:L107-L108 |
| **Issue** | Both FR-007 and FR-007a address `--flush-cache` flag; FR-007a is redundant variant with added context |
| **Current Text** | FR-007: "System MUST provide `--no-cache` flag to bypass cache and force LLM call"<br/> FR-007a: "System MUST provide `--flush-cache` command to clear all cached translations..." |
| **Actually** | FR-007 addresses `--no-cache`; FR-007a is separate (not duplicate of FR-007) but variant of same cache-control feature family |
| **Recommendation** | Keep both, but rename for clarity:<br/> FR-007: "`--no-cache` flag disables cache for single query"<br/> FR-008: "`--flush-cache` command clears all cached translations" (renumber subsequent FRs) |
| **Impact** | Low; both features needed; naming just clearer |

---

### U1: SC-003 Vague on "Typical Usage Patterns"

| Detail | Value |
|--------|-------|
| **Severity** | MEDIUM |
| **Location** | spec.md:L120, Edge Cases:L157 |
| **Issue** | SC-003 requires "80%+ cache hit rate for typical usage patterns" but doesn't define what "typical" means |
| **Current Text** | "Cache hit rate for repeated phrases reaches 80%+ in typical usage patterns" |
| **Undefined** | - Per-session average or global average?<br/> - After how many queries (warm-up period)?<br/> - With how much phrase variation allowed?<br/> - P50, P95, or P99 metric? |
| **Recommendation** | **Refine SC-003**: "In interactive translator sessions with 10+ repeated phrases (with minor variations), cache hit rate reaches 80%+ after first 5 queries (warm-up period)" |
| **Task Impact** | T032 (cache hit rate measurement) needs clear definition to write valid test |

---

### U2: Cache Retention Policy Undocumented

| Detail | Value |
|--------|-------|
| **Severity** | MEDIUM |
| **Location** | spec.md Edge Cases:L157 |
| **Issue** | Edge case asks "How long is cache retained?" but Assumptions section doesn't answer it |
| **Current** | Edge case listed; no corresponding answer in Assumptions |
| **Recommendation** | Add to Assumptions section:<br/> "**Cache Retention**: Cache is retained indefinitely until manual `--flush-cache` command or application re-installation; no TTL (time-to-live) applied in MVP. Future versions may add configurable TTL." |
| **Task Impact** | T012 (cache implementation) needs to know if TTL logic required |

---

### U3: Output Format Requirements Incomplete

| Detail | Value |
|--------|-------|
| **Severity** | MEDIUM |
| **Location** | spec.md:L103 |
| **Issue** | FR-004 specifies "JSON (default)" and "text" formats but unclear if this list is exhaustive |
| **Current Text** | "System MUST support JSON output format (default) and human-readable text format (via `--format text` flag)" |
| **Ambiguity** | Could CSV, YAML, or other formats be added later? Is scope explicitly limited to two formats? |
| **Recommendation** | **Clarify FR-004**: "System MUST support JSON (default) and human-readable text (`--format text`) output formats. Future formats (CSV, YAML, etc.) deferred to P3." |
| **Task Impact** | T025 (CLI implementation) should explicitly code for only two formats (prevents scope creep) |

---

### T1: Terminology Inconsistency - "meaning" Field

| Detail | Value |
|--------|-------|
| **Severity** | MEDIUM |
| **Location** | spec.md vs data-model.md |
| **Inconsistency** | Spec.md L98: "1-2 sentence brief definition capturing Sanskrit root and English interpretation"<br/> data-model.md L76: "meaning 10-500 chars" (no sentence count specified) |
| **Issue** | Unclear which constraint is authoritative; pydantic model should enforce sentence count but doesn't |
| **Recommendation** | **Update data-model.md constraint**: "meaning: 10-500 chars (1-2 sentences) capturing Sanskrit root + English interpretation; validated in pydantic model" |
| **Task Impact** | T009 (pydantic models) should add sentence count validation if enforceable |

---

### T2: Terminology Drift - Azure Service Names

| Detail | Value |
|--------|-------|
| **Severity** | LOW |
| **Location** | spec.md, constitution.md, plan.md |
| **Inconsistency** | Spec.md: "Azure AI Foundry"<br/> Constitution.md: "Azure platform"<br/> Plan.md: Both used interchangeably |
| **Issue** | Unclear if these are equivalent or different services |
| **Recommendation** | **Standardize**: Use "Azure AI Foundry" consistently (research.md#1 confirms this is the chosen provider); update constitution.md L1 and plan.md to use same term |
| **Task Impact** | Minimal (documentation clarity only) |

---

## Coverage Analysis

### Requirements → Task Mapping

| Requirement | Mapped Tasks | Coverage Status | Notes |
|-------------|--------------|-----------------|-------|
| FR-001 (accept phrases) | T023, T025 | ✅ Complete | Phrase input via arg/stdin |
| FR-002 (Azure API call) | T023, T024 | ✅ Complete | Translator service + retry |
| FR-003 (validate schema) | T018 | ✅ Complete | Contract testing |
| FR-004 (output formats) | T025 | ⚠️ Partial | JSON/text only |
| FR-005 (cache storage) | T012 | ✅ Complete | File-based cache |
| FR-006 (cache hit path) | T012 | ✅ Complete | Cache lookup logic |
| FR-007 (--no-cache flag) | T027 | ⚠️ Unclear | Flag logic task needs explicit reference |
| FR-007a (--flush-cache) | T027 | ⚠️ Unclear | Variant of FR-007; same task? |
| FR-008 (error handling) | T037, T041 | ✅ Complete | US3 error tests + impl |
| FR-009 (Azure auth) | T011 | 🔴 BLOCKED | Auth approach unresolved (constitution conflict) |
| FR-011 (env vars) | T008 | ✅ Complete | Config module |
| FR-012/FR-013 (normalize) | T012 | ⚠️ Duplicate | FRs conflate normalization + retry |
| **SC-001** (response time <2s/<5s) | T021, T056 | ✅ Complete | Integration tests |
| **SC-002** (80% cache hit) | T032 | 🔴 BLOCKED | Text corrupted; criterion unmeasurable |
| **SC-003** (cache hit "typical") | T032 | ⚠️ Vague | Definition of "typical" unclear |
| **SC-004** (error clarity + meaning) | T037, T018 | ⚠️ Mixed | Two concerns conflated |
| **SC-005** (95% accuracy) | T019 | ✅ Complete | Accuracy regression test |
| **SC-006** (verbose debugging) | T041 | ✅ Complete | Verbose logging |
| **SC-007** (80% coverage) | T052 | ✅ Complete | Coverage measurement |
| **SC-008** (scenarios pass) | T056 | ✅ Complete | End-to-end test |
| **SC-009** (95% regression) | T019 | ✅ Complete | Accuracy test suite |

**Coverage Summary**: 12/13 FRs mapped (92%); 9/9 SCs mapped; all 4 USs fully covered

---

## Constitution Alignment Checklist

| Principle | Spec Alignment | Status | Notes |
|-----------|----------------|--------|-------|
| **I. CLI-First Design** | ✅ Fully aligned | PASS | CLI args, stdin, JSON/text output, stderr for errors |
| **II. LLM Integration Standards** | ⚠️ Partially (FR-001 leaks implementation) | CONCERN | Spec mentions "prompt" (implementation detail) |
| **III. Test-First (TDD)** | ✅ Fully aligned | PASS | tasks.md organized test-first per constitution |
| **IV. Caching & Performance** | ✅ Fully aligned | PASS | Cache requirements clear; performance metrics defined |
| **V. Error Handling & Observability** | ✅ Fully aligned | PASS | Structured logging, clear messages, verbose mode |
| **Auth (Secrets Management)** | 🔴 **CONFLICT** | **FAIL** | FR-009 uses CLI credentials; constitution requires "best practices" (Key Vault/identity) |

**Constitution Verdict**: 4/5 principles satisfied; 1 CRITICAL conflict (auth approach)

---

## Summary Statistics

| Metric | Count | Status |
|--------|-------|--------|
| **Functional Requirements** | 13 (12 unique + 1 dup) | ⚠️ |
| **Success Criteria** | 9 | ✅ |
| **User Stories** | 4 | ✅ |
| **Tasks** | 58 | ✅ |
| **FR→Task Coverage** | 12/13 (92%) | ✅ |
| **CRITICAL Blockers** | 3 | 🔴 |
| **HIGH Issues** | 5 | ⚠️ |
| **MEDIUM Issues** | 5 | ⚠️ |
| **LOW Issues** | 2 | ℹ️ |
| **Total Findings** | 15 | ⚠️ |

---

## Recommended Remediation Sequence

### Phase 1: Fix CRITICAL Blockers (5 min)
1. ✏️ Consolidate FR-012/FR-013 → single FR-012 + new FR-013 (retry logic)
2. ✏️ Rewrite SC-002 (fix corrupted text)
3. 🤔 **Clarify FR-009 auth approach** → requires user input (constitution vs spec)

### Phase 2: Fix HIGH Issues (10 min)
4. ✏️ Rewrite FR-001 (remove implementation leakage)
5. ✏️ Split SC-004 (two concerns → two criteria)
6. ✏️ Add FR→Task mapping table to tasks.md
7. ✏️ Rename FR-007/FR-007a for clarity

### Phase 3: Fix MEDIUM Issues (5 min)
8. ✏️ Refine SC-003 (define "typical usage")
9. ✏️ Document cache retention policy in Assumptions
10. ✏️ Clarify FR-004 output format scope
11. ✏️ Update data-model.md "meaning" constraint
12. ✏️ Standardize terminology (Azure AI Foundry)

---

## Readiness Assessment

**Current Status**: ⚠️ **NOT READY FOR IMPLEMENTATION**

**Blockers**:
- 🔴 FR-012/FR-013 duplication unresolved
- 🔴 SC-002 corrupted (unmeasurable)
- 🔴 FR-009 contradicts constitution (auth approach)

**Next Step**: Resolve CRITICAL blockers before proceeding to `/speckit.implement`

**Estimated Fix Time**: 15-20 minutes total for all recommended remediations

---

**Analysis Completed**: 2026-01-28 | **Analyst**: GitHub Copilot | **Mode**: speckit.analyze
