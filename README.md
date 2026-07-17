# RepoGraph

> A semantic repository knowledge graph for developers and AI tools.

RepoGraph is an open-source tool that transforms a software repository into a structured, queryable knowledge graph by combining lightweight developer metadata with static code analysis.

Its goal is to help developers and AI systems understand large codebases faster by making project structure, dependencies, and architectural relationships explicit.

---

## Why RepoGraph?

As repositories grow, understanding them becomes increasingly difficult.

Developers often spend significant time answering questions like:

- Where should I implement this feature?
- Which modules depend on this component?
- What will this change affect?
- Where is this feature implemented?
- Which architectural documents relate to this module?

RepoGraph provides a semantic representation of the repository that enables these questions to be answered efficiently.

---

## Goals

- Generate a semantic graph of a repository.
- Improve repository discoverability.
- Make architectural relationships explicit.
- Validate repository metadata.
- Export a reusable graph for downstream tooling.
- Remain language-agnostic through extensible analyzers.

---

## Features (Planned)

- Metadata parsing
- Static code analysis
- Knowledge graph generation
- Graph validation
- Graph querying
- JSON export
- Incremental graph updates
- Language plugins

---

## Example

Repository

```
src/
 ├── auth/
 ├── roadmap/
 ├── interview/
 └── shared/
```

↓

RepoGraph

```
Roadmap
 ├── depends_on → Interview
 ├── related_to → ADR-001
 └── tested_by → roadmap_test
```

---

## CLI (Planned)

```bash
repograph init
repograph build
repograph validate
repograph query <node>
repograph neighbors <node>
repograph export
```

---

## Project Scope

RepoGraph focuses on repository understanding.

It does **not** aim to:

- Generate code
- Modify repositories automatically
- Replace documentation
- Act as an autonomous coding agent

Instead, it provides a structured knowledge layer that other tools can build upon.

---

## Architecture

```
Repository
      │
      ▼
Metadata Parser
      │
      ▼
Static Analysis
      │
      ▼
Graph Builder
      │
      ▼
Graph Validator
      │
      ▼
Knowledge Graph
```

---

## Roadmap

### v0.1
- CLI foundation
- Metadata parser
- Graph generation
- JSON export

### v0.2
- Validation
- Query engine
- Relationship traversal

### v0.3
- Static analysis
- Incremental updates
- Language adapters

---

## Tech Stack

- Python
- Typer
- Pydantic
- NetworkX
- Rich

---

## Contributing

RepoGraph is currently in early development.

Contributions, discussions, feature requests, and architectural feedback are welcome as the project evolves.

---

## License

TBD