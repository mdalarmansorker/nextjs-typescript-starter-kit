# Changelog

Notable changes to the starter kit. The format follows [Keep a Changelog](https://keepachangelog.com/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Example CRUD module at `/projects` (list with pagination, create and edit forms with zod and API validation errors, delete, 404), with unit and e2e tests and mock API endpoints. See `docs/example-module.md`.
- `parsePage` (`services/api/pagination.ts`): reads paginated lists from Laravel, Django REST Framework and other common shapes into one `Page<T>`. `components/Pagination.tsx` renders previous / next links.
- `responseType: 'text' | 'blob'` on `handleRequest` for text and file downloads. A caller's `Accept` header is no longer overwritten.
- `docs/architecture.md`: how the parts fit together, with diagrams of reads, writes and sessions, where errors end up, and the main design decisions.
- `docs/decisions.md`: a log of the design decisions behind the kit (D-001 to D-010) and how to add or supersede one. `AGENTS.md` tells AI agents to read it before changing an area and not to work around an accepted decision.
- Production builds remove every `console.*` call from app code, including `console.error` (`compiler.removeConsole` in `next.config.ts`). Connect an error tracker in `instrumentation.ts` to see server errors in production. See `docs/project-structure.md#logging`.
- The 404 page (`app/not-found.tsx`) renders `views/not-found/`, with "Go home" and a "Go back" button that falls back to home when there is no history.

- Login page and server action, `httpOnly` session cookie, and route protection in `proxy.ts` (`constants/routes.ts`). An example protected page at `/dashboard`.
- After an expired session, users return to the page they were on once they log in again.
- `parse` option on `handleRequest` to check API responses at runtime; zod is included.
- `timeoutMs` option on API requests, defaulting to 10 seconds (`API_TIMEOUT_MS`).
- `app/global-error.tsx`, `instrumentation.ts` (server error reporting hook), `robots.txt`, `sitemap.xml` and a social preview image.
- Unit and component tests (Vitest, React Testing Library), end-to-end tests (Playwright) with a mock backend, and coverage thresholds.
- Pre-commit hook (husky, lint-staged), `npm audit` in CI, Dependabot.
- Security headers, error and 404 pages.
- `AGENTS.md` with project rules for AI coding agents, plus Next.js's managed docs and upgrade-reminder blocks (written by `next dev`); `CLAUDE.md` imports it.
- `LICENSE` (MIT), `CONTRIBUTING.md`, pull request template, and guides for every area in `docs/`.
- Environment variables are checked when the server starts (`utils/validate-env.ts`, called from `register()` in `instrumentation.ts`); a malformed `API_URL` or key stops the server with a list of problems. A missing `API_URL` only logs a warning, so the UI can be built and deployed before the API exists.
- Logout revokes the token on the API (`AuthService.logout`, `AUTH_LOGOUT`) before deleting the cookies. Set `AUTH_LOGOUT` to `null` if your API has no logout endpoint.
- Token refresh for APIs that issue refresh tokens: the proxy refreshes an expired access token before the page renders (`/api/auth/refresh`), and `handleRequest` refreshes and retries once on a 401. Parallel refreshes with the same refresh token share one API call, so rotating refresh tokens work. `AUTH_REFRESH = null` turns it off.
- Login and refresh responses are read by `TokenResponseSchema` (`services/api/auth-tokens.ts`), which accepts `token`, `access_token`, `accessToken` or `access`, plus an optional refresh token and `expires_in`. The access cookie expires with the token.
- `query` option on `handleRequest` for encoded query parameters.
- `endSessionOn401` option on `handleRequest`, to get the `ApiError` instead of ending the session.
- `ApiError.fieldErrors`: field errors as `{ field: ['message'] }` from the common API formats (Laravel, FastAPI, express-validator, zod, JSON:API).

### Changed

- Dependencies updated to their latest versions, including Next.js 16.5.1, Stylelint 18.2 and `@testing-library/jest-dom` 8. TypeScript stays on 6.0 until `typescript-eslint` supports TypeScript 7; Dependabot skips its major updates until then. The `minimatch` override now requires 11.0.12 or later, which fixes the current `npm audit` advisories.
- Convention: one component per file, and views organised by route (`views/<route>/index.tsx` with `sections/` and view-only `components/`; shared UI in `components/`). `npm run make:module` now creates `views/<name>/index.tsx`. See `AGENTS.md` and `docs/project-structure.md`.
- **Breaking:** the API layer is server-only. `executeServerRequest` is no longer a server action; client components call your own server actions, which call the services.
- **Breaking:** `handleRequest` always throws `ApiError` (with `status`, `message`, `errors`). The third `mode` argument is removed: catch `ApiError` instead of using `'raw'`.
- **Breaking:** `utils/redirect-encryption.ts` is replaced by `utils/redirect-path.ts` (`encodeRedirectPath`, `decodeRedirectPath`), without `crypto-js`.
- **Breaking:** `CookieService.clear()` deletes only the auth cookies (or the names you pass), not every cookie.
- **Breaking:** types live in `types/*.ts` instead of `.d.ts`, so type errors in them are reported.
- ESLint uses `eslint-config-next` (React, accessibility and Core Web Vitals rules); `react-hooks/exhaustive-deps` is on.
- TypeScript checks with `noUncheckedIndexedAccess` and `noFallthroughCasesInSwitch`; `typecheck` generates route types first.
- `/api/auth/clear` accepts POST for logout forms and ignores requests started by other sites.
- `/api/auth/refresh` and `/api/auth/clear` answer client-side navigations with a full page load, so a session that expires during a `<Link>` navigation refreshes or ends properly instead of leaving a blank page.
- `handleRequest` ends a session in a server action by deleting the cookies itself and redirecting to `/login`; redirecting a server action to `/api/auth/clear` left the user on that URL with the cookies in place.
- `TokenResponseSchema` also reads tokens inside a `{ status, data: { … } }` envelope, and `refresh_expires_in`, which sets the refresh cookie's lifetime.
- `AUTH_REFRESH_TOKEN_IN` (`constants/api/auth.api.ts`): send the refresh token in the body (default) or as `Authorization: Bearer`.
- `TokenResponseSchema` ignores `null`, empty or malformed optional fields and accepts `expires_in` as a numeric string, instead of failing the login.
- **Breaking:** `saveSession` takes `{ accessToken, refreshToken?, expiresIn? }` instead of a token string, and `AuthService.login` returns that shape. `LoginResponseSchema` is replaced by `TokenResponseSchema`.
- Logout sends the refresh token in its body so the API can revoke it.
- API error bodies are read by `readApiError` (`services/api/api-errors.ts`), which understands `{ message }`, `{ error }`, `{ detail }` and RFC 9457 problem details, not only `{ message, errors }`.
- Code generators run on Node's built-in TypeScript support, refuse to overwrite files, and generate server-only services.
- Prettier formats every file type; GitHub Actions are pinned to commit SHAs.
- Requires Node.js 22.22.2+, 24.15+ or 26+ (the versions Stylelint 18 supports).

### Fixed

- API slugs can no longer escape `API_URL` (`/../admin`, `@other-host`).
- Post-login redirects only go to paths on this site.
- The unused `revalidate` server action, which let anyone clear any cache tag, is removed.
- `.env.example` no longer sets `NODE_ENV` or uses unsupported `{{VAR}}` syntax.
- The Geist font is applied (it was overridden by Arial); page titles use `NEXT_PUBLIC_APP_NAME`.
- The pluralizer in the generators (`key` → `keys`, not `kies`).

### Removed

- `crypto-js`, `ts-node`, `fs-extra`, `services/app/cache.service.ts`.

## [1.0.3] and earlier

Not recorded.
