# Deployment architecture

**Status:** Approved hosting direction; deployment implementation pending.

## 1. Decision

Use Cloudflare Workers with Static Assets to host the React documentation application.

The application is expected to be built into static assets. A Worker can serve those assets and provide request handling if a real server-side requirement emerges.

## 2. Deployment flow

```text
Git repository
    |
    v
Build pipeline
    |
    v
Install locked dependencies
    |
    v
Run lint, type, and test checks
    |
    v
Build React application
    |
    v
Deploy Worker with Static Assets
    |
    v
Validate deployed routes and assets
```

The exact build and deployment commands must be taken from the selected current Cloudflare tooling and the generated project configuration. Do not add a Wrangler configuration pre-emptively if the chosen current Cloudflare workflow uses a different configuration approach.

## 3. Static and dynamic responsibilities

| Requirement | Initial approach |
|---|---|
| Documentation pages | Static application output |
| MDX rendering | Build-time integration where supported |
| Search index | Generated during build |
| Playground UI | Client-side React |
| Server endpoint | Add Worker handler only if justified |
| Persistent data | No storage service initially |

No D1, KV, R2, Durable Objects, Queues, or other data services are part of the initial architecture.

## 4. Environments

The implementation should define development, preview, and production workflows. Preview deployments should be used to validate changes before production. Environment-specific secrets or bindings must not be committed to the repository.

## 5. CI/CD

A Git-connected build and deployment workflow is preferred. The pipeline should:

1. Install dependencies from the lockfile.
2. Run formatting/lint checks selected by the project.
3. Run TypeScript checks.
4. Run unit tests.
5. Build the application.
6. Deploy previews for review where supported.
7. Deploy production only from the agreed production branch or release process.

The exact pipeline and branch policy remain implementation-time decisions.

## 6. Operational considerations

- Keep credentials in supported secret management, never in source control.
- Validate fallback routing for client-side routes.
- Confirm cache behaviour for hashed assets and HTML entry points.
- Confirm domain and environment configuration before production.
- Verify current Cloudflare compatibility, limits, and pricing before relying on them.

## 7. Rollback

Use Cloudflare's supported deployment/version controls after validating the selected deployment workflow. A code rollback must not be assumed to roll back external resource data; the initial architecture avoids persistent application data.
