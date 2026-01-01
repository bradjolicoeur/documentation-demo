---
applyTo: "adr/**/*.md"
---

# ADR-Specific Instructions

## Purpose
This applies to all Architectural Decision Records (ADRs) in the adr directory.

## ADR Format and Structure

Each ADR should follow this standard format:

### Required Sections
1. **Title**: Use format "ADR-### - [Decision Title]"
2. **Status**: Proposed | Accepted | Deprecated | Superseded
3. **Context**: What is the issue that we're seeing that is motivating this decision or change?
4. **Decision**: What is the change that we're proposing and/or doing?
5. **Consequences**: What becomes easier or more difficult to do because of this change?

### Optional Sections
- **Date**: When the decision was made or proposed
- **Decision Makers**: Who was involved in making the decision
- **Alternatives Considered**: Other options that were evaluated
- **Related Decisions**: Links to other ADRs that relate to this one

## Writing Guidelines

### Style and Tone
- Write in clear, concise language that both technical and non-technical stakeholders can understand
- Use active voice and present tense for current decisions
- Be specific about technical details but avoid unnecessary jargon
- Document the "why" as much as the "what"

### Content Best Practices
- Provide sufficient context so readers understand the problem being solved
- Include trade-offs and reasons why alternatives were not chosen
- Be honest about negative consequences and technical debt
- Use concrete examples where appropriate
- Link to relevant external resources, RFCs, or documentation

### Technical Accuracy
- Ensure all technical terminology is used correctly
- Include relevant architecture diagrams where helpful
- Reference specific technologies, frameworks, or tools by their proper names and versions
- Validate that all code examples are syntactically correct

## Naming and Organization

- Use sequential numbering: ADR-001, ADR-002, etc.
- File names should match the ADR number: `adr-001-decision-title.md`
- **All .md file names must be lowercase** - use hyphens to separate words
- Group related ADRs by prefixing with category if needed
- Update the ADR index in `readme.md` when adding new ADRs

## Status Management

- **Proposed**: Under consideration, not yet decided
- **Accepted**: Decision has been made and is being implemented
- **Deprecated**: No longer relevant or has been replaced
- **Superseded**: Replaced by a newer ADR (link to the superseding ADR)

## Examples to Generate

When creating example ADRs, use realistic but fictional scenarios such as:
- Database technology selection
- API design patterns
- Authentication/authorization approaches
- Microservices vs monolithic architecture
- Cloud provider selection
- Frontend framework choices
- CI/CD pipeline decisions
