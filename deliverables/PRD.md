
# Product Requirements Document (PRD)

# OpenAPI Impact Preview for Code0

**Product:** Code0  
**Company:** Frigga Cloud  
**Feature:** OpenAPI Impact Preview  
**Document Status:** Proposed  
**Priority:** High  
**Version:** 1.0

---

## 1. Problem Statement

Developers working on large API codebases often struggle to understand the downstream effects of modifying endpoint definitions, request parameters, response models, or dependencies.

In FastAPI, OpenAPI generation involves multiple interconnected components, including route definitions, response fields, Pydantic models, security schemes, and schema generation utilities.

A seemingly small source-code change can affect multiple API operations or shared schema components.

Developers currently need to navigate several modules, regenerate the OpenAPI document, and manually compare changes to understand the impact.

Code0 can improve this experience by providing an interactive preview of potential OpenAPI changes directly within the development workflow.

## 2. Objectives

### Primary objectives

1. Identify API operations affected by a source-code modification.
2. Show relationships between source symbols, routes, and OpenAPI components.
3. Highlight changes in generated schemas.
4. Help developers identify potentially breaking API changes.
5. Reduce manual effort required for API impact analysis.

### Non-goals

- Replacing OpenAPI generation tools.
- Automatically modifying application code.
- Guaranteeing that every detected change is backward compatible.
- Replacing API testing or code review.
- Supporting every programming language in the initial release.

## 3. Target Users and Personas

### Persona 1: Backend Developer

**Needs:**
- Understand how a code change affects API behavior.
- Identify impacted endpoints.
- Detect schema changes quickly.

**Pain point:** Manually tracing relationships between endpoint definitions and generated schemas.

### Persona 2: API Maintainer

**Needs:**
- Preserve API contract consistency.
- Review potentially breaking changes.
- Understand shared schema dependencies.

**Pain point:** A model modification may affect several endpoints without an obvious indication.

### Persona 3: Open-source Contributor

**Needs:**
- Understand unfamiliar API implementations.
- Validate changes before submitting pull requests.
- Reduce unnecessary investigation time.

**Pain point:** Understanding the impact of a change across a large repository.

## 4. User Stories

1. As a backend developer, I want to select a modified endpoint and see all affected OpenAPI operations.
2. As an API maintainer, I want to compare generated schemas before and after a change.
3. As a developer, I want potentially breaking changes highlighted.
4. As a contributor, I want to navigate from an affected schema to its source-code definition.
5. As a reviewer, I want a concise impact summary that I can use during code review.

## 5. Functional Requirements

### FR-01: Source Change Detection
The system shall identify modified Python source files and relevant symbols.

### FR-02: Route Relationship Discovery
The system shall identify routes connected to modified endpoints, models, and dependencies.

### FR-03: OpenAPI Component Mapping
The system shall map affected source symbols to relevant OpenAPI operations, schemas, and components.

### FR-04: Before-and-After Comparison
The system shall compare the current OpenAPI document with a regenerated candidate document.

### FR-05: Change Classification
The system shall classify detected changes into categories such as:
- Added operation
- Removed operation
- Changed request schema
- Changed response schema
- Changed required fields
- Changed parameter definitions
- Changed security requirements

### FR-06: Impact Visualization
The system shall display affected endpoints and components in an interactive view.

### FR-07: Source Navigation
The system shall allow developers to navigate from an affected component to its source definition.

### FR-08: Manual Regeneration
The developer shall be able to trigger regeneration of the candidate OpenAPI document.

## 6. Non-Functional Requirements

### Performance
- The preview should provide feedback within an acceptable development workflow.
- Analysis should avoid unnecessary full-repository rescanning where possible.
- Large schema comparisons should support incremental processing.

### Reliability
- The system should clearly distinguish confirmed changes from inferred impacts.
- Failed schema generation must be reported without presenting incomplete results as valid.
- Results should identify the source revision and analysis state.

### Security
- Source code and generated schemas should remain within the configured development environment unless explicitly authorized.
- Secrets and credentials must not appear in analysis output.
- The feature must respect existing workspace permissions.

### Usability
- The interface should present important changes before detailed technical information.
- Developers should be able to navigate directly to affected source files.
- The feature should work within the VS Code development workflow.

## 7. User Journey

1. Developer modifies a FastAPI endpoint or Pydantic model.
2. Developer opens Code0.
3. Developer selects "OpenAPI Impact Preview".
4. Code0 identifies affected symbols and routes.
5. Code0 generates a candidate OpenAPI document using the project's configured application and environment.
6. Code0 compares the candidate document against the baseline.
7. Code0 presents the affected operations and schema changes.
8. Developer inspects the changes and navigates to the relevant source code.
9. Developer decides whether further modifications or tests are necessary.

## 8. Workflow Diagram

