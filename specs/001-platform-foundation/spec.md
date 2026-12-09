# Feature Specification: Platform Foundation

**Feature Branch**: `001-platform-foundation`

**Created**: 2026-12-06

**Status**: Implemented (deployed 2026-12-09)

**Input**: User description: "I would like to follow the roadmap described in docs. This spec is to create all skeleton services and wire everything together."

**Source documents**: [docs/roadmap.md](../../docs/roadmap.md) (row 001), [docs/architecture.md](../../docs/architecture.md)
(§1 Services, §2 Data ownership, §6 Currencies, §7 Scheduling, §9 Open questions),
[docs/approach.md](../../docs/approach.md) (cost table: scheduled worker on the homelab).
This spec follows them without departures.

**Roadmap goal (001)**: "Sign in; the frontend, backend and worker skeleton are deployed to the
homelab; a no-op worker job runs on schedule and its last run shows on a status page."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sign in and see my own profile (Priority: P1)

A visitor opens the app and sees a public landing page with the app name, a one-line description
("Finds wonderful companies when they go on sale. Decision support, not financial advice.") and a
"Sign in" button. They sign in on the identity provider's hosted login page and land on the home
page (a dashboard placeholder). The home page greets them by name and shows their email, avatar
and base currency. These details come from the app's own server, which recognises who they are,
not only from the login session. The first time this happens, the server creates a user record
for them; later visits update it and never create a second one.

**Why this priority**: It proves sign-in, a protected area, and user-specific data from the
server all work together. Every later feature (watchlists, journal, base-currency display)
depends on this user record.

**Independent Test**: Start signed out, click "Sign in", complete login, and check that the home
page shows the correct name, email, avatar and base currency. Sign in again as the same person
and confirm there is still exactly one user record, with its last-seen time updated.

**Acceptance Scenarios**:

1. **Given** a visitor who is not signed in, **When** they open the app's root address, **Then**
   they see the landing page with the app name, the one-line description and a "Sign in" button,
   and no user or market data.
2. **Given** a visitor on the landing page, **When** they click "Sign in" and complete login,
   **Then** they arrive at the home page.
3. **Given** a signed-in user on the home page, **When** the page loads, **Then** it shows a
   greeting with their name, their email, their avatar and their base currency, as returned by
   the server.
4. **Given** a person who has never used the app, **When** they first reach the server signed in,
   **Then** a user record is created for them, linked to their identity-provider account, with
   name, email, base currency (default USD), first-seen time and last-seen time.
5. **Given** a person who already has a user record, **When** they sign in again, **Then** their
   last-seen time is updated and no second record is created.
6. **Given** a user without an avatar at the identity provider, **When** the home page loads,
   **Then** a neutral placeholder (for example their initials) is shown instead of a broken image.

---

### User Story 2 - Protected pages and data require sign-in (Priority: P1)

Someone who is not signed in opens a protected page directly, for example from a bookmark. They
are sent to sign in and, once signed in, return to the page they asked for. The server refuses
to return any data, user-owned or system data, to a request without valid credentials.

**Why this priority**: The app will hold personal investment intentions and paid-data results.
A protected area reachable without signing in is a defect, however well everything else works.

**Independent Test**: While signed out, open the home page and the data status page directly and
confirm you are sent to sign in and then back to the page you asked for. Call each server
operation with no credentials and with invalid credentials and confirm all are refused as
unauthenticated.

**Acceptance Scenarios**:

1. **Given** a visitor who is not signed in, **When** they open a protected page, **Then** they
   are sent to sign in and see none of that page's content.
2. **Given** that visitor completes sign-in, **When** login succeeds, **Then** they land on the
   protected page they originally asked for, not the default home page.
3. **Given** a request to any server operation other than the health checks, with missing,
   malformed, expired or wrongly issued credentials, **When** it is processed, **Then** it is
   refused as unauthenticated and no data is returned or created.
4. **Given** a return address after sign-in that points outside the app, **When** sign-in
   completes, **Then** the user is sent to the home page instead (no open redirect).

---

### User Story 3 - See that the scheduled worker ran (Priority: P1)

