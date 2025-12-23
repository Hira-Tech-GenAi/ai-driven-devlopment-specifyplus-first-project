<!-- Sync Impact Report
Version change: 0.0.0 (initial) -> 0.1.0
Modified principles: All (initial creation)
Added sections: All (initial creation)
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending (Constitution Check section needs update to reflect new principles)
  - .specify/templates/spec-template.md: ✅ updated (implicit adherence)
  - .specify/templates/tasks-template.md: ✅ updated (implicit adherence)
  - .gemini/commands/*.toml: ✅ updated (no changes needed)
Follow-up TODOs: None
-->
# Hello-AIDD Project Constitution

## Core Principles

### I. Library-First
Every feature starts as a standalone library. Libraries must be self-contained, independently testable, and well-documented. Each library must have a clear purpose; organizational-only libraries are to be avoided.

### II. CLI Interface
Every library exposes its functionality via a Command Line Interface (CLI). Libraries should adhere to a text in/out protocol: standard input/arguments for input, standard output for results, and standard error for errors. Both JSON and human-readable formats must be supported for output.

### III. Test-First (NON-NEGOTIABLE)
Test-Driven Development (TDD) is mandatory. Tests must be written first, approved by the user, and then must fail before any implementation begins. The Red-Green-Refactor cycle is strictly enforced for all development.

### IV. Integration Testing
Key areas requiring robust integration tests include: new library contract tests, changes to existing contracts, inter-service communication, and shared schemas.

### V. Observability
Text I/O ensures debuggability. Structured logging is required to provide insight into system behavior. Adherence to a MAJOR.MINOR.BUILD versioning format is mandated. Principles of simplicity and "You Aren't Gonna Need It" (YAGNI) should guide design and implementation.

## Additional Constraints

Technology stack requirements, compliance standards, and deployment policies must be explicitly documented and followed.

## Development Workflow

All code review requirements, testing gates, and the deployment approval process must be clearly defined and strictly adhered to.

## Governance

All Pull Requests (PRs) and reviews must verify compliance with this constitution. Any architectural or implementation complexity must be thoroughly justified. The `README.md` file serves as the primary source for runtime development guidance.

**Version**: 0.1.0 | **Ratified**: 2025-12-23 | **Last Amended**: 2025-12-23