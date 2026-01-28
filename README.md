# Sanskrit Name Translator CLI

A command-line tool for translating English phrases to Sanskrit names using Azure AI Foundry. Built with test-first methodology, comprehensive error handling, and production-ready caching.

[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-specification%20ready-yellow.svg)](#current-status)

## 🎯 Overview

The Sanskrit Name Translator CLI helps users discover meaningful Sanskrit names based on English concepts. For example:
- **"flowing river"** → नदी (*nadī*) - Water in motion; represents continuous change and adaptability
- **"warrior of truth"** → सत्यवीर (*satyavīr*) - One who fights for truth with courage

Perfect for naming applications, projects, and concepts with Sanskrit heritage.

## ✨ Features

- **Single Phrase Translation** (P1 - MVP)
  - CLI-based input via arguments or stdin
  - JSON and human-readable text output formats
  - Real-time translation using Azure AI Foundry

- **Smart Caching** (P2)
  - <100ms cache hits for repeated phrases
  - File-based persistent cache across sessions
  - Manual cache flushing with `--flush-cache`

- **Robust Error Handling** (P2)
  - Clear, actionable error messages
  - Verbose debugging mode with structured JSON logs
  - Automatic retry with exponential backoff for transient failures

- **Batch Translation** (P3)
  - Translate multiple phrases from file or command-line
  - Parallel processing support (future phase)

## 📋 Project Status

### Current Phase: Specification & Planning ✅

This repository contains the **complete specification-driven development** from constitution through implementation roadmap:

- ✅ **Constitution** (5 core principles, governance model)
- ✅ **Feature Specification** (4 user stories, 13 functional requirements)
- ✅ **Technical Planning** (11 technology decisions, 3 API contracts)
- ✅ **Data Model & Design** (4 core entities, domain constraints)
- ✅ **Implementation Tasks** (58 actionable tasks, 7 phases, test-first TDD)
- ✅ **Consistency Analysis** (15 issues identified, 3 critical blockers documented)

### Next Phase: Implementation 🚀

**Ready to begin after resolving 3 critical blockers** (see [Issues](#issues--blockers) below).

## 🏗️ Project Structure

```
.
├── .specify/                    # Specification kit configuration
│   ├── memory/
│   │   └── constitution.md     # Project constitution (5 principles)
│   ├── templates/              # Workflow templates
│   └── scripts/                # Automation scripts
├── specs/1-translate-phrase/   # Feature specification & design
│   ├── spec.md                 # Feature specification
│   ├── plan.md                 # Implementation plan
│   ├── research.md             # 11 technology decisions
│   ├── data-model.md           # Domain model & entities
│   ├── quickstart.md           # Developer setup guide
│   ├── tasks.md                # 58 implementation tasks
│   ├── contracts/              # API contract schemas (JSON)
│   ├── checklists/             # Quality assurance checklists
│   └── analyzed-issues.md      # Consistency analysis report
├── src/                        # (Phase 2) Python source code
│   ├── __init__.py
│   ├── cli.py                  # CLI interface
│   ├── config.py               # Configuration management
│   ├── models.py               # Pydantic data models
│   ├── services/
│   │   ├── translator.py       # LLM translation logic
│   │   ├── cache.py            # Cache layer
│   │   ├── logger.py           # Structured JSON logging
│   │   └── auth.py             # Azure authentication
│   └── utils/
│       └── prompts.py          # LLM prompt templates
├── tests/                      # (Phase 2) Test suite
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   ├── contract/               # Contract/schema tests
│   └── fixtures/               # Test data & fixtures
├── scripts/                    # Setup and CI/CD scripts
├── pyproject.toml              # Poetry dependency management
├── pytest.ini                  # Pytest configuration
├── .gitignore                  # Git ignore rules
├── CONTRIBUTING.md             # Contributing guidelines
├── LICENSE                     # MIT License
└── README.md                   # This file
```

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Poetry (dependency management)
- Azure CLI (`az` command)
- Azure AI Foundry credentials

### Installation & Setup

```bash
# Clone repository
git clone https://github.com/sendtoshailesh/sanskrit-name-translator.git
cd sanskrit-name-translator

# Install dependencies
poetry install

# Configure Azure credentials
az login  # Authenticate with Azure

# Set environment variables
cp .env.example .env
# Edit .env with your AZURE_ENDPOINT and AZURE_MODEL_NAME
export AZURE_ENDPOINT="your-endpoint"
export AZURE_MODEL_NAME="your-model-name"

# Run tests
poetry run pytest tests/ -v

# Use the CLI
poetry run cli translate "flowing river"
```

### Example Usage

```bash
# Single phrase (JSON output)
$ cli translate "warrior of truth"
{
  "english_input": "warrior of truth",
  "sanskrit_name": "सत्यवीर",
  "meaning": "One who fights for truth with unwavering courage...",
  "transliteration": "satyavir",
  "source": "api",
  "created_at": "2026-01-28T15:32:00Z"
}

# Human-readable format
$ cli translate --format text "flowing river"
Sanskrit Name: नदी (nadī)
Meaning: Water in motion; represents continuous change and adaptability
Transliteration: nadi
Cached: false

# Bypass cache
$ cli translate --no-cache "flowing river"

# Flush cache
$ cli --flush-cache

# Verbose debugging
$ cli translate --verbose "flowing river" 2>&1 | jq .
```

## 📚 Documentation

### For Understanding the Project
1. **[Constitution](.specify/memory/constitution.md)** - Start here to understand 5 core principles
2. **[Feature Specification](specs/1-translate-phrase/spec.md)** - 4 user stories with acceptance criteria
3. **[Implementation Plan](specs/1-translate-phrase/plan.md)** - Technical architecture overview
4. **[Technology Decisions](specs/1-translate-phrase/research.md)** - Why we chose each technology

### For Development
1. **[Developer Quickstart](specs/1-translate-phrase/quickstart.md)** - Local setup and TDD workflow
2. **[Data Model](specs/1-translate-phrase/data-model.md)** - Domain entities and validation rules
3. **[Implementation Tasks](specs/1-translate-phrase/tasks.md)** - 58 actionable tasks (7 phases)

### For Contributing
1. **[Contributing Guidelines](CONTRIBUTING.md)** - How to contribute
2. **[Issues & Blockers](#issues--blockers)** - Known issues to resolve before implementation

## 🏆 Architecture

### High-Level Flow
```
User Input (CLI arg/stdin)
    ↓
Input Validation & Normalization
    ↓
Cache Lookup (key = normalized phrase)
    ├─ HIT → Return cached response (< 100ms)
    ├─ MISS → Proceed to LLM
    ↓
LLM API Call (Azure AI Foundry)
    ├─ Retry on transient failures (3x, exponential backoff)
    ├─ Validate response against schema
    ↓
Cache Storage & Return
    ↓
Output Formatting (JSON / text)
    ↓
User Output (stdout)
```

### Technology Stack
- **Language**: Python 3.11+
- **CLI Framework**: click
- **LLM Provider**: Azure AI Foundry (azure-ai-inference SDK)
- **Data Validation**: Pydantic v2
- **Caching**: File-based JSON with atomic writes
- **Logging**: Structured JSON (python-json-logger)
- **Retry Logic**: tenacity (exponential backoff)
- **Testing**: pytest + pytest-cov (80%+ coverage required)
- **Dependency Management**: Poetry with pinned versions

## 📊 Issues & Blockers

### 🔴 CRITICAL (Must resolve before implementation)

1. **FR-012/FR-013 Duplication** [Issue #1]
   - Two identical requirements for input phrase normalization
   - **Status**: Identified in [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md)
   - **Action**: Consolidate into single requirement

2. **SC-002 Corrupted Text** [Issue #2]
   - Success criterion text is garbled (unmeasurable)
   - **Status**: Identified in [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md)
   - **Action**: Rewrite SC-002 for clarity and measurability

3. **FR-009 Constitution Conflict** [Issue #3]
   - Specification vs Constitution disagreement on authentication approach
   - **Status**: Documented in [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md)
   - **Action**: Confirm whether to use Azure CLI credentials or Key Vault

### ⚠️ HIGH (Should fix before implementation)

- FR-001 implementation leakage (remove prompt details from requirement)
- SC-004 mixed concerns (split error clarity from meaning accuracy)
- FR→Task mapping not explicit (add traceability matrix)
- FR-007/FR-007a naming confusion (clarify cache control features)

### 📋 See Full Details
→ [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md) - Complete consistency analysis with 15 findings

## ✅ Quality Gates

All code must meet these standards **before merge**:

- **Code Coverage**: ≥80% (translator core, LLM interface, cache layer)
- **Tests**: 100% pass rate (unit, integration, contract tests)
- **Accuracy**: ≥95% on pre-approved test fixture
- **Linting**: 0 issues (black, flake8, isort)
- **Type Checking**: strict mode (mypy)
- **Documentation**: 100% module docstrings
- **Performance**: <2s cached, <5s API (SC-001)
- **Cache Speed**: <100ms for repeated phrases (SC-002)

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to report issues
- Development setup
- Coding standards
- Pull request process
- Commit message conventions

### Quick Contribution Ideas
1. **Resolve critical blockers** (see [Issues & Blockers](#issues--blockers))
2. **Implement Phase 1 tasks** (setup & project initialization)
3. **Improve documentation** (especially quickstart guides)
4. **Enhance error messages** (US3 error handling)
5. **Add batch translation support** (US4, P3)

## 📈 Roadmap

| Phase | Scope | Status | Tasks |
|-------|-------|--------|-------|
| **1. Setup** | Project initialization | 📋 Ready | 7 tasks |
| **2. Foundation** | Core infrastructure | 📋 Ready | 10 tasks (BLOCKING) |
| **3. US1: MVP** | Single phrase translation | 📋 Ready | 11 tasks (P1) |
| **4. US2+US3** | Caching & error handling | 📋 Ready | 14 tasks (P2) |
| **5. US4** | Batch translation | 📋 Ready | 5 tasks (P3) |
| **6. Polish** | Testing, docs, release | 📋 Ready | 11 tasks |

**Estimated Timeline**: 
- MVP (US1 only): 2-3 weeks with focused pair
- Full Release (US1-4): 8-10 weeks with single developer

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🙋 Support & Questions

- **Questions about architecture?** See [Implementation Plan](specs/1-translate-phrase/plan.md)
- **Questions about requirements?** See [Feature Specification](specs/1-translate-phrase/spec.md)
- **Questions about status?** See [Implementation Tasks](specs/1-translate-phrase/tasks.md)
- **Issues found?** Open a GitHub issue or see [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md)

## 👥 Maintainers

- **Project Lead**: Shailesh Mishra (@sendtoshailesh)
- **Design & Specification**: GitHub Copilot (AI Agent)
- **Community**: Open to contributors!

## 🎓 Learn From This Project

This repository demonstrates:
- ✅ **Specification-Driven Development** - Complete spec-before-code workflow
- ✅ **Test-First Methodology** - TDD enforced throughout tasks
- ✅ **Architecture Documentation** - Technology decisions with rationale
- ✅ **Open Source Best Practices** - Governance, clarity, contributor-friendly
- ✅ **Project Constitution** - Clear principles guiding all decisions

Perfect for teams learning how to structure projects professionally!

---

**Last Updated**: 2026-01-28  
**Project Status**: 📋 Specification Complete | 🚀 Ready to Implement (after resolving 3 critical blockers)  
**Version**: 0.1.0-alpha (specification phase)
