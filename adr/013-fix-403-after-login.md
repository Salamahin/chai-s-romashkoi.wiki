# Fix 403 After Login

Date: 2026-04-16
Status: Proposed

## Context

After a successful Google OAuth token exchange, users are immediately redirected to `HomePage`, which calls `getHomeData(token)` in `home_service.ts`. In production, `VITE_API_URL` is left empty by the Terraform `local_file` resource (it writes an empty `.env.production.local`), so `getHomeData` short-circuits and returns a zero-value object — the app Lambda at `GET /` is never reached from the frontend.

This makes the home badge permanently zero and leaves the `GET /` route untestable in production. More importantly, every other API call (profile, relations, log) goes to a relative path routed through CloudFront — but the CloudFront distribution has no ordered cache behaviour for the exact root path `/`. A `GET /` request therefore falls through to the S3 default behaviour, which serves `index.html` with HTTP 200. If the browser ever constructs that call with an `Authorization` header, S3's OAC signing conflicts with the forwarded custom header and returns 403.

Two concrete failure modes:

1. **Root path not routed to the app Lambda.** The CloudFront distribution defines ordered behaviours for `/auth/*`, `/profile`, `/profile/*`, `/relations`, `/relations/*`, `/log`, `/log/*` but has no entry for the exact path `/`. Any authenticated call to `GET /` bypasses the app Lambda entirely.

2. **Session TTL is 15 minutes with no refresh path.** `SESSION_TTL_SECONDS` defaults to 900 s. After expiry every Lambda returns 401. Components detect `msg.includes('401')` and call `onclearauth()`, sending the user back to the login screen — perceived as a 403/auth failure by users who expect a longer session.

The fix has three parts: add a CloudFront ordered behaviour for `/`, wire `VITE_API_URL` to a non-empty value at build time, and extend the session TTL to a more usable duration (8 hours).

## Architecture

### Components

| Component | Responsibility |
|---|---|
| `deploy/modules/frontend/main.tf` | Add an ordered CloudFront cache behaviour for the exact path `/` pointing to the app-handler origin. |
| `deploy/modules/frontend/main.tf` (env file) | Write `VITE_API_URL` (relative empty string or absolute app function URL) into `.env.production.local` so `home_service.ts` actually calls the backend. |
| `deploy/modules/lambda/variables.tf` | Raise the default `session_ttl_seconds` from 900 to 28800 (8 hours). |
| `frontend/src/lib/home_service.ts` | Remove the early-return guard that silences network errors when `apiUrl` is empty; always call the backend via a relative path. |

### Interfaces

```typescript
// home_service.ts — no interface change, only internal guard removal
export async function getHomeData(sessionToken: string): Promise<HomeData>

// No new types needed
```

```hcl
// modules/lambda/variables.tf — updated default
variable "session_ttl_seconds" {
  description : string = "Session lifetime in seconds"
  type        : number
  default     : 28800   // was 900
}

// modules/frontend/main.tf — new ordered_cache_behavior block (pseudocode shape)
ordered_cache_behavior {
  path_pattern     : "/"
  target_origin_id : "app-handler"
  allowed_methods  : ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
  cached_methods   : ["GET", "HEAD"]
  min_ttl / default_ttl / max_ttl : 0
  forwarded_values : { query_string: true, headers: ["*"], cookies: "all" }
}

// modules/frontend/main.tf — env injection updated
resource "local_file" "frontend_env" {
  content : "VITE_API_URL=\n"   // empty string keeps relative-path behaviour
}
```

### Data flow

```
Browser (post-login)
  └─► GET / (with Authorization: Bearer <token>)
        │
        ▼
  CloudFront distribution
        │  new ordered behaviour: path_pattern = "/"
        ▼
  app-handler origin  (Lambda Function URL)
        │
        ▼
  app.handler.handler()
    ├── require_session(headers, secret, now_utc)  ← pure, no I/O
    ├── RelationRepository.count_pending_received(email)  ← DynamoDB
    └── { message, pending_relations_count }
        │
        ▼
  home_service.ts  ← assertOk(res) → HomeData
        │
        ▼
  HomePage.svelte  ← renders badge count
```

Without the fix: `GET /` hits S3 default behaviour → returns `index.html` (HTML, not JSON) → `res.json()` throws a parse error or S3 returns 403 when the OAC signing conflicts with the forwarded Authorization header.

### Boundary map

| Boundary | Side effect |
|---|---|
| CloudFront (Terraform) | Routes HTTP requests; no business logic. |
| `app.handler.handler` | Reads env vars (`SESSION_SECRET`, `PROFILES_TABLE_NAME`), calls `datetime.now(UTC)` for clock, delegates to pure `require_session` and DynamoDB repository. |
| `require_session` | Pure: takes headers, secret, timestamp; returns `SessionClaims` or raises `VerificationError`. No I/O. |
| `RelationRepository.count_pending_received` | DynamoDB Query — sole I/O in the happy path. |
| `home_service.ts` | `fetch` call — the only network side effect on the frontend for this flow. |

