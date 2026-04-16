# Use Fake OAuth Server for E2E Tests

Date: 2026-04-16
Status: Proposed

## Context

The e2e suite currently runs in Vite `development` mode. In that mode `vite.config.ts`
aliases `LoginPage.svelte` to `LoginPage.dev.svelte` and `auth_service` to
`auth_service.dev.ts`. The dev login page shows a plain "login as dev@local.dev"
button that calls `POST /auth/session` with an empty credential; the dev server
auto-issues a session token without any OAuth exchange.

This means the e2e tests never exercise:
- The real OAuth redirect and authorization-code flow.
- The JWKS-based `verify_google_id_token` path in `auth_handler.py`.
- The production `LoginPage.svelte` component and its Google Sign-In button rendering.

To exercise those paths without real Google credentials we need a local OAuth 2.0
Authorization Server that speaks the same protocol (OIDC discovery, JWKS endpoint,
token endpoint, authorization endpoint) as Google but is fully controllable in tests.

`oauth2-mock-server` (npm package) satisfies this: it self-generates RSA keys, exposes
a standard `/.well-known/openid-configuration` discovery document, a `/jwks` endpoint,
an `/authorize` endpoint, and a `/token` endpoint. It auto-issues tokens for whatever
`login_hint` query parameter arrives on `/authorize` — no pre-registration of users is
needed.

The production `LoginPage.svelte` loads the Google GSI script from
`https://accounts.google.com/gsi/client`, which is an external dependency that will not
be available (or controllable) during e2e runs. Therefore we need a third Vite mode
(`e2e`) that aliases `LoginPage.svelte` to a new `LoginPage.e2e.svelte` that initiates
the standard authorization-code redirect instead of rendering the GSI button.

`auth.py` hard-codes `VALID_ISSUERS` as a frozenset containing only the two Google
issuer strings. In e2e mode the mock server is the issuer, so `VALID_ISSUERS` must
become configurable via an environment variable injected at the boundary (the handler),
passed as a pure value into `verify_google_id_token`.

## Architecture

### Components

| Component | Responsibility |
|---|---|
| `oauth2-mock-server` (npm, e2e only) | Local OIDC provider; issues JWTs signed with ephemeral RSA key; auto-issues for any `login_hint` |
| `integration_tests/global-setup.ts` | Starts `oauth2-mock-server` before Playwright; writes discovery URL and client-id to env |
| `integration_tests/global-teardown.ts` | Stops `oauth2-mock-server` after all tests finish |
| `frontend/src/lib/LoginPage.e2e.svelte` | E2e login page; redirects browser to mock server `/authorize` with `login_hint`; handles `?code=` on return in `App.svelte` |
| `frontend/vite.config.ts` (extended) | New `e2e` mode aliases `LoginPage.svelte` → `LoginPage.e2e.svelte` and `auth_service` → `auth_service.ts` (production service, no alias needed) |
| `backend/src/auth.py` (`verify_google_id_token`) | Accepts `valid_issuers: frozenset[str]` as an explicit parameter instead of reading the module-level constant |
| `backend/src/auth_handler.py` | Reads `OAUTH_VALID_ISSUERS` env var (comma-separated); normalises to `frozenset[str]`; falls back to the two Google issuer strings; passes value into `verify_google_id_token` |
| `backend/src/dev/server.py` (`POST /auth/session` e2e variant) | In e2e mode, accepts a real `code` from the request body, exchanges it with the mock server token endpoint, verifies the returned id_token, and issues a session token — identical to what `auth_handler.py` does in prod |
| `integration_tests/playwright.config.ts` (extended) | Points `webServer` command to `npm run dev:e2e` (new npm script); registers global setup/teardown |
| `integration_tests/tests/login.test.ts` (updated) | Navigates to `/`; clicks "Login" on `LoginPage.e2e.svelte`; completes redirect; asserts Profile button visible |

### Interfaces

