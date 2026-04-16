<!--
Sync Impact Report
- Version change: 1.0.0 → 1.1.0
- List of modified principles:
  - I. Library-First → I. Layered Architecture (Strict Flow)
  - II. CLI Interface → II. Strict Module Boundaries
  - III. Test-First → III. Local-First Persistence
  - IV. Integration Testing → IV. Grade Handling Integrity
  - V. Simplicity & YAGNI → V. Controlled AI Integration
- Added sections: Technical Constraints, Data Models, Non-Goals (v1)
- Removed sections: None
- Templates requiring updates:
  - .specify/templates/plan-template.md (✅ updated)
  - .specify/templates/spec-template.md (✅ updated)
  - .specify/templates/tasks-template.md (✅ updated)
- Follow-up TODOs: None
-->

# Climber App Constitution

## Core Principles

### I. Layered Architecture (Strict Flow)
The application MUST follow a strict unidirectional dependency flow: UI (screens + components) → Domain (use cases + entities) → Data (repositories + local DB + API client). UI never talks to Data directly; all data access and business logic MUST flow through the Domain layer.

### II. Strict Module Boundaries
Feature modules (`climbs`, `dashboard`, `suggestions`, `profile`) MUST remain isolated.
- `climbs`: Owns logging and validation; must not know about AI or dashboard.
- `dashboard`: Read-only aggregations; must not write climb data.
- `suggestions`: Gemini API integration; must not persist data.
- `shared`: Grade utilities and DB helpers; must not import from feature modules.

### III. Local-First Persistence
SQLite (via expo-sqlite) is the single source of truth. The app functions entirely offline for core features. There is no cloud sync, no authentication, and no multi-user support in v1. Migrations MUST be versioned from day one.

### IV. Grade Handling Integrity
Support both V-scale (V0–V17) and YDS (5.0–5.15d). Validation lives exclusively in `shared/gradeUtils`. Unknown systems are stored as freetext with a warning flag, ensuring no user data is silently rejected.

### V. Controlled AI Integration
Gemini API calls MUST be isolated behind `SuggestionsService`. Network state MUST be checked before calls; UI must provide non-blocking feedback during offline states. All prompts MUST include system instructions limiting responses to route suggestions only.

## Technical Constraints
- **State Management**: Use React Context API; no complex global state managers (Redux/Zustand) allowed for v1.
- **Network**: No outbound calls permitted EXCEPT to the Gemini API.
- **Dashboard**: All queries MUST be read-only aggregations; mutation of climb data within the dashboard module is strictly forbidden.

## Data Models
- **Climb**: Includes `id (UUID)`, `routeName`, `grade`, `gradeSystem`, `date (ISO 8601)`, `result (sent/attempt)`, and `createdAt`.
- **UserProfile**: A singleton entity containing `name`, `homeGym`, `climbingSince`, and `goals`.

## Governance
- **Amendment Procedure**: Any change to module boundaries or data flow requires a constitution version bump and template re-sync.
- **Compliance**: All implementation plans MUST pass the "Constitution Check" gate, specifically verifying the UI-Domain-Data separation.
- **Non-Goals (v1)**: Multi-user support, cloud sync, desktop optimization, and AI response caching are explicitly out of scope.

**Version**: 1.1.0 | **Ratified**: 2026-04-16 | **Last Amended**: 2026-04-16
