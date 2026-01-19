# WPM Portfolio Planner - Design and Development Workflow

## 1. Introduction

This document describes the end-to-end workflow for translating high-level user requirements into working implementations within the WPM Portfolio Planner system. The workflow is designed to ensure consistent, high-quality delivery of features across the three-tier architecture (wpm-web, wpm-backend, wpmv2).

### Purpose

The workflow provides a structured approach to:
- Transform user requirements into actionable user stories
- Translate user stories into technical designs and task breakdowns
- Implement features following project-specific development processes
- Maintain traceability from requirements to implementation

### Workflow Overview

The workflow consists of three distinct phases, each with specific roles, activities, and deliverables:

1. **Definition Phase**: Translate requirements into user stories and UX flows
2. **Design Phase**: Convert user stories into technical requirements and task breakdowns
3. **Development Phase**: Implement features following project-specific workflows

Each phase includes a **checkpoint** where the Project Owner reviews and approves the work before proceeding to the next phase. This ensures alignment with project goals, quality standards, and architectural principles throughout the development lifecycle.

### Architectural Context

This workflow operates within the architectural framework defined in [`architecture.md`](architecture.md). Key architectural principles that guide the design phase include:

- **Three-tier architecture**: Clear separation between wpm-web (frontend), wpm-backend (API layer), and wpmv2 (domain layer)
- **Dependency mechanisms**: OpenAPI specification for frontend-backend contract, Git package dependency for backend-domain integration
- **Component interaction patterns**: REST API communication, Python library imports, state management
- **Security design**: JWT authentication, protected routes, credential management
- **Data lifecycle**: CSV import, caching strategies, performance optimization

All design decisions must align with these architectural principles.

## 2. Workflow Phases

### 2.1 Definition Phase

**Roles**: 
- **Primary**: UX Designer, Business Analyst (create definition)
- **Review**: Critic (technical review before Project Owner checkpoint)
- **Approval**: Project Owner (final checkpoint)

**Objective**: Transform high-level user requirements into well-defined user stories with clear acceptance criteria.

#### Activities

1. **User Story Definition**
   - Define user stories following the format: "As a [persona], I want [goal] so that [benefit]"
   - Identify and document the persona, goal, and benefit for each story
   - Ensure each story delivers end-to-end value to the user

2. **Vertical Slicing**
   - Break down larger processes into discrete, individual, valuable interactions
   - Apply vertical slicing to ensure each story delivers complete functionality from user perspective to data persistence
   - Avoid horizontal slicing (e.g., "implement all backend endpoints") in favor of vertical slices (e.g., "user can view portfolio positions")

3. **UX Flow Design**
   - Create detailed UX flows for each user story
   - Separate happy paths from alternate paths
   - Define error handling and edge cases explicitly
   - Document user interactions, screen transitions, and validation points

4. **Story Quality Assurance**
   - Ensure each story follows INVEST principles:
     - **Independent**: Story can be developed and tested independently
     - **Negotiable**: Details can be refined through discussion
     - **Valuable**: Delivers value to end users
     - **Estimable**: Can be sized and planned
     - **Small**: Can be completed within a single iteration
     - **Testable**: Has clear acceptance criteria

5. **Acceptance Criteria**
   - Define specific, measurable acceptance criteria for each story
   - Include both functional and non-functional requirements
   - Specify success and failure scenarios
   - Document edge cases and error conditions

#### Deliverables

- User stories with personas, goals, and benefits
- UX flows (happy paths and alternate paths)
- Error handling and edge case definitions
- Acceptance criteria for each story

**Location**: All definition phase deliverables are documented in `FEATURE/WPM-XXX/definition.md` for each feature request.

#### Critic Review: Definition Phase

**Before proceeding to Project Owner checkpoint**, the definition must undergo critic review:

**Reviewer**: Critic (Technical Lead, Senior Developer, or designated reviewer)

**Review Objectives**:
- Ensure completeness and clarity of requirements
- Verify definition covers requirements and only requirements (prevent scope bloat)
- Identify gaps, ambiguities, or potential concerns
- Validate clarity of flows and edge case coverage

**Review Criteria**:

1. **Completeness of Requirements**
   - All user stories are present and complete
   - All acceptance criteria are defined
   - Happy paths are fully documented
   - Alternate paths are identified
   - Error handling scenarios are covered
   - Edge cases are explicitly addressed
   - Missing requirements are identified

