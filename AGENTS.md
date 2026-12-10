# AGENTS.md

Instructions for AI coding agents working in this repository. Humans: see [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

This is a Next.js starter kit for apps that talk to a separate REST API (any backend: Laravel, Django, FastAPI, Express, Rails…). Next.js 16 App Router, React 19, TypeScript (strict), Tailwind CSS 4, Redux Toolkit, zod.

## Commands

```bash
npm run dev             # dev server on :3000
npm run lint            # ESLint (lint:fix to fix)
npm run format:check    # Prettier (format to fix)
npm run stylelint       # styles
npm run typecheck       # next typegen + tsc; run after adding or renaming routes
npm run test:run        # Vitest unit and component tests
npm run test:coverage   # same, fails below the coverage thresholds
npm run build           # production build
npm run test:e2e        # Playwright against the production build and a mock API (build first)
```

Run a single test file with `npx vitest run path/to/file.test.ts`.

Before saying a change is done, run lint, format check, typecheck and `test:run`. Run `build` and `test:e2e` when a change touches pages, routing, `proxy.ts`, auth or the API layer.

## Where code goes

| Path             | Holds                                                                     |
| ---------------- | ------------------------------------------------------------------------- |
| `app/`           | Routes only. `page.tsx` stays thin and renders a view                     |
| `views/<route>/` | The UI of a page: `index.tsx`, `sections/`, view-only `components/`       |
| `components/`    | UI shared by several views, grouped by area (`layout/`, `ui/`, `form/`)   |
| `services/api/`  | Server-only API layer: `handleRequest` and one service class per resource |
| `services/app/`  | Cookies (`CookieService`) and the login session                           |
| `constants/`     | Endpoint paths (`constants/api/`), cookie names, protected routes         |
| `lib/`           | Redux store, typed hooks, slices, `cn()`                                  |
| `utils/`         | Framework-free helpers; `*.server.ts` files are server-only               |
| `types/`         | Shared types, re-exported from `types/index.ts`                           |
| `proxy.ts`       | Route protection (Next.js 16 replaced `middleware.ts` with `proxy.ts`)    |
| `docs/`          | One guide per area, `architecture.md` first. Read one before changing it  |

Scaffold a new feature with `npm run make:module <name>` (page, view, service, type, endpoint constant) instead of creating the files by hand.

## Rules

### API layer

- Every backend call goes through `handleRequest` in `services/api/base.service.ts`. Never `fetch` the API directly.
- The API layer imports `server-only`. Read data in Server Components; change data in server actions. Don't use server actions for reads, and never import `services/api` into a client component.
- Pass `parse` with a zod schema so responses are checked at runtime.
- Pass query parameters with the `query` option, not by building the query string.
- Read paginated lists with `parse: parsePage(ItemSchema, { page, perPage })` (`services/api/pagination.ts`); render them with `components/Pagination.tsx`. Files: `responseType: 'blob'`.
- For a new resource, follow the `projects` example module (`docs/example-module.md`): service with zod schemas, reads in the page, writes in server actions that return 4xx errors to a `useActionState` form.
- API error bodies are read by `readApiError` in `services/api/api-errors.ts`; adapt it there, not per call. Forms use `ApiError.fieldErrors` (`{ field: ['message'] }`).
- `handleRequest` throws `ApiError` (`status`, `message`, `errors`, `fieldErrors`). In server actions, catch it and **return** `{ message, fieldErrors }` for 4xx; rethrow or log 5xx. Messages of errors thrown from server actions are hidden in production.
- Encode user input in paths: `` `${PROJECTS}/${encodeURIComponent(id)}` ``.
- `redirect()` and `notFound()` work by throwing. Call them outside `try`, or use `unstable_rethrow`.

### Auth and security

- Add protected sections to `PROTECTED_ROUTES` in `constants/routes.ts`. The proxy only checks that a token cookie exists; the API must still authorize every request.
- Add new environment variables to `.env.example`, `EnvSchema` in `utils/validate-env.ts` and `docs/environment-variables.md`.
- Store tokens with `saveSession({ accessToken, refreshToken?, expiresIn? })`. Token responses are parsed by `TokenResponseSchema` (`services/api/auth-tokens.ts`); token refresh is automatic, see `docs/auth-and-cookies.md`.
- Add auth cookies to `COOKIE_NAMES` in `constants/cookie.ts` so logout deletes them.
- Redirect targets from URLs or forms must pass `isSafeRedirectPath` (`utils/redirect-path.ts`).
- Never expose `API_URL`, tokens or `ENCRYPTION_KEY` to the browser. Only `NEXT_PUBLIC_*` variables reach client code.

### Components and views

- One component per file. A function that renders JSX gets its own file, even a small helper; don't define a second component next to the main one. Exception: a primitive family in the style of shadcn/ui (an `input.tsx` exporting `Input` and its parts, a `dialog.tsx` with `Dialog`, `DialogTrigger`, `DialogContent`) may share one file, because its parts are meant to be composed together.
- Views mirror the routes: `app/blog/page.tsx` renders `views/blog/index.tsx`. Page sections go in `views/<route>/sections/<Name>Section.tsx`; pieces only that view uses go in `views/<route>/components/`. A nested route nests its view: `app/blog/[slug]/page.tsx` renders `views/blog/detail/index.tsx`.
- A component used by more than one view goes in the root `components/` folder, grouped by area (`components/layout/`, `components/ui/`, `components/form/`). Move it there when a second view needs it; never import one view's internals from another view.
- Split a long component when it does several distinct things (a header, a list, a sidebar), not by line count alone. Don't duplicate a component with small differences; share one with a prop.
- Refactors that move or split components keep the rendered markup and behaviour identical.

### Code style

- TypeScript strict with `noUncheckedIndexedAccess`: index access returns `T | undefined`, so handle it.
- Imports use the `@/` alias. Import order is enforced by ESLint (`simple-import-sort`); run `npm run lint:fix` rather than ordering by hand.
- Single quotes, formatted by Prettier. Don't hand-format.
- Components are PascalCase files; a view is `index.tsx` in its route folder; other files are kebab-case or camelCase as in neighboring code.
- Follow the patterns in nearby files before adding new abstractions or dependencies.
- Production builds strip every `console.*` call, including `console.error`. Use `console` for local debugging only; report production errors through `onRequestError` in `instrumentation.ts`.

### Tests

- Unit tests sit next to the code: `thing.ts` → `thing.test.ts` (node), `Thing.tsx` → `Thing.test.tsx` (jsdom).
- Query by role and label (`getByRole`, `getByLabelText`), not by class or test ID.
- Mock the layer below: test a server action by mocking its service, a service by mocking `handleRequest`.
- E2E tests use the mock API in `e2e/mock-api.mjs`; add endpoints there when a flow needs them.
- Don't lower the coverage thresholds in `vitest.config.mts` to make a run pass.

### Decisions

`docs/decisions.md` records why the kit is built the way it is.

- Before changing the API layer, auth, routing, state, tests or project structure, read the decisions for that area.
- Don't work around an accepted decision. If a task needs to go against one, stop and ask the user. If they agree, add a new decision that supersedes the old one, in the same change.
- When a change sets a new direction (a new dependency, pattern or convention), add a decision using the template in that file. Routine features and fixes don't need one.
- Never rewrite an accepted decision; supersede it.

### Documentation

Every change that affects behavior, setup or conventions updates the matching guide in `docs/` in the same change, and adds a line to `CHANGELOG.md` under "Unreleased".

### Git

- Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`.
- A pre-commit hook runs ESLint, Prettier and Stylelint on staged files. Don't bypass it with `--no-verify`.
- Don't commit `.env*` files other than `.env.example`.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
