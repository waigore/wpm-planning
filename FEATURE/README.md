# Feature Request Documentation

This directory contains documentation for all feature requests in the WPM Portfolio Planner system.

## Directory Structure

Each feature request has its own folder named with the feature code (e.g., `WPM-001/`). Within each folder, the following files should be created:

```
FEATURE/
  WPM-XXX/
    definition.md    # Requirement definition (Definition phase output)
    design.md        # Technical design (Design phase output)
    tasks.md         # Task breakdown list (Design phase output)
```

## File Templates

### definition.md Template

```markdown
# WPM-XXX: [Feature Name] - Definition

## User Stories

### Story 1: [Story Title]
**As a** [persona], **I want** [goal] **so that** [benefit]

**Persona**: [Description of the user persona]
**Goal**: [What the user wants to accomplish]
**Benefit**: [Why this is valuable]

**Acceptance Criteria**:
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

**UX Flow - Happy Path**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**UX Flow - Alternate Paths**:
- [Alternate path 1]
- [Alternate path 2]

**Error Handling**:
- [Error scenario 1]: [How it's handled]
- [Error scenario 2]: [How it's handled]

**Edge Cases**:
- [Edge case 1]
- [Edge case 2]
```

### design.md Template

```markdown
# WPM-XXX: [Feature Name] - Technical Design

## Overview
[Brief description of the feature from a technical perspective]

## Technical Requirements

### Components Required
- [Component 1]: [Description]
- [Component 2]: [Description]

### Frameworks and Libraries
- [Framework/Library 1]: [Purpose]
- [Framework/Library 2]: [Purpose]

## Data Model

### New Models
[If applicable, describe new data models]

### Model Extensions
[If applicable, describe modifications to existing models]

## Component Interactions

[Include mermaid diagrams for complex flows if needed]

```mermaid
sequenceDiagram
    participant User
    participant Component1
    participant Component2
    User->>Component1: [Action]
    Component1->>Component2: [Interaction]
```

## Architectural Considerations

[Reference how this aligns with architecture.md principles]

## Dependencies
- [Dependency 1]: [Description]
- [Dependency 2]: [Description]
```

### tasks.md Template

```markdown
# WPM-XXX: [Feature Name] - Task Breakdown

## Tasks

### WPM-XXX-B01: [Backend Task Description]
- **Project**: wpm-backend
- **Complexity**: Small/Medium
- **Dependencies**: None / [List dependencies]
- **Description**: [Detailed task description]
- **Acceptance Criteria**: [Reference to definition.md criteria]

### WPM-XXX-F01: [Frontend Task Description]
- **Project**: wpm-web
- **Complexity**: Small/Medium
- **Dependencies**: WPM-XXX-B01
- **Description**: [Detailed task description]
- **Acceptance Criteria**: [Reference to definition.md criteria]

### WPM-XXX-D01: [Domain Task Description]
- **Project**: wpmv2
- **Complexity**: Small/Medium
- **Dependencies**: None / [List dependencies]
- **Description**: [Detailed task description]
- **Acceptance Criteria**: [Reference to definition.md criteria]

## Task Dependencies

```mermaid
graph LR
    B01[WPM-XXX-B01] --> F01[WPM-XXX-F01]
    D01[WPM-XXX-D01] --> B01
```

## Implementation Order
1. [First task to implement]
2. [Second task to implement]
3. [Third task to implement]
```

## Workflow Reference

For detailed information about the workflow phases and how to create these documents, see [`../SPEC/workflow.md`](../SPEC/workflow.md).

## Feature Request Registry

The master list of all feature requests is maintained in [`feature-requests.md`](feature-requests.md).
