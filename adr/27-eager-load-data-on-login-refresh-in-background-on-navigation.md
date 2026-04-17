# 27: Eager-load data on login, refresh in background on navigation

## Problem Statement
Every page (ChatPage, ProfilePage, RelationsPanel) fetches its own data independently on mount. Users see loading spinners on every navigation and stale data when returning to a previously visited page. The fix is to prefetch all data immediately after login and serve it from a shared cache, while triggering silent background refreshes on page visits to stay current.

## Architecture Decision
Introduce a single module-level cache (`app_cache.ts`) using Svelte 5 `$state` at module scope. After login, `App.svelte` calls `prefetch(token)` which fires all API calls in parallel before transitioning to the authenticated view. Pages read the already-populated cache on mount (no spinner) and schedule a background `refresh(token)` call. If a background refresh fails, the cached data is preserved and no error is shown. The cache is cleared on logout.

### Components

- **`app_cache.ts`** (new) — module-level `$state` holding `LogWindow`, `ProfileSnapshot`, `RelationsSnapshot`, `HomeData`, and a `ready` flag. Exports `prefetch(token)`, per-domain `refresh*(token)` functions, and `clearCache()`.
- **`App.svelte`** — calls `prefetch(token)` after `exchangeToken` succeeds (before setting `authState = 'authenticated'`); calls `clearCache()` on `onclearauth`.
- **`ChatPage.svelte`** — reads `cache.log` and `cache.homeData` on mount instead of fetching; triggers `refreshLog(token)` in background after render.
- **`ProfilePage.svelte`** — reads `cache.profile` and `cache.knownTags` on mount; triggers `refreshProfile(token)` in background.
- **`RelationsPanel.svelte`** — reads `cache.relations` and `cache.knownLabels` on mount; triggers `refreshRelations(token)` in background.

### Data flow

```
Login success
  └─► prefetch(token) [parallel, Promise.allSettled]
        ├─ listEntries(token, thisWeek)   → cache.log
        ├─ getHomeData(token)             → cache.homeData
        ├─ getProfile(token)              → cache.profile
        ├─ getKnownTags(token)            → cache.knownTags
        ├─ listRelations(token)           → cache.relations
        └─ getKnownLabels(token)          → cache.knownLabels
  └─► authState = 'authenticated'  (cache.ready = true)

Page navigation
  └─► component reads cache instantly (no spinner)
  └─► background refresh fires
        └─► on success: update cache → component re-renders silently
        └─► on failure: cache unchanged, no error shown to user
```

### Key design choices
- **Module-level `$state`**: Svelte 5 reactive state at module scope is the idiomatic way to share state across components without a store library. Components that read cache fields will reactively update when the background refresh writes new data.
- **`prefetch` blocks login transition**: The authenticated view is only shown after `prefetch` completes (or partially completes via `Promise.allSettled`). This eliminates the cold-start spinner.
- **Background refresh is fire-and-forget**: Wrapped in a try/catch with no rethrow; failures are silently swallowed to avoid disrupting the user.
- **Cache is week-scoped for log**: `cache.log` holds only the current week window (matching the existing default view). Older-week fetches (scroll-up pagination) continue to hit the API directly as they do today.

## Affected Files / Components

- `frontend/src/lib/app_cache.ts` — new file
- `frontend/src/App.svelte` — call `prefetch` after login, `clearCache` on logout
- `frontend/src/lib/ChatPage.svelte` — consume cache, trigger background refresh
- `frontend/src/lib/ProfilePage.svelte` — consume cache, trigger background refresh
- `frontend/src/lib/RelationsPanel.svelte` — consume cache, trigger background refresh

## Implementation Tasks

- [ ] Create `frontend/src/lib/app_cache.ts` with module-level `$state`, `prefetch()`, `refreshLog()`, `refreshProfile()`, `refreshRelations()`, and `clearCache()`
- [ ] Update `App.svelte` — await `prefetch(token)` (with `Promise.allSettled`) before setting `authState = 'authenticated'`; call `clearCache()` inside the `onclearauth` handler
- [ ] Update `ChatPage.svelte` — seed `messages` and `pendingCount` from cache on mount; replace initial fetch with background `refreshLog(token)` call; keep scroll-up pagination unchanged
- [ ] Update `ProfilePage.svelte` — seed `entries` and `knownTags` from cache on mount; trigger `refreshProfile(token)` in background; remove loading spinner path when cache is populated
- [ ] Update `RelationsPanel.svelte` — seed `snapshot` and `knownLabels` from cache on mount; trigger `refreshRelations(token)` in background after each mutation instead of full `loadData()` reload
- [ ] Update e2e tests if any assertions depend on loading spinners being visible on initial page load

## Open Questions
- Should a failed `prefetch` (e.g. network down at login) block the transition to the authenticated view, or proceed with empty cache? Current proposal: `Promise.allSettled` so partial failures still show available data.
- The log cache is week-scoped. If the user leaves the app open past midnight on a Sunday, the cached week window will be stale on next navigation. Background refresh on navigation should cover this, but worth confirming.
