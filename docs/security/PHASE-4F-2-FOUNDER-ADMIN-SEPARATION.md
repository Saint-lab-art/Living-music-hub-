# Living Music Hub — Phase 4F-2
## Founder Authority and Administrator Separation

**Status:** Design baseline committed for isolated review; application implementation and runtime verification pending.  
**Branch:** `phase-4f-2-founder-admin-separation`  
**Baseline:** repository `main`; no production database, Supabase project, Cloudflare deployment, or original source branch changed.

### 1. Security objective

Establish a server-enforced role and permission model in which the Founder/Platform Owner has the highest application-level governance authority, while administrators and operational staff receive only the permissions required for their assigned duties.

This is an application access-control model. It does not replace the company's Articles, shareholder rights, Board decisions, employment contracts, or applicable law.

### 2. Role definitions

| Role | Scope | Default authority |
|---|---|---|
| Founder / Platform Owner | Platform-wide governance | Full platform governance; appoint/revoke delegated application roles; view audit records; approve reserved actions |
| CEO / General Manager | Day-to-day management | Manage approved operations within delegated limits; no Founder identity or ownership powers |
| Board Member | Board/governance workspace | Read Board materials and perform explicitly assigned Board workflows; no automatic operational superuser access |
| Finance Officer | Finance workspace | Prepare reconciliations, statements and payout batches; cannot approve their own payout batch |
| Department Administrator | Assigned division only | Manage assigned content, submissions, projects and staff workflows |
| Moderator / Reviewer | Assigned moderation queue | Review and action assigned submissions; no finance, account, security or governance access |
| Member / Artist / Listener | Own account and permitted public features | Access own profile, submissions, projects and library subject to policy |

Roles are not interchangeable. A person may hold multiple explicitly granted roles, but permissions must be evaluated independently and the least-privilege rule applies.

### 3. Reserved Founder permissions

The following actions are Founder-reserved unless a documented governance decision and a specific delegated permission explicitly provide otherwise:

- Appoint, suspend and revoke application-level executive and administrator roles.
- Change platform-wide security and governance settings.
- View platform-wide audit events and privileged access history.
- Approve exceptional financial actions and changes to payout rules.
- Authorize production deployment and changes to critical infrastructure.
- Manage Founder succession/continuity controls through a separately governed process.

The Founder role must not be inferred from email address, display name, a client-side flag, a user-editable profile field, or membership in a generic administrator table.

### 4. Non-escalation rules

1. No user may grant themselves a role or permission.
2. CEO, Board, Finance, Department Admin and Moderator roles must not implicitly include Founder permissions.
3. A generic `admin_users` membership must not grant Founder access.
4. A browser request must never be trusted to supply its own actor ID, role, permission, approval status or audit actor.
5. All sensitive operations must verify the authenticated user on the server and check the required permission there.
6. Role changes must be performed through a restricted server-side workflow, recorded in an append-only audit trail and protected against unauthorized direct table writes.
7. User-editable Supabase `user_metadata` must never be used for authorization. If JWT claims are used, authorization data must be held in trusted server-managed `app_metadata` and refreshed/validated appropriately; database-backed permission checks remain authoritative for sensitive actions.
8. A failed role lookup, expired session or unavailable authorization service must fail closed.

### 5. Permission matrix (minimum baseline)

| Capability | Founder | CEO | Board | Finance | Department Admin | Moderator |
|---|---:|---:|---:|---:|---:|---:|
| View own permitted workspace | Yes | Yes | Yes | Yes | Yes | Yes |
| View platform-wide operational dashboard | Yes | Delegated | Board pack only | Finance scope | No | No |
| Assign/revoke application roles | Yes | No | No | No | No | No |
| Change global security settings | Yes | No | No | No | No | No |
| Manage assigned division content | Yes | Delegated | No | No | Assigned only | Queue only |
| Prepare payout batch | Yes | No | No | Yes | No | No |
| Approve own prepared payout batch | No | No | No | No | No | No |
| Approve exceptional platform payout | Yes, with audit | Only if specifically delegated | No | No | No | No |
| Read privileged audit trail | Yes | Limited delegated | Governance scope | Finance scope | Own division scope | Own queue scope |
| Deploy production release | Authorize | No | No | No | No | No |

**Important:** The Founder must not be able to approve a transaction they personally prepared if the transaction requires independent approval. Founder authority does not remove financial segregation-of-duties controls.

### 6. Required implementation pattern

- Use a trusted server-side role/permission source (for example, a protected role-assignment table and narrowly scoped server functions).
- Deny direct client writes to role-assignment and privileged audit tables.
- Enforce access at the database/API boundary, not only by hiding UI controls.
- Use explicit RLS policies for each table and action; authenticated status alone is not authorization.
- For UPDATE policies, constrain both existing-row access and the resulting row with `USING` and `WITH CHECK`.
- Keep privileged functions out of exposed schemas where possible; avoid broad `SECURITY DEFINER` functions. If one is essential, restrict execution grants, validate the caller inside the function, pin the search path and audit its use.
- Record actor, action, target, timestamp, result and correlation/request ID for privileged actions. Prevent ordinary users and delegated administrators from editing or deleting audit events.
- Require MFA for Founder and other privileged accounts; test recovery and session revocation.
- Use a short, documented authorization cache/token lifetime and force re-authentication or token refresh after role changes.
- Never expose Supabase service-role or secret keys in browser code.

### 7. Acceptance tests

| ID | Test | Expected result |
|---|---|---|
| FND-4F2-01 | Founder signs in with verified account | Founder-only navigation and server-authorized functions are available |
| FND-4F2-02 | Ordinary member requests Founder endpoint directly | Denied by server; no sensitive data returned |
| FND-4F2-03 | CEO requests role assignment | Denied unless a specific, separately approved permission exists |
| FND-4F2-04 | Department admin requests another division's data | Denied |
| FND-4F2-05 | User edits their own profile metadata to claim Founder | No privilege change |
| FND-4F2-06 | Generic admin record is present without Founder grant | Founder access denied |
| FND-4F2-07 | Authorization lookup fails or session is invalid | Sensitive operation denied |
| FND-4F2-08 | Finance officer prepares a payout batch and attempts self-approval | Approval denied |
| FND-4F2-09 | Authorized role is revoked while a session exists | Sensitive operation denied after the documented revocation/refresh control |
| FND-4F2-10 | Privileged role or setting is changed | Immutable audit evidence is created |
| FND-4F2-11 | Client calls database/API directly, bypassing hidden UI | Same authorization rules apply |
| FND-4F2-12 | Founder MFA and recovery flow are exercised | MFA enforced; recovery does not permit role escalation |

### 8. Safe delivery sequence

1. Inspect the actual current governance schema, RLS policies, RPCs and Edge Functions from the isolated development candidate.
2. Map existing Founder, CEO, Board, staff and generic administrator records without changing production data.
3. Prepare additive migrations and server-side authorization changes in a separate development environment.
4. Run positive and negative acceptance tests using dedicated test accounts.
5. Run Supabase security advisors and inspect function grants, exposed schemas, RLS and audit protections.
6. Review the resulting diff and regression-test login, registration, workspace and finance flows.
7. Only after explicit approval, prepare a release candidate for controlled deployment.

### 9. Current completion boundary

- Role hierarchy and permission baseline: documented.
- Isolated Git branch: created.
- Production code changes: not made.
- Supabase schema/policies/functions: not changed.
- Runtime or browser tests: not run.
- Production readiness: not approved.

This document is a design and acceptance baseline, not evidence that Founder authority separation is already implemented.
