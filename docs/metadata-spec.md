# Metadata Specification

Version: **0.1.0 (Draft)**

---

# Overview

RepoGraph builds a semantic knowledge graph by combining lightweight developer-defined metadata with static code analysis.

This document defines the metadata syntax, supported node types, relationships, and validation rules used by RepoGraph.

The metadata format is intentionally simple, human-readable, and language-agnostic.

---

# Design Principles

Metadata should:

- Be easy to read.
- Be easy to maintain.
- Avoid duplication.
- Complement static analysis rather than replace it.
- Remain language-independent.
- Be deterministic to parse.

---

# Metadata Block

Metadata is written as a structured block immediately above the module, class, file, or function it describes.

Example:

```text
@Module RoadmapScheduler

@Purpose
Generates personalized learning schedules.

@Depends
PacingEngine
RoadmapRepository

@Implements
RoadmapGeneration

@TestedBy
roadmap_scheduler_test

@Related
ADR-001
```

---

# Supported Fields

## @Module

Unique module identifier.

Example

```text
@Module RoadmapScheduler
```

Required

✅ Yes

---

## @Purpose

Short description of the module.

Example

```text
@Purpose
Schedules roadmap nodes based on user pacing.
```

Required

✅ Yes

---

## @Depends

Lists modules this module depends on.

Example

```text
@Depends
Database
Authentication
```

Optional

---

## @Uses

External libraries or services.

Example

```text
@Uses
Firebase
SQLite
Redis
```

Optional

---

## @Implements

Feature or capability implemented.

Example

```text
@Implements
Authentication
```

Optional

---

## @TestedBy

Associated test modules.

Example

```text
@TestedBy
auth_service_test
```

Optional

---

## @Related

Links to architecture decisions, documentation, or specifications.

Example

```text
@Related
ADR-003
Architecture-Authentication
```

Optional

---

## @Owner

Responsible team or maintainer.

Example

```text
@Owner
Platform Team
```

Optional

---

## @Status

Lifecycle state.

Supported values

```
Draft
Active
Deprecated
Experimental
Archived
```

Optional

---

# Node Types

RepoGraph currently recognizes the following node types.

| Node | Description |
|-------|-------------|
| Module | Source code module |
| Feature | Logical capability |
| Test | Test suite or test file |
| ADR | Architecture Decision Record |
| File | Source file |
| Directory | Folder |
| Package | Package or library |

Future versions may introduce additional node types.

---

# Relationship Types

RepoGraph builds relationships between nodes.

| Relationship | Meaning |
|-------------|----------|
| depends_on | Requires another module |
| uses | Uses external library/service |
| implements | Implements a feature |
| tested_by | Verified by test |
| related_to | Documentation or ADR relationship |
| belongs_to | Parent package or directory |
| contains | Directory contains module |

---

# Validation Rules

RepoGraph validates metadata before graph generation.

Rules include:

- Every Module must have a unique identifier.
- Every Module must define a Purpose.
- Duplicate IDs are not allowed.
- Duplicate relationships are ignored.
- References to unknown nodes generate warnings.
- Invalid field names generate errors.
- Empty required fields generate errors.

---

# Example

```text
@Module AuthService

@Purpose
Handles user authentication.

@Depends
UserRepository
TokenManager

@Uses
FirebaseAuth

@Implements
Authentication

@TestedBy
auth_service_test

@Related
ADR-002

@Status
Active
```

Generated graph:

```
AuthService
 ├── depends_on → UserRepository
 ├── depends_on → TokenManager
 ├── uses → FirebaseAuth
 ├── implements → Authentication
 ├── tested_by → auth_service_test
 └── related_to → ADR-002
```

---

# Parsing Behavior

The parser should:

- Ignore blank lines.
- Ignore indentation.
- Preserve field ordering where useful.
- Ignore unknown fields with warnings.
- Be deterministic.

---

# Extensibility

Future versions may introduce:

- Custom node types
- Custom relationship types
- Language-specific analyzers
- Plugin-defined metadata fields

Core metadata fields should remain backward compatible whenever possible.

---

# Versioning

Metadata changes follow semantic versioning.

Major versions may introduce breaking changes.

Minor versions add backward-compatible fields.

Patch versions clarify behavior without changing syntax.