```mermaid
flowchart TD
    A[Developer modifies source code] --> B[Open Code0]
    B --> C[Select OpenAPI Impact Preview]
    C --> D[Identify changed symbols]
    D --> E[Discover affected routes and models]
    E --> F[Generate candidate OpenAPI document]
    F --> G[Compare against baseline]
    G --> H{Changes detected?}
    H -->|Yes| I[Classify API changes]
    H -->|No| J[Display no detected changes]
    I --> K[Display impact visualization]
    K --> L[Developer reviews changes]
    J --> L
    L --> M[Developer decides next action]
```

## 9. Wireframe / Interface Concept

### OpenAPI Impact Preview

```text
+--------------------------------------------------+
| Code0                         OpenAPI Impact     |
+--------------------------------------------------+
| Workspace: FastAPI                               |
| Baseline: Current Git revision                   |
| Candidate: Working tree                          |
+--------------------------------------------------+
| IMPACT SUMMARY                                   |
|                                                  |
| Affected Operations: 3                           |
| Changed Schemas: 2                               |
| Potential Breaking Changes: 1                   |
+--------------------------------------------------+
| AFFECTED OPERATIONS                              |
|                                                  |
| GET  /users                                      |
|   Response schema changed                       |
|                                                  |
| POST /users                                      |
|   Request schema changed                        |
|                                                  |
| GET  /profiles                                   |
|   Shared component affected                     |
+--------------------------------------------------+
| SCHEMA COMPARISON                                |
|                                                  |
| UserResponse                                     |
|   + Added field: email                           |
|   ! Changed field: age                           |
+--------------------------------------------------+
| [View Source] [View Diff] [Refresh Analysis]      |
+--------------------------------------------------+
```

*Conceptual wireframe only; not an existing Code0 interface.*

## 10. Technical Considerations and Dependencies

### Source Analysis
- Python AST analysis for source definitions.
- Symbol and dependency relationship discovery.
- Existing Code0 code-navigation and analysis capabilities, subject to product validation.

### OpenAPI Generation
- FastAPI route registration and application configuration.
- FastAPI's OpenAPI generation utilities.
- Pydantic schema generation.
- Project-specific configuration and environment.

### Schema Comparison
- Normalize generated OpenAPI documents.
- Compare paths, operations, parameters, request bodies, responses, and components.
- Identify additions, removals, and modifications.

### Important Technical Challenges
- Dynamic route registration.
- Environment-dependent schemas.
- Custom OpenAPI generators.
- Shared Pydantic models.
- Different schema generation versions.
- False positives from generated metadata ordering.

## 11. Implementation Milestones

### Milestone 1: Foundation
- Identify modified source files and symbols.
- Discover affected routes and models.
- Establish baseline OpenAPI generation.

### Milestone 2: Schema Comparison
- Generate candidate OpenAPI documents.
- Implement normalized schema comparison.
- Identify added, removed, and modified components.

### Milestone 3: Impact Visualization
- Build the impact summary.
- Display affected operations and schemas.
- Add source-code navigation.

### Milestone 4: Validation and Release
- Test against representative FastAPI projects.
- Validate detection accuracy.
- Evaluate performance on larger repositories.
- Gather developer feedback.

## 12. Success Metrics

| Metric | Proposed target |
|---|---|
| Impact detection precision | At least 90% on curated test cases |
| Impact detection recall | At least 85% on curated test cases |
| Analysis completion | Under 10 seconds for a defined representative project |
| Developer task completion time | 30% reduction in controlled evaluation |
| Feature adoption | Track weekly active users who invoke the preview |

These are proposed validation targets, not existing product performance claims.

## 13. Acceptance Criteria

1. A modified endpoint can be connected to its generated OpenAPI operation.
2. A modified Pydantic model can be connected to affected schema components.
3. The system can generate and compare baseline and candidate documents.
4. Added, removed, and modified schema elements are distinguishable.
5. Potentially breaking changes are clearly explained.
6. Developers can navigate from an impact result to the relevant source file.
7. Failed generation produces a clear error state.
8. Analysis results identify the baseline and candidate revisions.
9. Unchanged schemas are not unnecessarily reported as modified.
10. The preview does not automatically alter application source code.

## 14. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| False-positive change detection | Normalize schemas and validate with curated fixtures |
| Dynamic route registration | Clearly report incomplete or environment-dependent analysis |
| Large repository performance | Use incremental analysis and caching |
| Custom OpenAPI generators | Support explicit configuration and report unsupported cases |
| Misclassification of breaking changes | Present classifications as recommendations with explanations |

## 15. Future Enhancements

- Pull-request integration.
- API contract change reports.
- Historical schema comparisons.
- CI/CD integration.
- Support for additional frameworks and languages.

## 16. Conclusion

OpenAPI Impact Preview aims to make API contract changes more transparent during development.

By connecting source-code modifications to affected routes and generated schemas, Code0 could help developers understand downstream consequences earlier, improve review quality, and reduce manual API impact analysis.
