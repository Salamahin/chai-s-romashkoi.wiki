# Issue #19: fix-auth-redirect-403

## Problem

After a successful Google OAuth login, the app fails to redirect to the home page and instead shows a highlighted 403 error code. Additionally, the existing Playwright e2e test suite cannot complete the OAuth code-exchange flow because the backend URL is not wired into the Vite e2e dev server.

## Root Cause

**Bug 1 — Missing Lambda resource-based policies (production 403)**

`deploy/modules/lambda/main.tf` creates `aws_lambda_permission` resources for `relations_handler` and `log_handler`, but NOT for `auth_handler`, `app_handler`, or `profile_handler`. AWS Lambda Function URLs with `authorization_type = "NONE"` still require an explicit resource-based policy (via `aws_lambda_permission`) to allow unauthenticated public invocations. Without it, Lambda rejects every request with 403 Forbidden. CloudFront forwards this 403 to the browser, which surfaces as "Token exchange failed: 403" on the login page.

Affected resources: `aws_lambda_function_url.auth_handler`, `aws_lambda_function_url.app_handler`, `aws_lambda_function_url.profile_handler`.

**Bug 2 — `VITE_API_URL` not injected into the e2e Vite dev server**

`integration_tests/playwright.config.ts` starts Vite via `npm run dev:e2e` but does not pass `VITE_API_URL=http://localhost:8000` in `webServer.env`. As a result:
- `auth_service.ts` builds `${undefined}/auth/session` → network error on token exchange
- `home_service.ts` falls back to `/` → Vite returns HTML instead of JSON, causing a JSON parse error

The mock OAuth server (started in `global-setup.ts`) and the backend dev server work correctly once the frontend can reach them.

## Proposed Solution

1. **Infra**: Add `aws_lambda_permission` (statement `FunctionURLAllowPublicAccess`) for `auth_handler`, `app_handler`, and `profile_handler` in `deploy/modules/lambda/main.tf`, matching the pattern already used for `relations_handler` and `log_handler`.

2. **E2E config**: Add `VITE_API_URL: 'http://localhost:8000'` to the `webServer.env` block in `integration_tests/playwright.config.ts` and to the `env` map in `integration_tests/global-setup.ts`.

3. **Error UX**: Replace the raw `Token exchange failed: ${res.status}` error in `auth_service.ts::exchangeToken` with a user-friendly message so HTTP status codes are never shown verbatim in the UI.

4. **E2E test**: Update `integration_tests/tests/login.test.ts` to reflect the real OAuth redirect flow (click Login → OAuth redirect → code callback → home page visible).

## Out of Scope

- Fixing dev mode (`npm run dev`) — the `vite.config.ts` alias currently applies to all non-production modes; restoring `LoginPage.dev.svelte` + `auth_service.dev.ts` is a separate quality-of-life issue.
- Any UI redesign of the login page.
- Changes to the DynamoDB schema or other Lambda handlers.

---

## Tasks

### Task 1 — Add missing Lambda resource-based policies
**Agent:** infrastructure_engineer  
**Depends on:** none  
**Goal:** Allow unauthenticated public invocation of the auth, app, and profile Lambda Function URLs by adding the resource-based policy each one is missing.  
**Done when:**
- [ ] `deploy/modules/lambda/main.tf` contains `aws_lambda_permission` resources named `auth_handler_url_invoker`, `app_handler_url_invoker`, and `profile_handler_url_invoker`, each with `action = "lambda:InvokeFunctionUrl"`, `principal = "*"`, and `function_url_auth_type = "NONE"`, following the exact pattern of the existing `relations_handler_url_invoker` and `log_handler_url_invoker` resources.
- [ ] `terraform validate` reports no errors.
- [ ] `terraform plan` shows only additions (the three new permissions) with no unexpected changes.

### Task 2 — Inject VITE_API_URL into the e2e Vite dev server
**Agent:** frontend_developer  
**Depends on:** none  
**Goal:** Ensure `auth_service.ts` and `home_service.ts` can reach the backend at `http://localhost:8000` during e2e test runs.  
**Done when:**
- [ ] `integration_tests/playwright.config.ts` `webServer.env` includes `VITE_API_URL: 'http://localhost:8000'`.
- [ ] `integration_tests/global-setup.ts` `env` map includes `VITE_API_URL: 'http://localhost:8000'`.
- [ ] `npx svelte-check` reports no new type errors.

### Task 3 — Show user-friendly error on auth failure
**Agent:** frontend_developer  
**Depends on:** none  
**Goal:** Replace the raw `Token exchange failed: ${res.status}` error in `auth_service.ts` with a message that does not expose HTTP status codes to end users.  
**Done when:**
- [ ] `frontend/src/lib/auth_service.ts::exchangeToken` throws a generic, user-readable message (e.g. `"Sign-in failed. Please try again."`) on any non-OK response, regardless of status code.
- [ ] `npx svelte-check` reports no new type errors.

### Task 4 — Update e2e login test to cover OAuth redirect flow
**Agent:** frontend_developer  
**Depends on:** Task 2  
**Goal:** Confirm that the Playwright login test correctly exercises the full OAuth redirect flow (Login button → mock OAuth server → code callback → home page).  
**Done when:**
- [ ] `integration_tests/tests/login.test.ts` test name and assertions accurately describe the OAuth redirect flow (not the old "dev login" description).
- [ ] The test clicks "Login", allows Playwright to follow the redirect to the mock OAuth server and back, then asserts the "Profile" button is visible.
- [ ] `npx playwright test tests/login.test.ts` (with backend and mock server running via globalSetup) passes without error.