A signed-in user opens the "Data status" page from the navigation. It shows the background data
job (in this feature a single no-op "heartbeat" job that fetches nothing) with: when its last run
started and finished, how long it took, whether it succeeded or failed, its counts (records
fetched, rejected, written, all zero for the heartbeat), and when it last succeeded. A list of
recent runs is shown beneath it. If the job has not succeeded within its expected window, the
page flags it as stale. The worker runs on a schedule with no human action, and the server learns
about each run only through what the worker recorded.

**Why this priority**: This is the third leg of the foundation. It proves the worker can be
built, deployed, scheduled, reach the shared database and report its outcome, and that the
server and web app can show it. Every data feature (002 onwards) reuses this path and this page.

**Independent Test**: Deploy, wait for one scheduled run (or have the operator trigger one), and
confirm the Data status page shows a new successful run with its times and zero counts. Make the
job fail on purpose and confirm the failed run appears with its failure reason, while "last
successful run" still shows the previous success.

**Acceptance Scenarios**:

1. **Given** the worker is deployed, **When** its scheduled time arrives, **Then** the heartbeat
   job runs without any human action and records a run with start time, finish time, outcome,
   counts and the worker's version.
2. **Given** at least one recorded run, **When** a signed-in user opens the Data status page,
   **Then** they see, for each job, the latest run's start time, finish time, duration, outcome
   and counts, plus the time of the last successful run, with times shown in the user's local
   time zone and labelled.
3. **Given** a run that failed, **When** the Data status page loads, **Then** that run is shown
   as failed with a short, non-technical failure reason, and "last successful run" still shows
   the earlier success.
4. **Given** the job has not succeeded for longer than its staleness threshold, **When** the page
   loads, **Then** the job is clearly flagged as stale, never shown as healthy.
5. **Given** no run has ever been recorded, **When** the page loads, **Then** it shows a clear
   "no runs yet" state rather than an error, blanks or zeros that look like real results.
6. **Given** a run is still in progress, **When** the page loads, **Then** it is shown as
   running, with its start time and no finish time.
7. **Given** many recorded runs, **When** the page loads, **Then** it lists the most recent 20
   runs, newest first.

---

### User Story 4 - Sign out (Priority: P2)

A signed-in user chooses "Sign out". Their session ends in both the app and the identity
provider, and they return to the landing page. Afterwards, opening a protected page requires
signing in again, and the identity provider asks for credentials again rather than silently
signing them back in.

**Why this priority**: Needed for a shared or borrowed device and for trust, but the core proof
(P1 stories) works without it.

**Independent Test**: Sign in, sign out, confirm you are on the landing page, then open a
protected page and confirm you are asked to sign in and must enter credentials again.

**Acceptance Scenarios**:

1. **Given** a signed-in user, **When** they choose "Sign out", **Then** they arrive at the
   landing page and no longer appear signed in.
2. **Given** a user who has just signed out, **When** they open a protected page, **Then** they
   are sent to sign in.
3. **Given** a user who has just signed out, **When** they start sign-in again, **Then** the
   identity provider asks for their credentials instead of signing them in silently.
4. **Given** a user who has just signed out, **When** they use the browser's back button,
   **Then** no protected content that would need a session is shown.

---

### User Story 5 - Failures are handled gracefully (Priority: P2)

Things go wrong in predictable ways: a user cancels or fails sign-in, their session expires, the
server rejects their credentials, the server is down, or they open an address that does not
exist. In each case they see a clear, friendly message or are sent to sign in, never a crash, a
raw error or broken data.

**Why this priority**: These paths add no capability, but without them the skeleton looks broken
the first time something fails, and later features reuse the same patterns.

**Independent Test**: Cancel the login page and check the landing-page message. Let a session
expire, or make the server reject credentials, and check that you are sent to sign in. Stop the
server and load the home page and the Data status page to check the "something went wrong"
state. Open a made-up address to check the not-found page.

**Acceptance Scenarios**:

1. **Given** a visitor on the hosted login page, **When** they cancel or sign-in fails, **Then**
   they return to the landing page with a clear message that sign-in did not complete and they
   can try again.
2. **Given** a user whose session has expired, **When** they open or reload a protected page,
   **Then** they are sent to sign in and afterwards return to that page.
3. **Given** a signed-in user whose credentials the server rejects, **When** a protected page
   loads, **Then** they are sent to sign in instead of seeing an error or partial data.
