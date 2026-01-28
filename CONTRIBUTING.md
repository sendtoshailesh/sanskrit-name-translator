# Contributing to Sanskrit Name Translator

Thank you for your interest in contributing! This document provides guidelines and instructions for getting involved.

## Code of Conduct

Be respectful, inclusive, and professional. We are committed to providing a welcoming and inspiring community for all. Any form of harassment or discrimination will not be tolerated.

## How to Contribute

### Reporting Issues

Found a bug or have a feature request? Please check [Issues](https://github.com/sendtoshailesh/sanskrit-name-translator/issues) first to avoid duplicates.

**To report an issue:**
1. Go to [Issues](https://github.com/sendtoshailesh/sanskrit-name-translator/issues)
2. Click "New Issue"
3. Use the provided template and include:
   - Clear title describing the problem
   - Detailed description of the issue
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Python version, OS, relevant environment info

### Resolving Critical Blockers

Before implementation begins, we need help resolving 3 critical blockers documented in [analyzed-issues.md](specs/1-translate-phrase/analyzed-issues.md):

1. **[Issue #1] FR-012/FR-013 Duplication**
   - Consolidate duplicate normalization requirements
   - Difficulty: 🟢 Low (1-2 hours)
   - See: [Analyzed Issues](specs/1-translate-phrase/analyzed-issues.md#-d1-duplicate-functional-requirements-fr-012-fr-013)

2. **[Issue #2] SC-002 Corrupted Text**
   - Fix garbled success criterion text
   - Difficulty: 🟢 Low (30 min)
   - See: [Analyzed Issues](specs/1-translate-phrase/analyzed-issues.md#-a2-corrupted-success-criterion-sc-002)

3. **[Issue #3] FR-009 Constitution Conflict**
   - Resolve Azure authentication approach conflict
   - Difficulty: 🟡 Medium (requires decision, 1-2 hours)
   - See: [Analyzed Issues](specs/1-translate-phrase/analyzed-issues.md#-i2-constitution-alignment-violation-auth-approach)

### Contributing Code

We follow a **specification-driven, test-first approach** (TDD). All features start with tests.

#### Setup Development Environment

```bash
# Clone the repository
git clone https://github.com/sendtoshailesh/sanskrit-name-translator.git
cd sanskrit-name-translator

# Install dependencies
poetry install

# Verify setup
poetry run pytest tests/ -v

# Run linters
poetry run black --check src/ tests/
poetry run flake8 src/ tests/
poetry run isort --check src/ tests/
```

#### Development Workflow

1. **Pick a task from [tasks.md](specs/1-translate-phrase/tasks.md)**
   - Start with Phase 1 (Setup) or Phase 2 (Foundation)
   - Task format: `[ID] [P?] [Story] Description`
   - Example: `T001 Create project structure per plan.md`

2. **Create a feature branch**
   ```bash
   git checkout -b 001-project-structure
   # Format: [task-id]-[brief-description]
   ```

3. **Follow TDD: Red-Green-Refactor**
   ```
   RED:    Write test first (tests should FAIL)
   GREEN:  Implement code (make tests PASS)
   REFACTOR: Improve code quality
   ```

4. **Reference the task in commits**
   ```bash
   git commit -m "T001: Create project structure

   - Create src/, tests/, scripts/ directories per plan.md
   - Initialize __init__.py files
   - Add .gitignore for Python artifacts

   Implements: T001 (Phase 1, Setup & Project Initialization)"
   ```

5. **Ensure code quality before pushing**
   ```bash
   # Run tests
   poetry run pytest tests/ -v --cov=src

   # Format code
   poetry run black src/ tests/
   poetry run isort src/ tests/

   # Check linting
   poetry run flake8 src/ tests/

   # Type checking (strict mode)
   poetry run mypy src/ --strict
   ```

6. **Push and create a Pull Request**
   ```bash
   git push origin 001-project-structure
   ```

#### Pull Request Checklist

Before submitting a PR, ensure:

- ✅ Tests written FIRST (TDD, red-green-refactor)
- ✅ All tests passing: `poetry run pytest tests/ -v`
- ✅ Code coverage ≥80% (translator core, LLM, cache): `poetry run pytest --cov=src`
- ✅ Linting passes: `poetry run black src/ && poetry run flake8 src/`
- ✅ Type checking strict mode: `poetry run mypy src/ --strict`
- ✅ Code formatted: `poetry run isort src/`
- ✅ Docstrings added: All functions/classes documented
- ✅ References task ID: Commit/PR mentions `T###`
- ✅ Updates relevant docs: spec.md, plan.md, or README if changed behavior

### Improving Documentation

Documentation is critical! Consider contributing:

1. **Developer Guides**
   - Setup instructions
   - Local testing guide
   - Debugging tips

2. **Architecture Docs**
   - Design decisions and rationale
   - API documentation
   - Module docstrings

3. **Examples**
   - Usage examples
   - Error handling patterns
   - Best practices

4. **Fixes**
   - Typos and grammar
   - Clarifications
   - Better explanations

## Development Standards

### Code Style

We follow PEP 8 with these tools (auto-enforced in CI):

```bash
# Format code
poetry run black src/ tests/

# Sort imports
poetry run isort src/ tests/

# Lint
poetry run flake8 src/ tests/

# Type checking (strict)
poetry run mypy src/ --strict
```

### Testing Requirements

- **Coverage**: ≥80% (translator core, LLM interface, cache layer)
- **Test Organization**:
  - `tests/unit/` - Unit tests (individual functions)
  - `tests/integration/` - Integration tests (full workflows)
  - `tests/contract/` - Contract tests (schema validation)
  - `tests/fixtures/` - Test data and approved translations

### Commit Message Format

```
T### [PHASE] [COMPONENT]: Brief description (50 chars max)

Detailed explanation of what changed and why.
- Bullet point for each logical change
- Reference related requirements: Implements FR-001, SC-005

Fixes: #issue-number (if applicable)
```

Example:
```
T023 [Phase 3] [Translator]: Implement Azure API client

- Create Translator service class with LLM call logic
- Add request validation and response schema checking
- Implement exponential backoff retry (3x, max 5s)
- Add unit tests for success and failure paths
- Add integration test with mock Azure API

Implements: FR-002 (Azure API call), FR-003 (schema validation)
Related: research.md #1 (Azure SDK), research.md #6 (retry logic)
```

## Implementation Phases

Work on tasks in priority order:

| Phase | Purpose | Priority | Status |
|-------|---------|----------|--------|
| **1** | Setup & initialization | 🔴 First | 7 tasks |
| **2** | Foundation (BLOCKING) | 🔴 First | 10 tasks |
| **3** | US1: Single phrase (P1) | 🟠 Second | 11 tasks |
| **4** | US2: Caching (P2) | 🟡 Third | 7 tasks |
| **4b** | US3: Error handling (P2) | 🟡 Third | 7 tasks |
| **5** | US4: Batch (P3) | 🟢 Later | 5 tasks |
| **6** | Polish & release | 🟢 Last | 11 tasks |

**Key**: Phase 2 tasks **must complete before** any user story implementation.

## Questions?

- **Project questions**: Check [README.md](README.md)
- **Specification questions**: See [spec.md](specs/1-translate-phrase/spec.md)
- **Task details**: See [tasks.md](specs/1-translate-phrase/tasks.md)
- **Architecture questions**: See [plan.md](specs/1-translate-phrase/plan.md)
- **Design questions**: See [data-model.md](specs/1-translate-phrase/data-model.md)

## License

By contributing, you agree that your contributions will be licensed under the same [MIT License](LICENSE) as the project.

## Thank You! 🙏

Your contributions make this project better. We're excited to work with you!

---

**Last Updated**: 2026-01-28  
**Version**: 1.0.0
