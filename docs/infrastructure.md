# Infrastructure

This API is the Elysia service behind the Next.js site. The browser does not call it with a token it can read. The Next.js app does.

```mermaid
flowchart LR
  browser[Browser]
  nextApp[Next_frontend]
  proxy["/api/v3 proxy"]
  api[Elysia_API]
  supabase[Supabase]
  browser --> nextApp
  nextApp --> proxy
  proxy -->|"Bearer from the httpOnly cookie"| api
  nextApp -->|"projects, work, education, site copy"| supabase
  nextApp -->|"API_URL for server calls"| api
```

## Session

Login sets an httpOnly cookie on the Next.js origin. The Next.js route `/api/v3/*` reads that cookie and sends `Authorization: Bearer` to this API. A direct browser call to this API has no token unless the caller already has one. `NATEE_SIGNED_IN` is only a marker for the frontend. It is not accepted as a credential here.

Admin writes on the public content tables do not go through this API. The Next.js app writes those with the Supabase service-role key after it has checked `/v3/me` for the ADMIN role.

## Version

This service's package version is `package.json` `version`. The short commit visitors see is rendered by the frontend from the commit that built the Next.js app, not from this process.

## Secrets

Do not put database URLs, peppers, provider secrets, or service-role keys in this folder or in a commit. Those stay in environment variables.