2. **Clarity of Flow**
   - UX flows are clear and unambiguous
   - User interactions are well-defined
   - Screen transitions are documented
   - Validation points are specified
   - Edge cases are clearly described
   - Error scenarios have defined handling

3. **Scope Management**
   - Definition covers all stated requirements
   - Definition does not include out-of-scope features (prevent bloat)
   - No gold-plating or unnecessary features
   - Scope boundaries are clear
   - If uncertain about scope, flag as potential concern

4. **Potential Concerns**
   - Flag any ambiguities or unclear requirements
   - Identify missing edge cases or error scenarios
   - Note any scope creep or feature bloat
   - Highlight any requirements that seem incomplete
   - Raise concerns about feasibility or complexity

**Review Process**:
1. UX Designer/Business Analyst completes all definition activities
2. Documentation is finalized in `FEATURE/WPM-XXX/definition.md`
3. Critic reviews the definition document against review criteria
4. Critic provides feedback and flags concerns (if any)
5. If concerns are raised, Definition phase activities are revised
6. Once critic review is complete, definition proceeds to Project Owner checkpoint

**Output**: Critic review feedback documented (can be added to definition.md or separate review document)

#### Checkpoint: Definition Phase Review

**Before proceeding to Design Phase**, the following checkpoint must be completed:

**Reviewer**: Project Owner

**Review Criteria**:
- All user stories are complete and follow INVEST principles
- UX flows clearly define happy paths and alternate paths
- Error handling and edge cases are comprehensively documented
- Acceptance criteria are specific, measurable, and testable
- Stories are properly vertically sliced and deliver end-to-end value
- Definition aligns with project goals and user needs

**Review Process**:
1. UX Designer/Business Analyst completes all definition activities
2. Documentation is finalized in `FEATURE/WPM-XXX/definition.md`
3. **Critic Review**: Critic reviews definition for completeness, clarity, and scope (see Critic Review section above)
4. If critic raises concerns, Definition phase activities are revised
5. Project Owner reviews the definition document
6. Project Owner provides feedback or approval
7. If feedback is provided, Definition phase activities are revised
8. Once approved, feature status is updated to "Design" and Design Phase begins

**Approval Required**: Project Owner must explicitly approve the definition before Design Phase can commence.

### 2.2 Design Phase

**Roles**: 
- **Primary**: Technical Lead, PM (create design)
- **Review**: Critic (technical review before Project Owner checkpoint)
- **Approval**: Project Owner (final checkpoint)

**Objective**: Translate user stories and UX flows into technical requirements, task breakdowns, and implementation plans.

#### Activities

1. **Technical Requirements Analysis**
   - Review definition phase deliverables
   - Identify technical components and services required
   - Determine frameworks and libraries to use
   - Assess impact on existing system architecture

2. **Task Decomposition**
   - Decompose UX flows and happy paths into discrete, implementable tasks
   - Assign each task to the appropriate project:
     - **wpm-web**: Frontend UI components, hooks, services, routing
     - **wpm-backend**: API endpoints, service layer, authentication, data transformation
     - **wpmv2**: Domain logic, data models, business rules, calculations
   - Ensure no single task exceeds medium complexity
   - Ensure no task spans multiple projects (tasks must be project-specific)

3. **Data Model Design**
   - Identify if existing data models need refinement or extension
   - Design new data models if required
   - Document data flow between components
   - Consider caching and performance implications

4. **Component Interaction Design**
   - For complex flows, create diagrams illustrating component interactions
   - Use sequence diagrams for request/response flows
   - Document state management and data flow
   - Reference architectural patterns from [`architecture.md`](architecture.md)

5. **Architectural Alignment**
   - Ensure design aligns with architectural principles:
     - Respect three-tier architecture boundaries
     - Follow established dependency mechanisms (OpenAPI, Git packages)
     - Adhere to security design patterns (JWT authentication)
     - Consider data lifecycle and caching strategies
     - Maintain separation of concerns

6. **Task Sizing and Dependencies**
   - Size each task appropriately (small, medium complexity)
   - Identify dependencies between tasks
   - Document task dependencies clearly
   - Ensure tasks can be implemented in logical order

7. **Task Assignment**
   - Assign unique task codes using convention: `WPM-XXX-YXX`
     - `WPM-XXX`: Feature request code
     - `Y`: Project identifier (B=Backend, F=Frontend, D=Domain)
     - `XX`: Sequential number (01, 02, 03, ...)
   - Document task assignments in `tasks.md`

