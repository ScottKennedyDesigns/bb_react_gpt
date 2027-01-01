# ADR-005: Build-time documentation search

- **Status:** Approved
- **Date:** 2027-01-01
- **Milestone:** 0.2.0

## Context

Readers need to find documentation by title, component name, heading, or keyword. The initial content set does not establish a need for a hosted search service.

## Decision

Generate a search index during the site build and query it from the client-side search interface.

Index fields should be limited to useful discovery metadata and searchable text, such as page title, headings, keywords, and a short description.

## Rationale

A build-time index avoids introducing a database or external search service for the initial release and fits the static-first deployment architecture.

## Consequences

- Index generation and update behaviour must be tested during implementation.
- Search results must link to canonical documentation routes.
- Search must remain usable with keyboard and assistive technology.
- Reassess the approach if content volume, multilingual requirements, or search relevance needs outgrow the local index.
