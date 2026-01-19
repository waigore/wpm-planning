# Feature Request Registry

This document maintains a centralized registry of all feature requests for the WPM Portfolio Planner system. Each feature request is assigned a unique code starting from WPM-001 and tracked through its lifecycle.

## Registry Format

Each feature request entry includes:
- **Code**: Unique identifier (WPM-001, WPM-002, etc.)
- **Description**: One-line description of the feature
- **Status**: Current status (Definition, Design, Development, Complete, On Hold, Cancelled)

## Status Definitions

- **Definition**: Feature is in the Definition phase (user stories, UX flows being created)
- **Design**: Feature is in the Design phase (technical design, task breakdown)
- **Development**: Feature is in the Development phase (implementation in progress)
- **Complete**: Feature has been fully implemented, tested, and deployed
- **On Hold**: Feature work has been paused
- **Cancelled**: Feature has been cancelled and will not be implemented

## Feature Requests

| Code | Description | Status |
|------|-------------|--------|
| WPM-001 | User authentication and login | Complete |
| WPM-002 | Portfolio overview with positions table | Complete |

## Adding New Feature Requests

When adding a new feature request:

1. Assign the next available code (e.g., if WPM-002 is the last entry, new feature is WPM-003)
2. Add entry to the table above with code, description, and status "Definition"
3. Create folder structure: `FEATURE/WPM-XXX/` with `definition.md`, `design.md`, and `tasks.md`
4. Update status as feature progresses through workflow phases

## Feature Request Structure

Each feature request (WPM-XXX) should have the following folder structure:

```
FEATURE/
  WPM-XXX/
    definition.md    # Requirement definition (Definition phase output)
    design.md        # Technical design (Design phase output)
    tasks.md         # Task breakdown list (Design phase output)
```

For detailed workflow information, see [`../SPEC/workflow.md`](../SPEC/workflow.md).