#### Deliverables

- Technical design document
- Task breakdown with assignments
- Component interaction diagrams (for complex flows)
- Data model specifications (if applicable)
- Framework and library selections

**Location**: 
- Technical design: `FEATURE/WPM-XXX/design.md`
- Task breakdown: `FEATURE/WPM-XXX/tasks.md`

#### Critic Review: Design Phase

**Before proceeding to Project Owner checkpoint**, the design must undergo critic review:

**Reviewer**: Critic (Technical Lead, Senior Developer, or designated reviewer)

**Review Objectives**:
- Ensure completeness and clarity of technical design
- Verify task breakdown is clear and implementable
- Prevent gold-plating and over-complication (KISS principle)
- Analyze impact on non-functional characteristics
- Identify potential problems early

**Review Criteria**:

1. **Completeness of Design**
   - All technical requirements are addressed
   - Component interactions are documented
   - Data models are defined (if applicable)
   - Framework and library selections are justified
   - Architectural alignment is verified
   - Missing design elements are identified

2. **Clarity of Task Breakdown**
   - All tasks are clearly defined and understandable
   - Task assignments are appropriate
   - Task dependencies are correctly identified
   - Task sizing is reasonable (no tasks exceed medium complexity)
   - Implementation order is logical
   - Ambiguous or unclear tasks are flagged

3. **Simplicity and KISS Principle**
   - Design follows Keep It Simple, Stupid (KISS) principle
   - No unnecessary complexity or over-engineering
   - No gold-plating (features beyond requirements)
   - Solutions are appropriate for the problem size
   - Over-complicated approaches are flagged
   - Simpler alternatives are suggested (if applicable)

4. **Non-Functional Characteristics Analysis**

   **Performance**:
   - Identify potential performance bottlenecks
   - Flag inefficient data access patterns
   - Note potential scalability issues
   - Review caching strategies
   - Assess impact on response times

   **Maintainability**:
   - Evaluate code complexity
   - Assess adherence to architectural patterns
   - Review separation of concerns
   - Flag potential technical debt
   - Identify areas that may be difficult to maintain

   **Scalability**:
   - Assess ability to handle increased load
   - Review resource usage patterns
   - Identify potential bottlenecks
   - Flag design decisions that limit scalability
   - Evaluate horizontal/vertical scaling implications

5. **Potential Problems**
   - Flag design decisions that may cause issues
   - Identify risks and dependencies
   - Note potential integration problems
   - Highlight performance concerns
   - Raise maintainability concerns
   - Flag scalability limitations

**Review Process**:
1. Technical Lead/PM completes all design activities
2. Documentation is finalized in `FEATURE/WPM-XXX/design.md` and `FEATURE/WPM-XXX/tasks.md`
3. Critic reviews both design and tasks documents against review criteria
4. Critic analyzes non-functional characteristics and flags concerns
5. Critic provides feedback and suggests improvements (if needed)
6. If concerns are raised, Design phase activities are revised
7. Once critic review is complete, design proceeds to Project Owner checkpoint

**Output**: Critic review feedback documented (can be added to design.md or separate review document)

#### Checkpoint: Design Phase Review

**Before proceeding to Development Phase**, the following checkpoint must be completed:

**Reviewer**: Project Owner

**Review Criteria**:
- Technical design aligns with architectural principles from `architecture.md`
- All tasks are properly decomposed and assigned to appropriate projects
- No task exceeds medium complexity
- No task spans multiple projects
- Task dependencies are clearly identified and documented
- Data model changes (if any) are well-defined
- Component interactions are documented (with diagrams for complex flows)
- Framework and library selections are justified
- Task breakdown is complete and implementable
- Estimated effort and complexity are reasonable

**Review Process**:
1. Technical Lead/PM completes all design activities
2. Documentation is finalized in `FEATURE/WPM-XXX/design.md` and `FEATURE/WPM-XXX/tasks.md`
3. **Critic Review**: Critic reviews design for completeness, clarity, simplicity, and non-functional characteristics (see Critic Review section above)
4. If critic raises concerns, Design phase activities are revised
5. Project Owner reviews both design and tasks documents
6. Project Owner evaluates technical approach, task sizing, and architectural alignment
7. Project Owner provides feedback or approval
8. If feedback is provided, Design phase activities are revised
9. Once approved, feature status is updated to "Development" and Development Phase begins

