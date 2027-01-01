# Architecture overview

**Project:** `bb_react_gpt`  
**Architecture milestone:** 0.2.0  
**Status:** Approved direction; implementation pending.

## 1. Purpose

Build a maintainable React-based documentation website for the Backbase Design System. The site combines reference documentation with an interactive playground for demonstrating verified component behaviour and examples.

The repository is the source of truth for this project. It remains separate from the original Backbase Design System documentation project.

## 2. Architectural principles

1. **Verified information only.** Official Backbase documentation and verified project sources govern specifications, tokens, APIs, and component behaviour.
2. **Content and application separation.** MDX documentation, structured metadata, reusable site UI, and demonstration implementations have distinct responsibilities.
3. **Static-first delivery.** Documentation should work without requiring a server request for every page.
4. **Progressive capability.** Add Worker endpoints or Cloudflare services only when a concrete requirement exists.
5. **Accessible by design.** Accessibility is addressed in page templates, navigation, controls, and playground interactions.
6. **Incremental delivery.** Each milestone has reviewable changes and validation criteria.

## 3. Logical architecture

```text
Browser
  |
  v
React documentation application
  |-- Site shell and navigation
  |-- Documentation renderer (MDX)
  |-- Search interface
  `-- Interactive component playground
        |
        v
Content and metadata
  |-- Verified MDX documentation
  |-- Typed navigation/page metadata
  `-- Verified component and example references
        |
        v
Vite build output
        |
        v
Cloudflare Worker + Static Assets
  |-- Static application assets
  `-- Optional request handlers, only when needed
```

This diagram describes logical boundaries. It does not prescribe an implementation API or imply that a Worker endpoint is required for normal documentation rendering.

## 4. Application layers

### Presentation

React components provide the site shell, navigation, page layout, search interface, and playground UI. Shared presentation components must not become the source of Backbase product specifications.

### Documentation

MDX files contain authored documentation. Pages should identify the source and verification status of factual Backbase claims where practical. React components may be embedded for demonstrations, but documentation must remain readable when a demonstration is unavailable.

### Metadata

TypeScript metadata describes page identifiers, titles, navigation hierarchy, categories, keywords, and relationships. Metadata must not duplicate full documentation content or become a competing source of truth.

### Playground

The playground hosts controlled demonstrations. Each example must be traceable to a verified specification or clearly labelled as an illustrative site-level example. A local React demonstration must not be represented as the official Backbase implementation unless verified.

### Hosting

Cloudflare Workers with Static Assets serve the built site. Server-side functionality is optional and should be introduced only for a documented use case.

## 5. Initial technology direction

- React
- TypeScript
- Vite
- MDX
- CSS variables for site-level theming and token presentation
- React Router, subject to confirming routing needs during foundation setup
- Vitest for unit-level checks
- Playwright for browser-level checks

These are approved architectural choices or defaults, not dependencies already present in the repository. Exact package versions and compatibility must be checked at implementation time.

## 6. Explicit non-goals for 0.2.0

- Building React application code
- Installing dependencies
- Publishing invented Backbase component definitions or tokens
- Creating a database or adding KV, R2, D1, Durable Objects, or other Cloudflare services without a requirement
- Adding user accounts or an administration system
- Committing to a specific component catalogue before source verification

## 7. Quality attributes

The platform should be maintainable, responsive, accessible, fast to navigate, and easy to extend. WCAG 2.2 AA is the proposed accessibility target; conformance must be tested rather than assumed.

## 8. Open implementation-time validations

Before implementation, confirm current React, Vite, MDX, router, testing, and Cloudflare compatibility and select supported versions. Validate the Cloudflare deployment configuration against current documentation and the actual project scaffold.
