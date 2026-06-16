# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: Python 3.12+, React 18+

**Primary Dependencies**: FastAPI, uv (backend), MUI, pnpm (frontend)

**Storage**: [if applicable, e.g., PostgreSQL, Redis or N/A]

**Testing**: pytest (backend), Vitest/Jest (frontend)

**Target Platform**: [e.g., Linux server, Web Browser]

**Project Type**: Web Application (DDD + Hexagonal)

**Performance Goals**: [domain-specific, e.g., <200ms API response]

**Constraints**: DDD + Hexagonal architecture strictly enforced; Mandatory `docs/` updates.

**Scale/Scope**: [domain-specific]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] Architecture follows DDD + Hexagonal patterns.
- [ ] Backend uses FastAPI and uv.
- [ ] Frontend uses React, MUI, and pnpm.
- [ ] Feature includes documentation updates in `docs/`.
- [ ] `docs/linguagem_ubiqua.md` updated if new terms introduced.

## Project Structure

### Documentation (this feature)

```text
docs/
├── [feature-name].md    # Feature-specific documentation
└── linguagem_ubiqua.md  # Mandatory ubiquitous language terms

specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
backend/                # FastAPI project (managed by uv)
├── src/
│   ├── domain/         # Entities, value objects, domain services
│   ├── application/    # Use cases, ports (interfaces)
│   ├── infrastructure/ # Adapters (DB, external APIs)
│   └── api/            # Entry points (FastAPI routers)
└── tests/

frontend/               # React project (managed by pnpm)
├── src/
│   ├── components/     # MUI components
│   ├── hooks/
│   ├── services/       # API clients
│   └── store/
└── tests/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