**Approval Required**: Project Owner must explicitly approve the technical design and task breakdown before Development Phase can commence.

### 2.3 Development Phase

**Roles**: Developer, Tester

**Objective**: Implement features following project-specific workflows and deliver tested, reviewed code.

#### Activities

1. **Project Specification Updates**
   - Update individual project specifications under each project's `SPEC/` directory:
     - `wpm-web/SPEC/spec.md` and `wpm-web/SPEC/ui/` for frontend changes
     - `wpm-backend/SPEC/spec.md` for backend API changes
     - `wpmv2/SPEC/` for domain layer changes
   - Document new modules, endpoints, or components as required by project workflows

2. **Project-Specific Workflow Execution**

   **wpm-web Workflow** (see `wpm-web/SPEC/spec.md`):
   - **Specification Phase**: Create or update UI specifications in `SPEC/ui/`
   - **Mockup Phase**: Create Storybook stories for components
   - **Implementation Phase**: 
     - Generate TypeScript API client from OpenAPI spec if needed (`npm run generate:api`)
     - Implement components according to specifications
     - Integrate API services using generated client
   - **Testing Phase**: Write unit tests (target: 90% coverage)

   **wpm-backend Workflow** (see `wpm-backend/SPEC/spec.md`):
   - **Spec Definition**: Update `SPEC/spec.md` with complete feature documentation (mandatory for API changes)
   - **Review WPM Library Changes**: Review `wpmv2` documentation for API compatibility if domain changes are involved
   - **Implement & Code Review**: Implement following spec, then review against clean coding principles
   - **Test**: Write tests, achieve 80%+ coverage, verify all tests pass

   **wpmv2 Workflow** (see `wpmv2/SPEC/spec.md`):
   - Follow project-specific workflow defined in wpmv2 specifications

3. **Inter-Project Dependency Management**

   **wpm-backend → wpmv2**:
   - wpm-backend accesses latest wpmv2 functionality via `uv package update`
   - wpmv2 is a Git dependency, so changes require:
     1. Commit and push changes to wpmv2 repository
     2. Run `uv package update` in wpm-backend to fetch latest version
   - Document wpmv2 API changes in `wpmv2/SPEC/` before backend integration

   **wpm-web → wpm-backend**:
   - wpm-web depends on `openapi.json` to understand available APIs
   - `openapi.json` is generated by wpm-backend at startup (see `wpm_backend/utils/openapi_generator.py`)
   - Workflow:
     1. Backend generates `openapi.json` at startup (saved to `wpm-backend/SPEC/openapi.json`)
     2. Copy or sync `openapi.json` to `wpm-web/SPEC/openapi.json`
     3. Run `npm run generate:api` in wpm-web to regenerate TypeScript client
   - Frontend should not manually edit generated client code in `wpm-web/src/api/client/`

4. **Implementation**
   - Follow clean coding principles defined in each project's `SPEC/clean_coding_principles.md`
   - Implement features according to specifications
   - Write clear, maintainable code
   - Add appropriate logging and error handling

5. **Testing**
   - Write comprehensive tests for all new functionality
   - Achieve project-specific coverage targets:
     - wpm-web: 90% coverage target
     - wpm-backend: 80%+ coverage requirement
     - wpmv2: Follow project-specific requirements
   - Ensure all tests pass before code review

6. **Code Review**
   - Conduct code review against project specifications
   - Verify adherence to clean coding principles
   - Check architectural alignment
   - Validate test coverage

#### Deliverables

- Updated project specifications
- Working implementation
- Comprehensive test suite
- Code review completion
- Updated OpenAPI specification (if backend changes)
- Regenerated API client (if frontend changes)

#### Checkpoint: Development Phase Review

**Before considering the feature complete**, the following checkpoint must be completed:

**Reviewer**: Project Owner

**Review Criteria**:
- All tasks in `tasks.md` have been completed
- Implementation matches the approved design from Design Phase
- All project specifications have been updated as required
- Test coverage meets project-specific requirements:
  - wpm-web: 90% coverage target
  - wpm-backend: 80%+ coverage requirement
  - wpmv2: Follow project-specific requirements
- All tests pass
- Code review has been completed and issues addressed
- Inter-project dependencies have been properly managed:
  - OpenAPI spec updated and client regenerated (if backend changes)
  - wpmv2 changes pushed and integrated (if domain changes)