4. **Given** a signed-in user while the server is unavailable or returns an unexpected error,
   **When** the home page or Data status page loads, **Then** it shows a clear "something went
   wrong" message with a "Try again" action and no technical details.
5. **Given** that "something went wrong" state, **When** the server is available again and the
   user chooses "Try again", **Then** the page loads normally.
6. **Given** anyone, signed in or not, **When** they open an address that does not exist,
   **Then** they see a not-found page with a link back to the start.

---

### User Story 6 - Operator deploys all three services and sees them healthy (Priority: P2)

The operator, who runs the homelab, releases a new version of any service. The web app, the
server and the worker all roll out through the normal release pipeline with no manual steps. The
web app and server become reachable at the app's hostname over HTTPS and report healthy; the
worker is installed as a scheduled job. The server reports not ready while the database is
unreachable. The operator can also trigger a worker run on demand through the platform's standard
tooling, and two runs of the same job never overlap.

**Why this priority**: The constitution requires every service to meet the homelab contract from
day one, and "deployed" is part of this feature's definition of done. It ranks below the user
journeys because it can be checked against the same build.

**Independent Test**: Release a version of each service through the pipeline and, with no manual
intervention, confirm all three show healthy in the platform and the app loads over HTTPS at its
hostname. Make the database unreachable and confirm the server reports not ready while still
alive, and that a worker run fails with a non-zero exit. Restore the database and confirm both
recover. Trigger a worker run while one is already running and confirm the second does not start.

**Acceptance Scenarios**:

1. **Given** a new release of any service, **When** it goes through the normal release pipeline,
   **Then** it is deployed and reports healthy with no manual steps.
2. **Given** deployed services, **When** someone opens the app's hostname over HTTPS, **Then** the
   landing page loads with a certificate trusted on the private network. Plain HTTP is redirected
   to HTTPS or refused.
3. **Given** the web app or server is running, **When** its liveness check is called, **Then** it
   reports alive without checking dependencies.
4. **Given** the database is unreachable, **When** the server's readiness check is called,
   **Then** it reports not ready, and reports ready again within one check interval after the
   database comes back.
5. **Given** the database is unreachable when a worker run starts, **When** the run cannot
   proceed, **Then** the worker exits with a failure status that the platform shows as a failed
   job, and the Data status page later shows the job as stale rather than healthy.
6. **Given** a worker run is in progress, **When** the next scheduled time arrives or the operator
   triggers another run, **Then** the second run does not start while the first is running.
7. **Given** a running service or worker run, **When** it is asked to stop, **Then** it finishes
   or abandons in-flight work cleanly and exits within 30 seconds; an abandoned worker run is
   recorded as failed, not left as "running" forever.

---

### User Story 7 - Developer runs everything locally (Priority: P3)

A developer clones the three service repositories and, following documented steps, runs the web
app, the server, the worker and a database on their own machine. Example configuration lists
every setting each service needs, with placeholder values and no real secrets.

**Why this priority**: Important for working on later features, but it delivers no value to end
users and can be finished after the deployed path works.

**Independent Test**: On a clean machine with the documented prerequisites, follow the documented
steps with your own development identity-provider settings, sign in locally, run the worker once,
and confirm the run appears on the local Data status page.

**Acceptance Scenarios**:

1. **Given** a developer with the documented prerequisites, **When** they follow the local setup
   steps, **Then** the web app, server and database start, sign-in works end to end, and a manual
   worker run appears on the Data status page.
2. **Given** the repositories, **When** anyone inspects the example configuration and committed
   files, **Then** every required setting is listed and described, and none holds a real secret.
3. **Given** a required setting is missing, **When** any service or the worker starts, **Then**
   it fails fast with a message naming the missing setting.

---

### Edge Cases

- **Same person, two browsers or tabs at once**: two first-time requests arriving together still
  produce exactly one user record.
- **Name or email changes at the identity provider**: on the next visit the stored name and email
  are updated. The record stays linked to the same identity, never to an email address.
- **Missing profile fields**: no name or no avatar from the identity provider. The greeting falls
  back to the email address, and the avatar to a placeholder.
- **Same email, different sign-in method**: treated as separate identities unless the identity
  provider links them (see Assumptions).
- **Session expires mid-visit**: the next navigation or data load sends the user to sign in,
  never to a broken page.
