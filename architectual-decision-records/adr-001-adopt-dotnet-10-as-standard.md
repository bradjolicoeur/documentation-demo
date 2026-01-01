# ADR-001 - Adopt .NET 10 as Standard Framework

## Status
Accepted

## Date
January 1, 2026

## Context

Our organization currently maintains applications across multiple .NET framework versions, including .NET 6, .NET 7, and .NET 8. This fragmentation creates challenges:

- **Support complexity**: Managing multiple framework versions increases maintenance overhead and security patch management complexity
- **Feature inconsistency**: Different applications have access to different framework features and APIs
- **Performance variations**: Newer framework versions offer significant performance improvements that not all applications benefit from
- **Long-term support concerns**: .NET 6 LTS support ends in November 2024, and .NET 8 LTS support will continue until November 2026

Microsoft follows an annual release cycle for .NET, with even-numbered versions designated as Long-Term Support (LTS) releases with 3-year support windows, while odd-numbered versions receive 18 months of support. This rapid release cadence means:
- New features, performance improvements, and security enhancements arrive annually
- Falling behind on versions results in larger, riskier migration efforts
- Staying current enables incremental, lower-risk upgrades that are easier to test and validate

.NET 10 was released in November 2025 as a Long-Term Support (LTS) release with support extending until November 2028. This provides a stable foundation for our applications over the next three years.

## Decision

We will adopt .NET 10 as our standard framework for all new development and prioritize migration of existing applications to .NET 10.

**Implementation Timeline:**
- All new projects must start with .NET 10
- Existing applications on non-LTS versions (.NET 7, .NET 9) should be migrated within Q1 2026
- Applications on .NET 6 and .NET 8 LTS should be evaluated for migration by Q2 2026
- Critical production systems may remain on .NET 8 LTS until Q4 2026 if migration risk is high

**Migration Strategy:**
- Create migration assessment checklist for each application
- Establish testing procedures for validating migrated applications
- Document breaking changes and required code modifications
- Provide team training on new .NET 10 features

**Ongoing Version Management:**
- Commit to evaluating new .NET releases annually as part of our technology roadmap
- Maintain a regular upgrade cadence to avoid accumulating technical debt
- Plan migrations during each major release cycle to ensure we stay within supported versions
- Smaller, incremental upgrades reduce risk compared to multi-version jumps
- Staying current maximizes performance benefits and security improvements

## Alternatives Considered

### Continue with .NET 8 LTS
.NET 8 is the current LTS version in production use and remains supported until November 2026. However:
- Only provides ~11 months of support from this decision point
- Lacks the performance improvements and new features of .NET 10
- Would require another major migration in late 2026

### Wait for .NET 11 or .NET 12 LTS
We could delay standardization until the next LTS release (.NET 12, expected November 2027):
- Extends the current multi-version fragmentation for nearly two years
- Misses immediate performance and feature benefits
- Delays addressing technical debt in older applications
- .NET 10 LTS will still be supported when .NET 12 arrives, allowing gradual future migration

## Consequences

### Positive Consequences

**Performance Improvements:**
- Significant JIT compiler enhancements resulting in faster application startup and runtime performance
- Improved memory efficiency through enhanced garbage collection
- Better throughput for high-concurrency scenarios
- Reduced cloud infrastructure costs due to improved resource utilization

**Enhanced Developer Productivity:**
- Access to latest C# language features (C# 13)
- Improved tooling and debugging capabilities
- Better IntelliSense and IDE support
- More expressive and concise code patterns

**Long-Term Support:**
- Three years of support (until November 2028) provides stability for planning
- Reduces frequency of major framework upgrades
- Predictable security patch schedule

**Standardization Benefits:**
- Single framework version simplifies CI/CD pipelines
- Easier knowledge sharing across teams
- Consistent behavior across all applications
- Reduced testing matrix

**Staying Current with Releases:**
- Regular upgrades keep migration efforts small and manageable
- Incremental changes are easier to test and validate than multi-version jumps
- Continuous access to latest performance improvements and features
- Reduced technical debt and security vulnerabilities
- Team maintains familiarity with modern .NET practices and APIs

### Negative Consequences

**Migration Effort:**
- Development time required to upgrade existing applications
- Potential breaking changes requiring code modifications
- Testing burden to validate migrated applications
- Temporary reduction in feature delivery velocity during migration period

**Third-Party Dependencies:**
- Some NuGet packages may not yet support .NET 10
- Legacy dependencies may require updates or replacements
- Potential compatibility issues with external systems

**Team Training:**
- Developers need time to learn new framework features
- Documentation updates required for internal standards
- Potential learning curve for teams currently on older versions

**Infrastructure Updates:**
- Build servers and deployment pipelines need updates
- Local development environments must be upgraded
- Container base images need to be updated

## Related Decisions

This ADR supersedes any previous framework version standards and establishes the foundation for:
- Future application architecture decisions
- Cloud deployment strategies
- Microservices development standards
- API versioning and compatibility policies