- Feature works end-to-end and meets acceptance criteria from Definition Phase
- No regressions introduced
- Code follows clean coding principles

**Review Process**:
1. Developer/Tester completes all development activities
2. All tests pass and coverage requirements are met
3. Code review is completed (by peers/technical lead)
4. Project Owner reviews:
   - Working feature demonstration
   - Test results and coverage reports
   - Updated specifications
   - Code quality and adherence to design
5. Project Owner verifies feature meets acceptance criteria
6. Project Owner provides feedback or approval
7. If feedback is provided, Development phase activities are revised
8. Once approved, feature status is updated to "Complete"

**Approval Required**: Project Owner must explicitly approve the implementation before the feature is considered complete.

## 3. Feature Request Organization

### 3.1 Feature Request Registry

All feature requests are tracked in a centralized registry located at `wpm-planning/FEATURE/feature-requests.md`.

**Registry Format**:
- Each feature request is assigned a unique code starting from WPM-001
- Each entry includes:
  - **Code**: Unique identifier (WPM-001, WPM-002, etc.)
  - **Description**: One-line description of the feature
  - **Status**: Current status (e.g., Definition, Design, Development, Complete)

**Example**:
```markdown
| Code | Description | Status |
|------|-------------|--------|
| WPM-001 | User authentication and login | Complete |
| WPM-002 | Portfolio overview with positions table | Complete |
| WPM-003 | Asset lots and trade history view | In Progress |
```

### 3.2 Feature Request Structure

For each feature request, create a dedicated folder structure under `FEATURE/`:

```
FEATURE/
  WPM-001/
    definition.md    # Requirement definition (Definition phase output)
    design.md        # Technical design (Design phase output)
    tasks.md         # Task breakdown list (Design phase output)
  WPM-002/
    definition.md
    design.md
    tasks.md
  ...
```

**File Descriptions**:

- **definition.md**: Contains user stories, personas, goals, benefits, UX flows, acceptance criteria, and error handling definitions from the Definition phase.

- **design.md**: Contains technical requirements, component designs, data model specifications, framework selections, and architectural decisions from the Design phase.

- **tasks.md**: Contains the complete task breakdown with:
  - Task codes (WPM-XXX-YXX format)
  - Task descriptions
  - Project assignments
  - Dependencies between tasks
  - Estimated complexity

### 3.3 Task Naming Convention

Each task in `tasks.md` is assigned a unique code following the pattern: `WPM-XXX-YXX`

**Code Components**:
- **WPM-XXX**: Feature request code (e.g., WPM-001, WPM-002)
- **Y**: Project identifier
  - **B**: Backend (wpm-backend)
  - **F**: Frontend (wpm-web)
  - **D**: Domain (wpmv2)
- **XX**: Sequential number within the project (01, 02, 03, ...)

**Examples**:
- `WPM-001-B01`: First backend task for feature WPM-001
- `WPM-001-F01`: First frontend task for feature WPM-001
- `WPM-001-D01`: First domain task for feature WPM-001
- `WPM-001-B02`: Second backend task for feature WPM-001

**Task Documentation Format**:
Each task in `tasks.md` should include:
- Task code
- Task description
- Project assignment
- Dependencies (if any)
- Complexity estimate (Small, Medium)
- Acceptance criteria reference

## 4. Workflow Diagram

The following diagram illustrates the end-to-end workflow from requirements to implementation:

