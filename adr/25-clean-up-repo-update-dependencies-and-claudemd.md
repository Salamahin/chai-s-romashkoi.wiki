# 25: Clean up repo, update dependencies and CLAUDE.md

## Problem Statement
The repository has accumulated stale scripts, orphaned frontend components, zombie git worktrees, and a significantly out-of-date CLAUDE.md. The entire `log` module (backend + frontend) is undocumented, vite alias docs are wrong, and the infrastructure section is empty. These gaps slow onboarding and cause AI-assisted workflows to operate on incorrect assumptions about project structure.

## Architecture Decision
This is a housekeeping issue — no new features or data-flow changes. Work is divided into three tracks: (1) delete dead files, (2) update Python/JS dependencies, (3) rewrite the CLAUDE.md File Map to match reality. No infrastructure changes required.

## Affected Files / Components

**Files to delete:**
- `scripts/migrate_docs_to_wiki.sh` — one-time migration script, docs/ no longer exists
- `frontend/src/lib/AppPage.svelte` — orphaned, not imported anywhere
- `frontend/src/lib/HomePage.svelte` — orphaned, not imported anywhere
- `.claude/worktrees/agent-*` (8 dirs) — zombie git worktrees from past feature work

**Files to update:**
- `CLAUDE.md` — multiple sections incorrect or missing (see tasks)
- `backend/pyproject.toml` — bump dependencies to latest stable
- `frontend/package.json` — bump dependencies to latest stable

## Implementation Tasks

- [ ] Delete `scripts/migrate_docs_to_wiki.sh`
- [ ] Delete `frontend/src/lib/AppPage.svelte` and `frontend/src/lib/HomePage.svelte`
- [ ] Remove zombie worktrees: `git worktree remove .claude/worktrees/agent-*` for each
- [ ] Bump Python deps in `backend/pyproject.toml` to latest stable (`uv run pip list --outdated`)
- [ ] Bump JS/TS deps in `frontend/package.json` to latest stable (`npm outdated`)
- [ ] Fix CLAUDE.md `vite.config.ts` entry: alias is `LoginPage.svelte → LoginPage.e2e.svelte`; there is no `auth_service` alias
- [ ] Add log module to CLAUDE.md Backend section: `src/log/handler.py`, `src/log/domain.py`, `src/log/repository.py`
- [ ] Add missing frontend components to CLAUDE.md: `ChatPage.svelte`, `ChatMessageList.svelte`, `ChatMessageRow.svelte`, `ProfileEditor.svelte`, `ProfileEntryRow.svelte`, `TagCombobox.svelte`, `log_service.ts`, `profile_service.ts`, `chat_types.ts`
- [ ] Add `tests/log.test.ts` to CLAUDE.md Integration Tests section
- [ ] Expand CLAUDE.md `src/dev/server.py` description to include `/log` endpoints and `/test/clear-*` helpers
- [ ] Fill in CLAUDE.md Infrastructure section with module structure (lambda module, frontend module, DynamoDB table+GSIs, CloudFront 6 origins, custom domain)
- [ ] Add `build_lambdas.sh` to CLAUDE.md Scripts section

## Open Questions
- Are there any callers of `AppPage.svelte` or `HomePage.svelte` outside the `src/` tree (e.g. tests or external tooling) that weren't caught by the import scan?
- Should zombie worktrees be pruned via `git worktree prune` (removes dangling refs) or `git worktree remove` (requires the dirs to still exist)?