```typescript
// integration_tests/global-setup.ts

interface MockServerConfig {
  port: number              // port the mock server listens on
  issuerUrl: string         // e.g. "http://localhost:<port>"
  clientId: string          // arbitrary fixed string, e.g. "e2e-client"
}

async function startMockOAuthServer(config: MockServerConfig): Promise<() => Promise<void>>
// Returns a teardown function. Writes VITE_OAUTH_ISSUER_URL and
// VITE_GOOGLE_CLIENT_ID into process.env so Vite picks them up.
// Also writes OAUTH_VALID_ISSUERS and JWKS_URL into process.env
// for the backend health-check wait logic.
```

```typescript
// frontend/src/lib/LoginPage.e2e.svelte (props interface)

interface Props {
  onauthenticated: () => void
}
// On mount: if window.location.search contains ?code=, calls exchangeToken(code)
// then onauthenticated(). Otherwise renders a "Login" button that builds an
// authorization URL and does window.location.assign() to it.
```

```typescript
// frontend/src/lib/auth_service.ts (unchanged signatures)

export function storeSessionToken(raw: string): void
export async function exchangeToken(credential: string): Promise<void>
  // In production: posts { credential } to /auth/session (Google id_token)
  // In e2e: same endpoint, same body shape — the backend distinguishes by
  //         the JWKS_URL / OAUTH_VALID_ISSUERS env vars, not by a different path.
export function getSessionToken(): string | null
export function clearSession(): void
```

```python
# backend/src/auth.py

def verify_google_id_token(
    raw_token: str,
    jwks: JwksPayload,
    expected_audience: str,
    now_utc: int,
    valid_issuers: frozenset[str],   # NEW — was a module-level constant
) -> GoogleClaims: ...
```

```python
# backend/src/auth_handler.py  (boundary — reads env, calls pure function)

def _parse_valid_issuers(raw: str) -> frozenset[str]:
    # splits on comma, strips whitespace, returns frozenset
    ...

def handler(event: dict[str, object], context: object) -> dict[str, object]:
    # reads OAUTH_VALID_ISSUERS env var; falls back to Google issuers
    # passes frozenset into verify_google_id_token
    ...
```

```python
# backend/src/dev/server.py  — new /auth/session behaviour in e2e mode

# When OAUTH_MOCK_TOKEN_ENDPOINT env var is set the endpoint performs a real
# code exchange instead of auto-issuing.
# Pure helper (no I/O):
def build_token_request(
    code: str,
    redirect_uri: str,
    client_id: str,
    token_endpoint: str,
) -> urllib.request.Request: ...

# Boundary (I/O):
async def auth_session_e2e(request: Request) -> JSONResponse:
    # reads code from body, exchanges with mock token endpoint,
    # verifies id_token via verify_google_id_token,
    # issues and returns session_token
    ...
```

### Data flow

```
Playwright test
  |
  | page.goto('/')
  v
LoginPage.e2e.svelte (no ?code= yet)
  |
  | user clicks "Login"
  | window.location.assign(mockIssuerUrl + /authorize?
  |   client_id=e2e-client&login_hint=user@example.com&
  |   redirect_uri=http://localhost:5173/&response_type=code&scope=openid email)
  v
oauth2-mock-server /authorize
  |
  | 302 → http://localhost:5173/?code=<opaque_code>
  v
App.svelte (mounts, detects ?code= in location.search)
  |
  | delegates to LoginPage.e2e.svelte which calls exchangeToken(code)
  v
auth_service.ts  POST /auth/session  { credential: code }
  v
dev/server.py  POST /auth/session  (e2e variant — OAUTH_MOCK_TOKEN_ENDPOINT set)
  |
  | POST mock token endpoint { grant_type: authorization_code, code, ... }
  v
oauth2-mock-server /token
  |  returns { id_token: <signed JWT>, access_token, ... }
  v
dev/server.py
  |  verify_google_id_token(id_token, jwks_from_mock, client_id, now, valid_issuers)
  |  sign_session_token(...)
  |  return { session_token }
  v
auth_service.ts  storeSessionToken(session_token)
  v
App.svelte  authenticated = true  →  ChatPage rendered
```

### Boundary map