```mermaid
flowchart TB
    Start([User Requirements]) --> DefPhase[Definition Phase<br/>UX Designer, Business Analyst]
    DefPhase --> DefDoc[definition.md<br/>User Stories, UX Flows,<br/>Acceptance Criteria]
    
    DefDoc --> DefCritic[Critic Review<br/>Completeness, Clarity,<br/>Scope Management]
    DefCritic -->|Concerns| DefPhase
    DefCritic -->|Approved| DefCheckpoint{Definition<br/>Checkpoint<br/>Project Owner Review}
    DefCheckpoint -->|Approved| DesignPhase[Design Phase<br/>Technical Lead, PM]
    DefCheckpoint -->|Feedback| DefPhase
    
    DesignPhase --> DesignDoc[design.md<br/>Technical Requirements,<br/>Component Designs]
    DesignPhase --> TasksDoc[tasks.md<br/>Task Breakdown,<br/>Dependencies]
    
    DesignDoc --> DesignCritic[Critic Review<br/>Completeness, Clarity, KISS,<br/>Non-Functional Analysis]
    TasksDoc --> DesignCritic
    DesignCritic -->|Concerns| DesignPhase
    DesignCritic -->|Approved| DesignCheckpoint{Design<br/>Checkpoint<br/>Project Owner Review}
    DesignCheckpoint -->|Approved| DevPhase[Development Phase<br/>Developer, Tester]
    DesignCheckpoint -->|Feedback| DesignPhase
    
    DevPhase --> UpdateSpec[Update Project Specs<br/>wpm-web/SPEC/<br/>wpm-backend/SPEC/<br/>wpmv2/SPEC/]
    
    UpdateSpec --> WebWorkflow{wpm-web<br/>Workflow}
    UpdateSpec --> BackendWorkflow{wpm-backend<br/>Workflow}
    UpdateSpec --> DomainWorkflow{wpmv2<br/>Workflow}
    
    WebWorkflow --> WebSpec[Specification]
    WebWorkflow --> WebMockup[Mockup]
    WebWorkflow --> WebImpl[Implementation]
    WebWorkflow --> WebTest[Testing]
    
    BackendWorkflow --> BackendSpec[Spec Definition]
    BackendWorkflow --> BackendReview[Review WPM Library]
    BackendWorkflow --> BackendImpl[Implement & Review]
    BackendWorkflow --> BackendTest[Test]
    
    DomainWorkflow --> DomainWorkflowSteps[Follow wpmv2 Workflow]
    
    WebImpl --> OpenAPI[Generate OpenAPI Spec<br/>wpm-backend]
    OpenAPI --> RegenerateClient[Regenerate API Client<br/>wpm-web]
    
    BackendImpl --> UpdateWPM[Update wpmv2<br/>Git Push]
    UpdateWPM --> UvUpdate[uv package update<br/>wpm-backend]
    
    WebTest --> DevCheckpoint{Development<br/>Checkpoint<br/>Project Owner Review}
    BackendTest --> DevCheckpoint
    DomainWorkflowSteps --> DevCheckpoint
    
    DevCheckpoint -->|Approved| Complete([Feature Complete])
    DevCheckpoint -->|Feedback| DevPhase
    
    style DefPhase fill:#e1f5ff
    style DesignPhase fill:#fff4e1
    style DevPhase fill:#e8f5e9
    style Complete fill:#f3e5f5
    style DefCheckpoint fill:#ffebee
    style DesignCheckpoint fill:#ffebee
    style DevCheckpoint fill:#ffebee
    style DefCritic fill:#fff9c4
    style DesignCritic fill:#fff9c4
```

## 5. Review and Checkpoint Summary

All workflow phases include review processes before Project Owner checkpoints:

### Review Process Overview

| Phase | Critic Review | Project Owner Checkpoint | Approval Required For |
|-------|---------------|---------------------------|----------------------|
| Definition | Completeness, Clarity, Scope | Definition Phase Review | Proceeding to Design Phase |
| Design | Completeness, Clarity, KISS, Non-Functional | Design Phase Review | Proceeding to Development Phase |
| Development | N/A | Development Phase Review | Feature Completion |

### Critic Review

**Purpose**: Technical review to ensure quality, completeness, and prevent issues before Project Owner review.

**Definition Phase Critic Review**:
- Reviews completeness of requirements
- Validates clarity of flows and edge cases
- Ensures definition covers requirements and only requirements (prevents bloat)
- Flags potential concerns

**Design Phase Critic Review**:
- Reviews completeness of design
- Validates clarity of task breakdown
- Applies KISS principle (prevents gold-plating and over-complication)
- Analyzes impact on non-functional characteristics (performance, maintainability, scalability)
- Flags potential problems

### Project Owner Checkpoint Process

**Checkpoint Process**:
1. Phase activities are completed and deliverables are finalized
2. **Critic Review**: Critic reviews deliverables (Definition and Design phases only)
3. If critic raises concerns, phase activities are revised
4. Documentation is prepared and ready for Project Owner review
5. Project Owner reviews deliverables against defined criteria
6. Project Owner provides feedback or approval
7. If feedback is provided, phase activities are revised and resubmitted
8. Once approved, feature status is updated and next phase begins

**Important**: 
- No phase can begin without explicit Project Owner approval from the previous phase checkpoint
- Critic review must be completed before Project Owner checkpoint (Definition and Design phases)

