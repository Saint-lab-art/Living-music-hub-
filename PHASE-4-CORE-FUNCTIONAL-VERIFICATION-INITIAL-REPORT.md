# Living Music Hub — Phase 4 Core Platform Functional Verification

**Baseline:** v2.3.2 Phase 2A Static Verification Candidate  
**Review date:** 3 December 2026  
**Stage:** Initial source inspection; runtime tests pending  
**Change control:** No source files, live Supabase settings/data, GitHub repository, Cloudflare deployment, or production services changed.

## 1. Scope started

Phase 4 begins with three priority areas:
1. Authentication and account lifecycle.
2. Unified navigation and shared workspace entry points.
3. Founder/Owner governance and operations dashboard.

The review inspected `index.html`, `app.js`, `hub-dashboard.js`, `governance.js`, `supabase/functions/governance-api/index.ts`, `supabase/functions/operations-dashboard/index.ts`, and the existing authentication/static verification reports.

## 2. Initial source-level observations

### Authentication

- Sign-in and registration forms are present in the page.
- Frontend handlers call Supabase `signInWithPassword` and `signUp`.
- Password recovery calls `resetPasswordForEmail`; recovery completion uses `updateUser` after the `PASSWORD_RECOVERY` event.
- Sign-out calls Supabase `signOut`.
- Supabase clients are configured for persistent sessions, automatic token refresh and URL session detection.
- User-facing status messages use `textContent` in the inspected authentication helper.
- The application uses more than one Supabase client instance across its modules. This is not automatically a defect, but session synchronization and duplicate auth-event handling should be checked in a real browser.

**Status:** Source wiring observed; registration, email confirmation, login, reset email delivery, session refresh and sign-out have NOT been functionally executed in a browser.

### Unified navigation and workspace

- The page includes five shared-workspace division cards: Music Platform, Music Production, Photo & Picture Design, Movie Production, and Writing/Publishing/Education.
- The bottom navigation contains Home, Discover, Studio, Design, Movies, Library, Upload and Account destinations.
- The shared workspace module retrieves a user's workspace and creates a personal workspace if none exists.
- The workspace module loads projects, publishing works and education resources, and wires project creation and selection.

**Finding F4-UI-001 — Founder dashboard discoverability:** The governance/operations section is initially hidden and becomes visible only after a successful role check. The inspected page does not provide an obvious dedicated top-level or bottom-navigation entry for the Founder/Owner dashboard. A Founder may therefore have difficulty discovering the section even when authorized.

**Status:** Navigation targets and source handlers inspected; actual navigation, responsive layout, workspace database operations and cross-division project continuity have NOT been functionally executed.

### Founder/Owner dashboard and governance

- `governance.js` requests `get_access` and only reveals governance panels after the backend response identifies an eligible Founder, CEO, Board Member or active staff member.
- Founder-specific appointment and budget panels are shown only when the returned `founder` flag is true.
- The governance Edge Function validates the bearer session with Supabase `auth.getUser` and derives the actor ID from the verified user, rather than accepting an actor ID from the browser request.
- The operations dashboard Edge Function similarly validates the bearer session and calls the governance dashboard RPC with the verified user ID.
- The frontend handles dashboard errors and displays an error message rather than silently treating a failed request as a successful dashboard load.

**Status:** Source-level access flow inspected; Founder account recognition, CEO/Board/staff restrictions, RPC grants, dashboard data accuracy and denial of unauthorized access have NOT been functionally executed against an isolated database or live test accounts.

## 3. Phase 4 test register

| Test ID | Test | Current result | Evidence still required |
|---|---|---|---|
| AUTH-01 | Registration form and validation | Source present | Browser test account; Supabase response |
| AUTH-02 | Email confirmation and redirect | Not tested | Exact preview URL; email receipt and redirect |
| AUTH-03 | Correct/incorrect sign-in | Source present | Authenticated browser session and safe failure |
| AUTH-04 | Password reset and recovery | Source present | Email link, recovery event, password update |
| AUTH-05 | Sign-out and session refresh | Source present | Reload, expiry and multi-tab test |
| NAV-01 | Top/bottom navigation | Source present | Desktop and Android interaction |
| NAV-02 | Five division links | Source present | Each destination opens correctly |
| HUB-01 | Workspace retrieval/creation | Source present | Database-backed test with fresh account |
| HUB-02 | Project create/select/open | Source present | Cross-division persistence test |
| FND-01 | Founder role recognition | Not tested | Dedicated Founder test account and backend result |
| FND-02 | Founder dashboard loads | Source present | Successful protected RPC response and correct totals |
| FND-03 | Ordinary user is denied | Not tested | Negative authorization test |
| FND-04 | CEO/Board/staff permissions | Not tested | Role matrix and negative tests |
| FND-05 | Appointment and expenditure actions | Not tested | Isolated DB, audit records and rollback tests |

## 4. Risks and blockers carried forward

1. The exact preview hostname and Supabase Auth redirect allow-list are not verified.
2. No browser-based or Android Chrome test has been run in this Phase 4 review.
3. No isolated database is available in the reviewed workspace; migrations and governance RPC permissions remain unexecuted here.
4. The Founder dashboard's discoverability should be improved with an explicit, role-gated navigation entry before controlled pilot testing.
5. The governance and operations-dashboard Edge Functions still declare wildcard CORS (`Access-Control-Allow-Origin: *`). Production hardening should use an explicit approved-origin allow-list. CORS is not a substitute for authorization.
6. Privileged account MFA, rate limits, email delivery, secret rotation status and current live Supabase configuration remain unverified.

## 5. Phase 4 result so far

**Initial source inspection: completed.**  
**Functional/browser verification: pending.**  
**Security/role verification against a test backend: pending.**  
**Release decision: NOT approved for production.**

The next safe engineering action is to address the Founder dashboard discoverability finding in a separate repair copy, then run authenticated tests using dedicated test accounts and an isolated backend. Do not use production creator or Founder accounts for first-pass tests. Do not apply migrations to the live database or create paid infrastructure without explicit approval.