| Boundary | Side effects | Pure domain called |
|---|---|---|
| `global-setup.ts` | Starts `oauth2-mock-server` process; writes env vars | — |
| `global-teardown.ts` | Stops mock server process | — |
| `dev/server.py POST /auth/session` (e2e) | HTTP to mock token endpoint; HTTP to mock JWKS endpoint | `verify_google_id_token`, `sign_session_token` |
| `auth_handler.py` (prod) | Reads env vars; calls `fetch_jwks` (HTTP) | `verify_google_id_token`, `sign_session_token` |
| `LoginPage.e2e.svelte` | `window.location.assign` (redirect side-effect) | URL construction is pure |
| `auth_service.ts` | `fetch`, `sessionStorage` | `decodeExp` (pure) |

## Implementation plan

### `python_developer`

**1. Make `valid_issuers` an explicit parameter of `verify_google_id_token`.**

In `backend/src/auth.py`, remove the module-level `VALID_ISSUERS` constant and add a
`valid_issuers: frozenset[str]` parameter to `verify_google_id_token`. The function
remains pure. Update the internal issuer check to use this parameter.

Signature after change:
```python
def verify_google_id_token(
    raw_token: str,
    jwks: JwksPayload,
    expected_audience: str,
    now_utc: int,
    valid_issuers: frozenset[str],
) -> GoogleClaims: ...
```

**2. Parse `OAUTH_VALID_ISSUERS` at the handler boundary.**

In `backend/src/auth_handler.py`, read `os.environ.get("OAUTH_VALID_ISSUERS", "")`.
If non-empty, split on commas and strip whitespace to build a `frozenset[str]`.
If empty, fall back to `frozenset(["accounts.google.com", "https://accounts.google.com"])`.
Pass the result as `valid_issuers` to `verify_google_id_token`.

Also read `JWKS_URL` (already present in the handler) — no change needed there; the
mock server's JWKS URL will be injected via that same env var.

**3. Add e2e-mode code exchange to `dev/server.py`.**

When `OAUTH_MOCK_TOKEN_ENDPOINT` env var is set, the `POST /auth/session` route
performs a real authorization-code exchange instead of auto-issuing:

- Read `code` from the JSON request body (field name `credential` — same field the
  production path uses, so `auth_service.ts` needs no change).
- POST to `OAUTH_MOCK_TOKEN_ENDPOINT` with `grant_type=authorization_code`,
  `code=<code>`, `redirect_uri=<OAUTH_REDIRECT_URI env var>`,
  `client_id=<GOOGLE_CLIENT_ID env var>`.
- Extract `id_token` from the response.
- Call `fetch_jwks(JWKS_URL)` (already cached) to get the mock JWKS.
- Call `verify_google_id_token(id_token, jwks, client_id, now_utc, valid_issuers)`
  where `valid_issuers` is read from `OAUTH_VALID_ISSUERS` (same env var, same
  parsing logic — extract a shared `_parse_valid_issuers` helper to avoid duplication).
- Sign and return a session token as usual.

Keep the existing auto-issue path (no `OAUTH_MOCK_TOKEN_ENDPOINT` set) so plain
`development` mode is unaffected.

Update existing unit tests for `verify_google_id_token` to pass `valid_issuers`
explicitly.

### `frontend_developer`

**1. Add `e2e` mode to `vite.config.ts`.**

Extend the alias block to handle `mode === 'e2e'`:

```typescript
alias: mode === 'development' ? [
  { find: /.*\/LoginPage\.svelte$/, replacement: '...LoginPage.dev.svelte' },
  { find: /.*\/auth_service$/,     replacement: '...auth_service.dev.ts' },
] : mode === 'e2e' ? [
  { find: /.*\/LoginPage\.svelte$/, replacement: '...LoginPage.e2e.svelte' },
  // auth_service alias intentionally absent — production service is used
] : [],
```

Add a corresponding npm script in `frontend/package.json`:
```json
"dev:e2e": "vite --mode e2e"
```

**2. Create `frontend/src/lib/LoginPage.e2e.svelte`.**

Props: `{ onauthenticated: () => void }`.

On mount (via `$effect` or `onMount`):
- Check `window.location.search` for `?code=`.
- If present: extract the code, clear it from the URL with `history.replaceState`,
  call `exchangeToken(code)`, then call `onauthenticated()`.