## 6. Workflow Best Practices

### 6.1 Vertical Slicing

Always prioritize vertical slicing over horizontal slicing:
- **Good**: "User can view portfolio positions" (includes UI, API, and data)
- **Bad**: "Implement all backend endpoints" (horizontal, no user value)

### 6.2 Task Sizing

Keep tasks appropriately sized:
- **Small**: Can be completed in 1-2 days
- **Medium**: Can be completed in 3-5 days
- **Avoid**: Tasks that exceed medium complexity (break them down further)

### 6.3 Dependency Management

- Document all task dependencies clearly
- Identify critical path tasks early
- Coordinate inter-project dependencies (wpm-backend ↔ wpmv2, wpm-web ↔ wpm-backend)

### 6.4 Specification Updates

- **Mandatory**: Update specs for API changes (new/modified endpoints)
- **Recommended**: Update specs for major refactorings
- Keep specifications synchronized with implementation

### 6.5 Testing

- Write tests as part of implementation, not after
- Aim for high coverage but prioritize meaningful tests
- Test both happy paths and error scenarios

## 7. References

### Architecture Documentation
- [`architecture.md`](architecture.md): System architecture, component interactions, security design, data lifecycle

### Project-Specific Workflows
- **wpm-web**: See `wpm-web/SPEC/spec.md` - Workflow section (Specification → Mockup → Implementation → Testing)
- **wpm-backend**: See `wpm-backend/SPEC/spec.md` - Development Workflow section (Spec Definition → Review WPM Library → Implement & Code Review → Test)
- **wpmv2**: See `wpmv2/SPEC/spec.md` - Project-specific workflow

### Project Specifications
- **wpm-web**: `wpm-web/SPEC/spec.md` and `wpm-web/SPEC/ui/` for UI specifications
- **wpm-backend**: `wpm-backend/SPEC/spec.md` for API specifications
- **wpmv2**: `wpmv2/SPEC/` for domain layer specifications

### Coding Standards
- **wpm-web**: `wpm-web/SPEC/clean_coding_principles.md` (if exists)
- **wpm-backend**: `wpm-backend/SPEC/clean_coding_principles.md`
- **wpmv2**: `wpmv2/SPEC/clean_coding_principles.md`

## 8. Example Workflow

### Scenario: Add Asset Metadata Display Feature

1. **Definition Phase**:
   - User Story: "As a portfolio manager, I want to see asset metadata (sector, industry) in the portfolio overview so that I can analyze portfolio diversification"
   - UX Flow: User views portfolio table, metadata loads asynchronously, displays in additional columns
   - Acceptance Criteria: Metadata displays for all assets, handles missing metadata gracefully, loads without blocking main table

2. **Design Phase**:
   - Technical Requirements: 
     - Backend: New endpoint `GET /asset/metadata/all` or extend existing endpoint
     - Frontend: Add metadata columns to table, fetch metadata after positions load
     - Domain: Use existing `AssetService.get_metadata_batch()`
   - Tasks:
     - `WPM-XXX-B01`: Add metadata endpoint to backend (if needed)
     - `WPM-XXX-F01`: Add metadata columns to portfolio table
     - `WPM-XXX-F02`: Implement metadata fetching service
   - Dependencies: F01 depends on B01 (if new endpoint), F02 depends on F01

3. **Development Phase**:
   - Update `wpm-backend/SPEC/spec.md` with new endpoint specification
   - Implement backend endpoint (if needed)
   - Update `wpm-web/SPEC/ui/portfolio-overview.md` with metadata columns
   - Implement frontend changes
   - Write tests for both backend and frontend
   - Regenerate OpenAPI client if backend changed
   - Code review and merge
   - **Development Checkpoint**: Project Owner reviews implementation, tests, and verifies feature meets acceptance criteria

**Checkpoint Flow**:
- After Definition Phase: 
  1. Critic reviews `definition.md` for completeness, clarity, and scope
  2. Project Owner reviews `definition.md` and approves before Design begins
- After Design Phase:
  1. Critic reviews `design.md` and `tasks.md` for completeness, clarity, KISS, and non-functional characteristics
  2. Project Owner reviews `design.md` and `tasks.md` and approves before Development begins
- After Development Phase: Project Owner reviews implementation and approves before feature is marked complete

This example demonstrates how the three phases work together with checkpoints to deliver a complete feature.
