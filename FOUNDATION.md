# RepoGraph Foundation

## Mission

Make software repositories easier to understand by transforming them into a semantic knowledge graph.

## Principles

- Repository understanding first.
- Keep the core language-agnostic.
- Prefer standards over custom formats.
- Build adapters, not monoliths.
- Metadata should augment static analysis, not replace it.
- Favor deterministic outputs.
- Keep the core dependency-light.

## Non-Goals

RepoGraph is not:
- an AI coding assistant
- a code generator
- a repository management system
- an IDE
- a build system

## Design Philosophy

Core → CLI → Adapters

The core library owns all graph logic.

Everything else (CLI, MCP, IDE plugins, etc.) consumes the core rather than reimplementing it.