# ADR-001: Technology stack

- **Status:** Approved
- **Date:** 2027-01-01
- **Milestone:** 0.2.0

## Context

The project needs a maintainable React documentation website with an interactive component playground. The repository baseline contains no application framework or dependencies.

## Decision

Adopt the following technology direction:

- React for the user interface
- TypeScript for application and metadata typing
- Vite for development and production builds
- MDX for documentation authoring
- CSS variables for site-level styling and token presentation
- React Router as the proposed routing library, subject to implementation-time validation
- Vitest for unit tests
- Playwright for end-to-end browser tests

## Rationale

This combination provides a modular client application, typed metadata, an MDX documentation workflow, and a conventional build/test pipeline without requiring a full-stack framework at the outset.

## Alternatives considered

- Next.js or another full-stack React framework: not selected because server rendering and framework-specific server features are not currently required.
- TypeScript-only documentation content: not selected because MDX better supports long-form documentation with embedded React demonstrations.

## Consequences

- Package versions must be selected and compatibility checked when the application foundation is created.
- MDX integration must be validated against the chosen Vite toolchain.
- The project should avoid framework-specific server features unless a concrete requirement appears.
- This ADR does not indicate that any dependency has been installed.