- **Server slow but up**: pages show a loading state and, after a reasonable timeout, the
  "something went wrong" state rather than waiting forever.
- **Signed-in user opens the landing page**: they are offered a way into the app (or sent to the
  home page) rather than asked to sign in again.
- **Worker crashes or is killed mid-run**: the run never stays "running" indefinitely. A run left
  unfinished for longer than its maximum allowed duration is shown as failed (timed out).
- **Worker has never run since deploy**: the Data status page shows "no runs yet", and the job is
  flagged stale once its staleness threshold has passed since the job was first deployed.
- **Clock or time-zone differences**: times are recorded in UTC and shown in the viewer's local
  time zone with the zone labelled, so a run near midnight is not shown on the wrong day
  ambiguously.
- **Worker run recorded twice** (e.g. a retry after a transient failure): each attempt is its own
  run entry; retries never overwrite or merge earlier entries.
- **Someone tries to create an account**: self sign-up is disabled, so the login page offers no
  sign-up path and no user record is created.
- **Opened from outside the private network without VPN**: the app is not reachable at all. This
  is expected, not an error the app handles.

## Requirements *(mandatory)*

### Functional Requirements

**Services and wiring**

- **FR-001**: The system MUST consist of three separately deployable services, each in its own
  repository: a web app (user interface only), a server (the API, user data and the database
  structure) and a worker (scheduled data jobs, no user-facing interface), sharing one database,
  as described in docs/architecture.md §1.
- **FR-002**: The web app MUST get all data from the server, calling it from the web app's own
  server side with the signed-in user's credentials. It MUST NOT read the database or call data
  providers directly.
- **FR-003**: The worker MUST communicate its results only through the shared database. It MUST
  NOT offer any interface to users and MUST NOT write user-owned data.
- **FR-004**: The structure of the shared database MUST be defined and changed only by the
  server's versioned migrations. The worker MUST NOT create or alter database structure; the
  table it writes job runs to is created by the server's migrations.

**Public and protected areas**

- **FR-005**: The system MUST show a public landing page, without sign-in, containing the app
  name, a one-line description and a "Sign in" action.
- **FR-006**: Every page other than the landing page, the not-found page and sign-in/sign-out
  handling MUST be protected. Opening one without a valid session MUST send the visitor to sign in
  and MUST NOT reveal any of its content.
- **FR-007**: After sign-in, the system MUST return the user to the protected page they asked
  for, or to the home page if there was none. Return addresses MUST be limited to the app's own
  pages.
- **FR-008**: Protected pages MUST be excluded from search-engine indexing.
- **FR-009**: Every protected page MUST offer navigation to the home page and the Data status
  page, and a "Sign out" action.

**Sign-in, session and sign-out**

- **FR-010**: Users MUST sign in through the identity provider's hosted login page (Auth0). The
  app MUST NOT collect or store passwords.
- **FR-011**: The hosted login page MUST offer email/password and Google sign-in, with self
  sign-up disabled; accounts are created in advance in the identity provider.
- **FR-012**: The system MUST accept any person who signs in successfully; there is no app-side
  allow-list in this feature. Access is limited by pre-created accounts (FR-011) and private-
  network reachability (FR-030). This MUST be revisited before any public exposure.
- **FR-013**: If sign-in is cancelled or fails, the system MUST return the user to the landing
  page with a clear, non-technical message.
- **FR-014**: The session MUST be kept so that the user's credentials for the server are never
  readable by scripts running in the browser.
- **FR-015**: A session MUST expire after 7 days of inactivity and, regardless of activity, 30
  days after sign-in.
- **FR-016**: "Sign out" MUST end the session in both the app and the identity provider and
  return the user to the landing page.
- **FR-017**: When a session has expired or the server rejects the user's credentials, the system
  MUST send the user to sign in (keeping the current page as the return address) instead of
  showing an error or partial data.

**Profile and user record**

- **FR-018**: The home page MUST show a greeting with the user's name, email, avatar and base
  currency, using data returned by the server for the authenticated user, with placeholders where
  name or avatar is missing.
- **FR-019**: The server MUST offer one versioned, authenticated operation that returns the
  current user's profile (identifier, name, email, avatar, base currency, first-seen and last-seen
  times), creating the record on the user's first call.
- **FR-020**: Each profile call MUST update the user's last-seen time and refresh name, email and
  avatar from the verified identity.
