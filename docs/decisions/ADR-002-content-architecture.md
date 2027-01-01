# ADR-002: Documentation content architecture

- **Status:** Approved
- **Date:** 2027-01-01
- **Milestone:** 0.2.0

## Context

The website needs structured documentation that can be authored and reviewed independently of the React application. It must also distinguish official Backbase information from site-level explanations and demonstrations.

## Decision

Use MDX for documentation pages and TypeScript metadata for navigation and discovery information.

Keep content separate from application UI and playground implementation.

## Source and verification rules

- Official Backbase documentation and verified project sources are authoritative for Backbase specifications.
- Do not invent component properties, states, APIs, token values, or usage requirements.
- Identify illustrative React demonstrations as site examples unless their equivalence to an official implementation is verified.
- Keep provenance or source references with relevant content where practical.
- If a specification cannot be verified, omit it or explicitly mark it as unverified.

## Consequences

- Content can be reviewed without changing the site shell.
- Metadata can support navigation and search without duplicating full page content.
- A content schema should be finalized against the first real verified pages, not invented in advance.
- MDX build integration and content validation must be tested during implementation.
