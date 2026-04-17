# 23: Cache auth credentials and refresh silently on expiry

## Problem Statement

On every new browser session (tab close + reopen, browser restart), the user must re-authenticate even if their last session was recent. This happens because `auth_service.ts` stores the session JWT in `sessionStorage`, which is cleared when the browser tab closes. The session TTL is 8 hours, so tokens are valid well beyond a typical work session — they just don't survive browser restarts. Additionally, when a token does expire mid-session, the user is immediately dropped to the login page with no attempt to silently re-acquire credentials.

## Architecture Decision

Two complementary changes address the issue:

**1. Persist the session token in `localStorage` instead of `sessionStorage`.**  
`localStorage` survives tab close and browser restart. On page load, `getSessionToken()` will find the stored token and skip the login screen entirely as long as it hasn't expired. No backend change is needed — the token format and validation are unchanged.

**2. Attempt a Google GSI silent sign-in when the stored token is expired.**  
When `App.svelte` detects a stale (expired) token in `localStorage` rather than a missing one, it should attempt a silent Google re-auth via `google.accounts.id.prompt()` before rendering `LoginPage`. GSI will silently return a fresh Google ID token if the user is still signed into their Google account in the browser; that token is then exchanged for a new session token exactly as in the normal login flow. If silent sign-in is not possible (user signed out of Google, revoked consent, etc.), the normal `LoginPage` is shown.

Additionally, adding `auto_select: true` to `google.accounts.id.initialize` in `LoginPage.svelte` enables GSI one-tap auto-login even on the explicit login screen, further reducing friction.

**What is NOT changing:**
- Backend auth contract (`POST /auth/session`, JWT format, HMAC signing, TTL) — unchanged
- `SESSION_TTL_SECONDS` — already 8 hours, sufficient for typical usage
- Dev/e2e mode (`LoginPage.e2e.svelte`, OAuth redirect flow) — unaffected; no GSI in dev

## Affected Files / Components

- `frontend/src/lib/auth_service.ts` — switch `sessionStorage` → `localStorage`; add `isSessionStale(): boolean` to distinguish expired-but-present from never-stored; add `silentRefresh(onSuccess, onFailure)` using Google GSI `prompt()`
- `frontend/src/App.svelte` — on init, if session is stale call `silentRefresh`; only fall back to `LoginPage` on failure
- `frontend/src/lib/LoginPage.svelte` — add `auto_select: true` to `google.accounts.id.initialize`

## Implementation Tasks

- [ ] `auth_service.ts`: replace all `sessionStorage` calls with `localStorage`; add `isSessionStale(): boolean` (returns true when localStorage has a token whose `expiresAtMs` is in the past)
- [ ] `auth_service.ts`: add `silentRefresh(onSuccess: () => void, onFailure: () => void): void` — loads GSI script if not already loaded, initialises with `client_id` and a one-shot callback that calls `exchangeToken` then `onSuccess`; calls `google.accounts.id.prompt(notification => { if not displayed/skipped → onFailure })` 
- [ ] `App.svelte`: change startup logic — if `getSessionToken()` is non-null → authenticated; else if `isSessionStale()` → call `silentRefresh(set authenticated=true, show login page)`; else → show login page immediately
- [ ] `LoginPage.svelte`: add `auto_select: true` to `google.accounts.id.initialize` config

## Open Questions

- Google GSI `prompt()` requires the GSI script to already be loaded. The silent-refresh path in `App.svelte` must handle the async script-load before calling `prompt()`. Sharing the script-loading logic between `LoginPage.svelte` and the silent-refresh path should be done via a small helper in `auth_service.ts` rather than duplicating it.
- `auto_select: true` will only auto-select when there is exactly one Google account signed in. Users with multiple accounts will still see the one-tap chooser rather than a fully silent sign-in.
