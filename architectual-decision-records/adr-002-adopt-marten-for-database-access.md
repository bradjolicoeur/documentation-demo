# ADR-002 - Adopt Marten DB for Database Access in .NET Applications

## Status
Accepted

## Date
January 1, 2026

## Context

Our organization's .NET applications require robust data persistence solutions with diverse capabilities. Traditionally, we have relied on Entity Framework (EF) as our primary Object-Relational Mapping (ORM) tool for database access. However, we face several challenges with this approach:

- **Complex mapping requirements**: EF's rigid relational model requires extensive configuration for complex domain models
- **Performance overhead**: EF's change tracking and query translation can introduce performance bottlenecks in high-throughput scenarios
- **Limited document storage**: Storing semi-structured or hierarchical data in traditional relational tables is cumbersome
- **Event sourcing complexity**: Implementing event sourcing patterns requires significant custom infrastructure
- **Feature fragmentation**: Multi-tenancy, soft deletes, full-text search, and database migrations require additional libraries and custom code

Modern application architectures increasingly benefit from document storage capabilities alongside traditional relational data access, particularly when implementing Domain-Driven Design (DDD) patterns, event sourcing, and CQRS (Command Query Responsibility Segregation).

PostgreSQL's advanced JSONB datatype provides a performant, ACID-compliant foundation for document storage while maintaining the ability to perform efficient queries and joins. This positions PostgreSQL as an ideal database platform that can serve both relational and document storage needs.

Marten is a .NET library that leverages PostgreSQL and its JSONB capabilities to provide a comprehensive data access solution with built-in support for common enterprise patterns.

## Decision

We will adopt Marten DB as our preferred library for database access in .NET applications.

**Implementation Guidelines:**
- All new .NET projects should use Marten for data persistence unless there is a specific justification to use an alternative
- Existing applications using EF should be evaluated for migration to Marten during major refactoring efforts
- PostgreSQL becomes our standard database platform for applications using Marten
- Teams should receive training on Marten's document storage model and event store capabilities

**Core Use Cases:**
- Document storage for aggregate roots in DDD applications
- Event sourcing and event store implementation
- Multi-tenant applications requiring data isolation
- Applications requiring full-text search capabilities
- Systems needing audit trails and soft delete functionality

## Alternatives Considered

### Continue with Entity Framework
EF is mature, widely known, and well-supported:
- Large community and extensive documentation
- Team familiarity reduces learning curve
- However, requires significant boilerplate for advanced features
- Performance limitations for document-centric workloads
- Complex configuration for non-relational data models
- Event sourcing requires custom implementation

### Dapper or Other Micro-ORMs
Lightweight alternatives like Dapper offer excellent performance:
- Minimal overhead and fast query execution
- Full control over SQL
- However, provides no built-in support for document storage, event sourcing, or multi-tenancy
- Requires significant custom code for advanced features
- More manual mapping and maintenance overhead

### MongoDB or Other Document Databases
Purpose-built document databases like MongoDB could address document storage needs:
- Native document storage model
- Flexible schema evolution
- However, introduces another database platform to manage
- Less mature ACID guarantees compared to PostgreSQL
- Additional operational complexity
- No unified solution for both relational and document needs
- Team would need to learn MongoDB alongside SQL databases

### CosmosDB or Other Cloud-Native Options
Cloud providers offer managed document database services:
- Fully managed with high availability
- Global distribution capabilities
- However, vendor lock-in to specific cloud provider
- Higher costs compared to PostgreSQL
- Limited to cloud-only deployments

## Consequences

### Positive Consequences

**Comprehensive Built-In Features:**
- **Document Store**: Efficient storage and querying of complex domain objects using PostgreSQL's JSONB
- **Event Store**: Native support for event sourcing patterns with stream management and projections
- **Soft Deletes**: Built-in support for marking records as deleted without physical removal
- **Multi-Tenancy**: First-class support for tenant data isolation with minimal configuration
- **Database Patching**: Automated schema migration and versioning
- **Full-Text Search**: Leverage PostgreSQL's powerful full-text search capabilities
- Eliminates need for multiple libraries to achieve these features

**Performance and Efficiency:**
- PostgreSQL's JSONB datatype provides indexed, binary JSON storage for fast queries
- Efficient joins between documents using PostgreSQL's query optimizer
- Minimal overhead compared to traditional ORM mapping
- Optimized bulk operations and streaming capabilities
- Better performance characteristics than EF for document-centric workloads

**ACID Compliance:**
- Full transactional support backed by PostgreSQL
- Strong consistency guarantees
- Reliable data integrity for critical business operations
- Proven reliability of PostgreSQL in enterprise environments

**Developer Productivity:**
- Intuitive API that maps naturally to domain models
- Reduced boilerplate code compared to EF
- LINQ support for familiar query patterns
- Automatic schema generation and management
- Less configuration required for complex scenarios
- Clear documentation and active community

**Simpler Architecture:**
- Single library addresses multiple persistence concerns
- Unified approach across all .NET applications
- Reduced dependency on multiple data access libraries
- PostgreSQL as single database platform simplifies operations
- Can handle both relational and document storage needs

**Superior to Entity Framework:**
- Better performance for complex domain models
- Native event sourcing support vs. custom implementation
- More natural mapping for DDD aggregates
- Built-in advanced features vs. manual implementation
- Less "impedance mismatch" between object and storage models

### Negative Consequences

**Learning Curve:**
- Team must learn Marten's API and document storage concepts
- Shift in thinking from pure relational to document-oriented model
- Understanding of event sourcing patterns required for full feature utilization
- Training time and initial productivity impact

**PostgreSQL Dependency:**
- Standardizes on PostgreSQL as the database platform
- Organizations with existing investments in other databases may face migration challenges
- Operational teams must support PostgreSQL infrastructure
- Cannot use other database platforms without changing data access library

**Migration Complexity:**
- Existing EF-based applications require significant refactoring to migrate
- Data migration from current databases to PostgreSQL document structure
- Risk of introducing bugs during migration efforts
- Cannot be done incrementally within a single application

**Community Size:**
- Smaller community compared to Entity Framework
- Fewer third-party resources and blog posts
- Potential for longer resolution time on obscure issues
- Less Stack Overflow content for troubleshooting

**Limited Relational Features:**
- While PostgreSQL supports relational data, Marten is optimized for document storage
- Complex relational queries spanning many tables may be awkward
- Applications with heavily normalized relational schemas may not benefit
- Some traditional SQL patterns don't translate naturally to document model

**Debugging and Tooling:**
- Understanding generated PostgreSQL queries may require more expertise
- Fewer GUI tools compared to SQL Server/EF ecosystem
- Diagnostic tooling is less mature than EF's established ecosystem

## Related Decisions

- [ADR-001 - Adopt .NET 10 as Standard Framework](adr-001-adopt-dotnet-10-as-standard.md) - Marten supports .NET 10 and benefits from its performance improvements

## References

- [Marten Documentation](https://martendb.io/)
- [PostgreSQL JSONB Documentation](https://www.postgresql.org/docs/current/datatype-json.html)
- [Event Sourcing with Marten](https://martendb.io/events/)
