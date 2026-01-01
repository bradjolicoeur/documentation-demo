# Architectural Decision Records (ADRs)

This directory contains Architectural Decision Records (ADRs) that document significant architectural and technical decisions made for our projects.

## What is an ADR?

An Architectural Decision Record (ADR) captures important architectural decisions along with their context and consequences. ADRs help teams understand why certain choices were made and provide historical context for future decisions.

## ADR Index

| Number | Title | Status | Date |
|--------|-------|--------|------|
| [ADR-001](adr-001-adopt-dotnet-10-as-standard.md) | Adopt .NET 10 as Standard Framework | Accepted | January 1, 2026 |
| [ADR-002](adr-002-adopt-marten-for-database-access.md) | Adopt Marten DB for Database Access in .NET Applications | Accepted | January 1, 2026 |

## ADR Format

Each ADR follows a standard structure:

- **Title**: ADR-### - [Decision Title]
- **Status**: Proposed, Accepted, Deprecated, or Superseded
- **Date**: When the decision was made
- **Context**: The issue or situation motivating the decision
- **Decision**: The change being proposed or implemented
- **Consequences**: What becomes easier or more difficult as a result

## Creating a New ADR

When creating a new ADR:

1. Use the next sequential number (e.g., ADR-003)
2. Name the file using the format: `adr-###-brief-description.md`
3. Follow the standard ADR template structure
4. Update this README to include the new ADR in the index
5. Start with status "Proposed" until the decision is finalized

## Status Definitions

- **Proposed**: Under consideration, not yet decided
- **Accepted**: Decision has been made and is being implemented
- **Deprecated**: No longer relevant or has been replaced
- **Superseded**: Replaced by a newer ADR (should link to the new ADR)