## Implementation plan

### `infrastructure_engineer`

**1. Add an ordered CloudFront cache behaviour for `GET /`.**

In `deploy/modules/frontend/main.tf`, insert a new `ordered_cache_behavior` block before the existing `/auth/*` behaviour (or at minimum before the default behaviour). The new block must:

- `path_pattern = "/"`
- `target_origin_id = "app-handler"`
- `viewer_protocol_policy = "redirect-to-https"`
- `allowed_methods = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]`
- `cached_methods = ["GET", "HEAD"]`
- `min_ttl = 0`, `default_ttl = 0`, `max_ttl = 0` (caching disabled — response is user-specific)
- `forwarded_values`: `query_string = true`, `headers = ["*"]` (so Authorization reaches Lambda), `cookies { forward = "all" }`

This mirrors the structure of the existing `/profile` exact-match behaviour already in the file.

**2. Extend the default session TTL.**

In `deploy/modules/lambda/variables.tf`, change the default value of `session_ttl_seconds` from `900` to `28800` (8 hours). No new variable is needed; the existing variable is already wired through to the `SESSION_TTL_SECONDS` environment variable on the `auth_handler` Lambda.

**3. Keep the `local_file.frontend_env` no-op.**

The `content = ""` approach is correct: all API paths are relative (`/auth/session`, `/profile`, etc.) and resolved by CloudFront. No change needed here — `VITE_API_URL` must remain unset (empty string) so that `home_service.ts`'s fallback to a relative path (`""`) works correctly. Confirm that `home_service.ts` constructs the URL as `fetch(apiUrl + "/")` or simply `fetch("/")` rather than requiring an absolute base.

No new Terraform resources, IAM changes, or DynamoDB changes are required.

### `python_developer`

No backend changes are required. The `app.handler.handler` already correctly:

- Verifies the session token via `require_session`.
- Queries `count_pending_received` on the relations repository.
- Returns `{ message, pending_relations_count }` with `CORS_HEADERS`.

The only verification needed: confirm that the handler's `raw_path == "/"` guard still matches when CloudFront forwards the root path. CloudFront preserves the original request path, so `rawPath` in the Lambda event will be `"/"`. No code change needed.

If a regression test is desired, add a unit test in `tests/` that calls the handler with a synthetic event where `rawPath = "/"` and a valid session token, asserting a 200 response with `pending_relations_count` present. Use the existing `mock_aws` / `table` fixture from `tests/conftest.py`.

### `frontend_developer`

**1. Remove the early-return guard in `home_service.ts`.**

The current guard:

```typescript
if (!apiUrl) return { message: '', pending_relations_count: 0 }
```

silences every network call when `VITE_API_URL` is empty. In production the URL is empty and relative paths are used. Replace the guard with a fetch to the relative root path when `apiUrl` is empty:

```typescript
// home_service.ts

const apiUrl = (import.meta.env.VITE_API_URL as string | undefined) ?? ''

export async function getHomeData(sessionToken: string): Promise<HomeData> {
  const url = apiUrl !== '' ? apiUrl : '/'
  const res = await fetch(url, {
    headers: { Authorization: `Bearer ${sessionToken}` },
  })
  await assertOk(res)
  return (await res.json()) as HomeData
}
```

In dev mode `VITE_API_URL` is `http://localhost:8000` (from the dev server's Vite config or a `.env.development.local`), so `url` resolves to the full dev URL. In production it is empty so `url` becomes `"/"`, which CloudFront routes to the app Lambda via the new ordered behaviour.

**2. Verify auth-error detection is 401-specific.**

`HomePage.svelte` already checks `msg.includes('401')` to distinguish session expiry from other errors. No change needed — a genuine 403 from a misconfigured route would surface as `error = msg` and be displayed to the user rather than silently logging out. This is the correct behaviour.

**3. No new components or service modules required.**

The fix is purely in `home_service.ts` (one line changed, one line added). Run `npx svelte-check --tsconfig tsconfig.json` after the change to confirm no type regressions.

## Open questions

1. Should the session TTL be made configurable via a Terraform variable passed through the CI pipeline (e.g., via `TF_VAR_session_ttl_seconds`), or is hardcoding the new 8-hour default in `variables.tf` sufficient? The current architecture already supports override via the variable; no code change is needed to support pipeline injection.

2. The `home_service.ts` fix sends `GET /` to CloudFront in production. Should the `app_handler` Lambda also handle `OPTIONS /` pre-flight? Currently `CORS_HEADERS` is returned on all responses including errors, so pre-flight is implicitly handled by CloudFront's CORS config on the Function URL resource. Confirm that the CloudFront ordered behaviour for `/` does not need an explicit OPTIONS pass-through.

3. The session is not refreshed — after 8 hours the user is logged out. Is silent re-authentication (re-running the Google GSI flow in the background) desirable, or is an explicit logout acceptable? This ADR does not address token refresh; that would be a separate feature.
