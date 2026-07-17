# Contributing to RepoGraph

Thank you for your interest in RepoGraph.

Our goal is to build a simple, deterministic, and extensible repository knowledge graph that works across languages and tooling ecosystems.

---

# Philosophy

RepoGraph prioritizes:

- Simplicity
- Predictability
- Maintainability
- Extensibility

Avoid unnecessary abstractions or dependencies.

---

# Development Setup

Clone the repository.

```bash
git clone https://github.com/<username>/RepoGraph.git
cd RepoGraph
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate it.

Windows

```bash
.venv\Scripts\activate
```

Linux/macOS

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -e .
```

---

# Running Tests

```bash
pytest
```

Every contribution should include tests when applicable.

---

# Project Structure

```
src/
    repograph/

tests/

docs/
```

---

# Code Style

- Use type hints.
- Prefer small functions.
- Keep modules focused.
- Write descriptive names.
- Avoid unnecessary comments.
- Keep the CLI thin.
- Put business logic in the core package.

---

# Metadata Changes

If introducing new metadata fields:

- Update `docs/metadata-spec.md`
- Add parser support
- Add validator support
- Add tests
- Preserve backward compatibility whenever possible

---

# Pull Requests

Before opening a PR, ensure:

- Tests pass.
- Documentation is updated.
- New features include tests.
- Public APIs are documented.
- No unnecessary dependencies are introduced.

---

# Issue Guidelines

When reporting bugs, include:

- Operating system
- Python version
- RepoGraph version
- Expected behavior
- Actual behavior
- Steps to reproduce

---

# Design Principles

When in doubt:

- Prefer explicit over implicit.
- Keep the core language-agnostic.
- Build adapters instead of embedding platform-specific logic.
- Optimize for maintainability over cleverness.

Thank you for contributing!