- **FR-021**: The server MUST guarantee at most one user record per identity-provider identity,
  including under concurrent first-time requests.
- **FR-022**: The supported base currencies MUST be USD and CAD. A new user's base currency MUST
  default to USD (see docs/architecture.md §6); any other value MUST be rejected. Choosing CAD
  instead (a settings action) is out of scope for this feature.
- **FR-023**: A user MUST only ever be able to see their own profile; the profile operation takes
  no user identifier as input.

**Job runs and Data status**

- **FR-024**: The worker MUST provide one no-op "heartbeat" job that runs on a schedule (daily by
  default; the schedule is deployment configuration), connects to the shared database, fetches no
  external data and records its run.
- **FR-025**: Every worker run MUST record: job name, start time, finish time, outcome (running,
  succeeded, failed), counts of records fetched, rejected and written, a short failure reason when
  it failed, and the worker version that ran it. A run MUST be recorded as running when it starts
  and updated when it ends.
- **FR-026**: A worker run that fails MUST end with a failure status visible to the platform, and
  MUST record itself as failed when the database is reachable. Two runs of the same job MUST NOT
  overlap.
- **FR-027**: The server MUST offer a versioned, authenticated operation that returns, for each
  job, its latest run, its last successful run, whether it is stale, and its most recent runs
  (newest first, paged, at most 20 per page). Shared job data is read-only to users.
- **FR-028**: A job MUST be reported as stale when it has not succeeded within its staleness
  threshold (default: 2 × its schedule interval, i.e. 48 hours for a daily job). A run still
  marked running beyond its maximum allowed duration (default: 1 hour) MUST be reported as failed
  (timed out).
- **FR-029**: The Data status page MUST show, per job, the information in FR-027 with times in
  the viewer's local time zone (zone labelled), a clear stale flag, a "no runs yet" state, and a
  running state.

**Operations**

- **FR-030**: All three services MUST deploy to the homelab through the normal release pipeline
  with no manual steps. The web app and server MUST share one hostname over HTTPS, with the web
  app at `/` and the server under `/api`, reachable only from the home network or the operator's
  VPN. The exact hostname is deployment configuration.
- **FR-031**: The web app and server MUST each expose a liveness check (no dependency checks) and
  a readiness check; the server's readiness MUST fail while the database is unreachable.
- **FR-032**: Every service and the worker MUST take all configuration from its environment, fail
  fast naming any missing required setting, write logs to standard output, log a one-line summary
  per worker run (job, outcome, counts, duration), and stop cleanly within 30 seconds when asked.
- **FR-033**: No secret MAY be committed, built into images or written to logs. Each repository
  MUST ship an example configuration file documenting every setting with placeholder values only.
- **FR-034**: The server's operations MUST be described in a published, machine-readable API
  document covering every operation, response and error response, with examples; the web app's
  view of the server's data MUST be derived from that document. Errors MUST use one structured
  format with a trace reference and no internal details.
- **FR-035**: Each repository MUST include documented steps for running it locally, and together
  they MUST allow running the web app, server, worker and a database on one machine.

**Scope**

- **FR-036**: This feature MUST NOT include any investment capability: no companies, prices,
  fundamentals, scores, valuations, candidates, market mood, watchlists or journal; no calls to
  any data provider (EDGAR, EODHD, FRED, Frankfurter); no settings pages, roles, admin features,
  notifications or currency conversion.

### Key Entities

- **User**: a person who has signed in at least once. Linked one-to-one to an identity-provider
  identity, which is the permanent key (not the email). Holds an opaque app identifier, display
  name, email, avatar link, base currency (ISO 4217; USD or CAD, default USD), first-seen and last-seen times.
  Every future watchlist, journal entry and setting will belong to exactly one User.
- **Session**: a signed-in visit in the web app, tied to a User's verified identity, with an
  inactivity limit and an absolute lifetime; ends on sign-out. Not stored by the server.
- **Job**: a named kind of scheduled worker work (in this feature only "heartbeat"), with an
  expected schedule (set in deployment configuration), a staleness threshold and a maximum run
  duration.
- **Job run**: one execution of a Job: start and finish times (UTC), outcome, counts fetched /
  rejected / written, failure reason, and worker version. Written only by the worker; read by the
  server for the Data status page. Later features add a rule-set version to runs that compute
  results (docs/architecture.md §2, §5).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can go from the landing page to seeing their own profile on the home page in
  under 30 seconds, including time on the login page.
