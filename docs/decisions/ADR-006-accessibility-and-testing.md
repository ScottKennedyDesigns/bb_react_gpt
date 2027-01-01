# ADR-006: Accessibility and quality strategy

- **Status:** Approved
- **Date:** 2027-01-01
- **Milestone:** 0.2.0

## Context

The documentation site and playground must be usable across screen sizes and by people using different input methods and assistive technologies.

## Decision

Adopt WCAG 2.2 AA as the proposed accessibility target and include automated and manual validation throughout development.

Use Vitest for unit-level checks and Playwright for end-to-end browser testing.

## Validation areas

- Semantic page structure and heading hierarchy
- Keyboard access and visible focus
- Accessible names, descriptions, and control states
- Colour contrast
- Responsive behaviour and zoom/reflow
- Navigation and search interaction
- Playground controls and preview states
- Broken links and missing documentation routes
- Browser console errors and production build behaviour

## Consequences

- Accessibility requirements must inform shared components and page templates.
- Automated checks are useful but do not alone establish WCAG conformance.
- Manual keyboard and assistive-technology checks are required.
- The target is a project goal, not a claim of existing compliance.
