<!--
Sync Impact Report:
- Version change: [CONSTITUTION_VERSION_OLD] → 1.0.0
- List of modified principles:
    - [PRINCIPLE_1_NAME] → I. Architectural Integrity (DDD + Hexagonal)
    - [PRINCIPLE_2_NAME] → II. Continuous Documentation
    - [PRINCIPLE_3_NAME] → III. Backend Excellence (FastAPI + uv)
    - [PRINCIPLE_4_NAME] → IV. Frontend Standards (React + MUI + pnpm)
    - [PRINCIPLE_5_NAME] → V. Ubiquitous Language
- Added sections: Technology Stack, Development Workflow
- Removed sections: N/A
- Templates requiring updates:
    - ✅ .specify/templates/plan-template.md
    - ✅ .specify/templates/spec-template.md
    - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->

# Aula 1506 Constitution

## Core Principles

### I. Architectural Integrity (DDD + Hexagonal)
The project MUST strictly adhere to Domain-Driven Design (DDD) and Hexagonal Architecture (Ports and Adapters). Core domain logic must be isolated from external frameworks, databases, and APIs. Boundaries between layers must be clearly defined and enforced.

### II. Continuous Documentation
Documentation is as important as code. Every feature MUST include an update to the project documentation within the `docs` folder. Features are not considered complete until the documentation reflects the new changes and functionality.

### III. Backend Excellence (FastAPI + uv)
Backend development MUST use FastAPI. Dependency management and packaging MUST be handled by `uv` to ensure fast, reliable, and reproducible environments.

### IV. Frontend Standards (React + MUI + pnpm)
Frontend development MUST use React combined with Material UI (MUI) for a consistent and modern user interface. Dependency management MUST be handled by `pnpm`.

### V. Ubiquitous Language
To ensure clear communication between all stakeholders, a `docs/linguagem_ubiqua.md` file is mandatory. This file must define all business terms and concepts used in the codebase and documentation, serving as the single source of truth for project terminology.

## Technology Stack

The project utilizes the following core technologies:
- **Backend**: FastAPI (Python) managed by `uv`.
- **Frontend**: React (TypeScript/JavaScript) with MUI, managed by `pnpm`.
- **Documentation**: Markdown files stored in the root `docs/` directory.

## Development Workflow

1. **Specification**: Every feature begins with a clear specification in `.specify/`.
2. **Architecture**: Implementations must follow the DDD + Hexagonal pattern.
3. **Documentation**: Updates to the `docs/` folder, including `linguagem_ubiqua.md` if new terms are introduced, are required for every feature.
4. **Validation**: All changes must be verified through testing and documentation review.

## Governance

The constitution is the supreme guide for project development. Any deviations must be justified and approved. 

- **Amendments**: Changes to these principles require a version bump and ratification.
- **Compliance**: All contributions are reviewed for adherence to these principles.
- **Versioning**: Semantic versioning is used for the constitution itself.

**Version**: 1.0.0 | **Ratified**: 2026-06-15 | **Last Amended**: 2026-06-15
