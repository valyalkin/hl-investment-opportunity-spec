# Contract: hl-invest-frontend routes

**Feature**: `001-platform-foundation` | Served by the Next.js app at `/` on the shared host
`invest.<domain>`. Everything under `/api` goes to `hl-invest-backend` (Traefik, prefix not
stripped). Pattern reused from hl-budget 001 (`../hl-budget-spec/.../contracts/web-routes.md`).

## Pages

| Path | Access | Renders | Metadata | Spec |
|---|---|---|---|---|
| `/` | Public | Landing: "HL Invest", "Finds wonderful companies when they go on sale. Decision support, not financial advice.", **Sign in** (`<a href="/auth/login">`, no prefetch). With a session: **Open the app** → `/home`. With `?signin=failed`: an `aria-live` notice "Sign-in did not complete. You can try again." | `title: "HL Invest"`, indexable, in `sitemap.ts` | FR-005, FR-013, US1-AS1, edge "signed-in user opens landing" |
| `/home` | Protected | Protected layout (nav: **Home**, **Data status**; **Sign out**). Greeting with name, email, avatar and "Base currency: USD" from `PUT /api/v1/users/me`; skeleton while loading; error boundary | `title: "Home · HL Invest"`, `robots: { index: false, follow: false }` | FR-009, FR-018, US1-AS3, US5-AS4/5 |
| `/data-status` | Protected | Protected layout. Per job (from `GET /api/v1/jobs`): name; status badge (`Succeeded`, `Failed`, `Running`, `Timed out`); a **Stale** badge when `stale`; latest run start, finish, duration, counts; "Last successful run"; failure reason when failed. "No runs yet" when `latestRun` is null. Below: "Recent runs" table from `GET /api/v1/jobs/{id}/runs?size=20` (the job's `id`), newest first. Times via `<LocalTime>` (browser time zone, zone labelled, research R-019) | `title: "Data status · HL Invest"`, `robots: noindex` | FR-027–FR-029, US3 |
| any unknown path | Public | Not-found page with a link to `/` | `title: "Not found · HL Invest"`, `robots: noindex` | US5-AS6 |

`robots.ts` disallows `/home`, `/data-status` and `/auth/`; `sitemap.ts` lists only `/` (FR-008).

No page in this feature ranks or values securities, so the "not financial advice" banner is not
required yet (Constitution II); the landing description states it.

### Data status: display rules

| State (from the API) | Shown |
|---|---|
| `latestRun == null`, `stale == false` | "No runs yet" (neutral) |
| `latestRun == null`, `stale == true` | "No runs yet" + **Stale** |
| `latestRun.status == RUNNING` | **Running** since `<startedAt>`; no finish, no duration |
| `latestRun.status == SUCCEEDED`, `stale == false` | **Succeeded**; finish time, duration, counts |
| `latestRun.status in (FAILED, TIMED_OUT)` | **Failed** / **Timed out** + `failureReason` (always "Timed out" for `TIMED_OUT`, set by the backend); "Last successful run" still shown |
| `stale == true` | **Stale** badge, never a healthy colour, with "No successful run in the last 48 hours" (from `staleAfter`) |

Badges carry text, not only colour (jsx-a11y). Counts render as numbers; zeros are real zeros
here because the heartbeat fetches nothing.

## SDK-served routes (mounted by `proxy.ts`)

| Path | Behaviour |
|---|---|
| `/auth/login?returnTo=<relative path>` | Universal Login with `audience` + `openid profile email offline_access` |
| `/auth/callback` | `onCallback`: error → `/?signin=failed`; success → `returnTo` if a same-origin relative path, else `/home` |
| `/auth/logout` | Clears the cookie, ends the Auth0 session, returns to `/` |

`/auth/profile` and `/auth/access-token` are disabled (FR-014).

## Operational routes (route handlers, excluded from the proxy matcher)

| Path | Response |
|---|---|
| `GET /healthz` | `200 {"status":"UP"}`, no dependency checks |
| `GET /readyz` | `200 {"status":"UP"}`; does not call the backend (research R-008) |

## Gating rules (`proxy.ts`)

- `PROTECTED_PREFIXES = ['/home', '/data-status']`. Without a session → `302
  /auth/login?returnTo=<path+query>`, no page content.
- Pass-throughs return the SDK's response so the rolling session cookie is refreshed.
- Protected responses carry `Cache-Control: private, no-cache, no-store` (US4-AS4).
- Matcher excludes `_next/static`, `_next/image`, `favicon.ico`, `robots.txt`, `sitemap.xml`,
  `healthz`, `readyz`.

## Backend calls made by the web app (server-side only, `app/lib/data.ts`)

| Function | Request | 2xx | 401 | other / timeout |
|---|---|---|---|---|
| `ensureMyProfile()` | `PUT /api/v1/users/me` | Render profile (200 = 201) | Redirect `/auth/login?returnTo=/home` | Throw → `app/(protected)/home/error.tsx` |
| `fetchJobStatuses()` | `GET /api/v1/jobs?size=50` | Render job panels | Redirect `/auth/login?returnTo=/data-status` | Throw → `app/(protected)/data-status/error.tsx` |
| `fetchJobRuns(jobId)` | `GET /api/v1/jobs/{jobId}/runs?size=20` | Render history | Same as above | Same as above |

All calls send `Authorization: Bearer <access token>` from `auth0.getAccessToken()`, never reach
the browser, are uncached (per-user, `no-store`) and use `AbortSignal.timeout(API_TIMEOUT_MS)`.
Types come from `app/lib/api-schema.d.ts`, generated by `pnpm generate:api` from
`contracts/api.yaml` copied from `hl-invest-backend`. Never hand-written.

## Security headers (all responses)

`Content-Security-Policy` (self; `img-src` self + `https:` + `data:` for avatars),
`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
`X-Frame-Options: DENY`, `Strict-Transport-Security`.