- **SC-002**: Signing in repeatedly as the same person, including from two browsers at once,
  produces exactly one user record in 100% of attempts.
- **SC-003**: 0 protected pages and 0 server operations (other than health checks) return data
  without a valid session, verified by automated tests covering signed-out, expired and invalid
  credentials for every protected page and operation.
- **SC-004**: After a release through the normal pipeline, all three services are deployed and
  healthy, and the app loads over HTTPS at its hostname from the home network and over VPN, within
  10 minutes with 0 manual steps. The app is not reachable from the public internet.
- **SC-005**: Over 7 consecutive days after deployment, the heartbeat job runs on every scheduled
  occasion with no human action, and each run appears on the Data status page within 1 minute of
  finishing.
- **SC-006**: A failed or interrupted worker run is visible as failed on the Data status page in
  100% of tested cases (database down, killed mid-run, forced error), and a job with no success in
  its staleness window is always shown as stale, never as healthy.
- **SC-007**: For a signed-in user on the home network, the home page and the Data status page
  each appear in under 2 seconds.
- **SC-008**: In each tested failure scenario (cancelled sign-in, expired session, rejected
  credentials, server down, unknown address), users see a friendly message or a sign-in prompt,
  never a raw error, stack trace or blank screen.
- **SC-009**: The server reports not ready within 30 seconds of losing the database, and ready
  again within 30 seconds of it returning.
- **SC-010**: A developer following the local setup documentation can sign in to a local copy and
  see a local worker run on the Data status page in under 45 minutes on first attempt, with 0 real
  secrets found in any repository.

## Assumptions

- **Repositories and chart** (architecture §9, decided here as defaults): `hl-invest-frontend`,
  `hl-invest-backend`, `hl-invest-worker`, deployed by one hl-helm chart named `hl-invest`. The
  hostname (e.g. `invest.<your-domain>`) is set at deploy time, not in code.
- **Base currency** (architecture §9, decided 2026-12-06 by the user): USD is the default and CAD
  the one additional supported currency, stored per user. USD matches the US-first universe, so
  MVP amounts need no conversion by default. Letting the user switch to CAD and converting amounts
  come in a later feature (003).
- **Identity provider**: Auth0, as the constitution requires. A tenant and application exist or
  will be created for production and for local development.
- **Access model**: reused from the sister project hl-budget-spec — the operator is the only user
  for now, the app is private-network only (home network or VPN), and accounts are pre-created.
  Revisit before any public exposure.
- **Session lifetime**: 7 days inactivity, 30 days absolute, no "stay signed in" option.
- **Data status visibility**: any signed-in user may view job status; it is shared system data,
  not user-owned. There is no admin role in this feature.
- **Heartbeat schedule**: daily by default. The time of day changes in deployment configuration
  alone; changing the interval (e.g. to weekly) also needs a database change that updates the
  job's staleness threshold. Staleness = 2 × schedule interval; maximum run duration = 1 hour. Later data jobs
  (architecture §7) define their own schedules and thresholds.
- **On-demand runs**: the operator triggers extra worker runs through the platform's standard
  tooling; there is no "run now" button in the app in this feature.
- **Worker practices**: the worker follows the `python-backend-developer` skill, without its HTTP
  layer or Alembic (constitution v1.1.0).
- **Run history retention**: all job runs are kept; pruning is out of scope until volume shows a
  need.
- **Not financial advice notice**: no screen in this feature ranks or values securities, so the
  notice is required only from feature 002 onward; the landing page description already states it.
- **Personal scale**: a handful of users on one homelab cluster; no high-availability or heavy-
  load targets.
- **Platform**: the homelab already provides the release pipeline, internal DNS, HTTPS ingress with
  certificates trusted on the private network and VPN, Vault secret storage, scheduled jobs and a
  managed Postgres database. This feature consumes them and does not build them.
- **Recurring cost**: none; this feature uses no paid data or AI services.
- **Browsers and language**: current mainstream desktop and mobile browsers; English only.
- **Account linking and deletion**: the same email via different sign-in methods is a different
  identity unless linked in the identity provider; deleting or exporting a user record is out of
  scope.