- If absent: render a "Login" button. On click, construct the authorization URL:
  ```
  {VITE_OAUTH_ISSUER_URL}/authorize
    ?response_type=code
    &client_id={VITE_GOOGLE_CLIENT_ID}
    &redirect_uri={encodeURIComponent(window.location.origin + '/')}
    &scope=openid%20email
    &login_hint=e2e@example.com
  ```
  Then call `window.location.assign(url)`.

`VITE_OAUTH_ISSUER_URL` is a new env var injected by `global-setup.ts`.
`VITE_GOOGLE_CLIENT_ID` already exists; in e2e mode it will hold the mock client id.

**3. Update `integration_tests/playwright.config.ts`.**

- Add `globalSetup` and `globalTeardown` pointing to new files.
- Change the `webServer.command` to `npm run dev:e2e` so Vite starts in e2e mode.
- Keep backend on `:8000` (started separately by `scripts/e2e.sh`).

**4. Create `integration_tests/global-setup.ts`.**

- Import `oauth2-mock-server` (add to `integration_tests/package.json` devDependencies).
- Start the server on a fixed port (e.g. 4444).
- Capture the issuer URL (`http://localhost:4444`).
- Write to `process.env`:
  - `VITE_OAUTH_ISSUER_URL=http://localhost:4444`
  - `VITE_GOOGLE_CLIENT_ID=e2e-client`
  - `OAUTH_MOCK_TOKEN_ENDPOINT=http://localhost:4444/token`
  - `OAUTH_VALID_ISSUERS=http://localhost:4444`
  - `JWKS_URL=http://localhost:4444/jwks`
  - `OAUTH_REDIRECT_URI=http://localhost:5173/`
- Store the server instance in a file or global for teardown.

Note: the backend process is started by `scripts/e2e.sh` before Playwright runs.
The env vars set in `global-setup.ts` are available to Playwright and Vite (via
`webServer` inheritance) but the backend process is a separate child process started
by the shell script. The shell script must forward these env vars (or they can be
written to a `.env.e2e` file that `dev/server.py` loads via `python-dotenv`).
Decide the simpler path: have `global-setup.ts` also write a `backend/.env.e2e` file
that `dev/server.py` loads when `APP_MODE=e2e`, or have the shell script export them
before starting the backend. The shell script approach is simpler given that
`global-setup.ts` runs inside Playwright which starts after the backend.

The recommended resolution: move backend startup into Playwright `globalSetup` as well,
so all env vars are available before the backend process forks. `scripts/e2e.sh` becomes
a thin wrapper that just calls `npx playwright test` after `npm install`.

**5. Create `integration_tests/global-teardown.ts`.**

Stop the `oauth2-mock-server` instance and (if backend is now managed here) stop the
backend process.

**6. Update `integration_tests/tests/login.test.ts`.**

Replace the dev-mode button assertion:
```typescript
// OLD
const loginButton = page.getByRole('button', { name: 'Login as dev@local.dev' })
await loginButton.click()

// NEW
const loginButton = page.getByRole('button', { name: 'Login' })
await loginButton.click()
// Playwright follows the redirect automatically in the same page context.
// After redirect back, App.svelte detects ?code= and completes auth.
```

All other test helpers (`loginAndGoToProfile`, `seedReceivedRelation`, etc.) that
reference the dev button text must be updated to use the new button label.

**7. Update `integration_tests/tests/relations.test.ts` and `profile.test.ts`.**

Update `loginAndGoToProfile` helper (defined in `relations.test.ts`) to use the new
login flow consistent with the updated `login.test.ts`.

## Open questions

1. Should the backend be started inside Playwright `globalSetup` (giving full control
   over env vars) or remain in `scripts/e2e.sh` (with env vars written to a temp file
   and loaded by the server)? The design recommends moving it to `globalSetup` for
   simplicity, but the implementer may choose either approach.

2. `oauth2-mock-server` issues tokens with a short default expiry. If test suites are
   slow, the token may expire mid-suite. Confirm whether the mock server expiry is
   configurable and set it to match `SESSION_TTL_SECONDS` (default 900 s).

3. The `login_hint` value used in `LoginPage.e2e.svelte` is hardcoded to
   `e2e@example.com`. If multi-user e2e tests are needed in future, the login page will
   need to accept a hint via a query parameter or test fixture. No action needed now.
