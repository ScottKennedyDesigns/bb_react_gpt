# ADR-003: Hosting on Cloudflare Workers with Static Assets

- **Status:** Approved
- **Date:** 2027-01-01
- **Milestone:** 0.2.0

## Context

The project requires a responsive documentation website and may later need server-side request handling. The initial site can be delivered as static build output.

## Decision

Host the application using Cloudflare Workers with Static Assets.

Use static assets for the built React application. Introduce Worker request handlers only for a specific server-side requirement.

## Rationale

This provides static delivery and a path to add server functionality without requiring a separate backend for every page. It aligns with the approved Workers hosting choice.

## Alternatives considered

- Cloudflare Pages: not selected for this new project because Workers with Static Assets is the approved direction.
- A separate server/API from the outset: not selected because no server-side requirement has been established.

## Consequences

- The exact Cloudflare CLI and configuration must be confirmed at implementation time.
- Do not add a Wrangler configuration if the selected current Cloudflare workflow calls for another configuration approach.
- No Cloudflare data products are required initially.
- Deployment previews, production configuration, caching, and fallback routing require validation before release.
