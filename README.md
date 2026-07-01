# UNICHE Authoring Tool — Integration Reference

How any UNICHE **authoring tool** (Media Editor, and the other six) integrates with the platform:
**authentication** against the Keycloak IdP, **authorization** delegated to the Catalogue, **project
creation**, and **project reconciliation** (deletions in both directions). This is the template —
build it once per tool; only client IDs and URLs differ.

> Reference implementation: the **UNICHE Media Editor** (`UNICHEmediaEditorBackend` /
> `UNICHEmediaEditorFrontend`). Phase 1 (everything except the reconcile sweep) is implemented
> there; this document also specifies Phase 2 (reconcile + service client) so all tools converge on
> the same end state.

Sequence diagrams (Mermaid) live in [`diagrams/`](./diagrams) — see the [index](#sequence-diagrams)
at the end.

---

## 1. The platform in one paragraph

The **Catalogue** is a Spring Boot resource server and the **single source of truth for
authorization**: it owns organisations, projects, the authoring-tool registry, manager assignments
and project memberships. The **IdP** (Keycloak, realm `uniche`) issues OIDC tokens carrying only
standard claims plus the shared audience `uniche-platform` — **no roles or memberships live in the
token**. Each **authoring tool** is an independent app (its own SPA + backend) that trusts the same
realm and asks the Catalogue "may this subject act on this project?" rather than deciding itself.

The authorization rule (never weaken it; it lives in the Catalogue, not in tools):

```
allow action on project P (in org O) if:
     user.is_platform_admin = true
  OR O ∈ manager_assignments(user)      // "manager of org" → curator on all its projects
  OR P ∈ project_memberships(user)      // "curator" of that project
```

---

## 2. Two Keycloak clients per tool

| Client | Type | Grant | Used by | Needed when |
|---|---|---|---|---|
| `<tool>-web` | **public** | Authorization Code + **PKCE (S256)** | the tool **SPA** | always |
| `<tool>-svc` | **confidential** | **client-credentials** | the tool **backend**, for user-less calls | only for the reconcile sweep (**Phase 2**) |

Key points:

- **A resource server needs no client of its own.** The backend validates incoming user tokens with
  the realm's public keys (JWKS). It only needs a *client* to obtain its **own** token for calls
  made when **no user is present** — i.e. the background reconcile sweep. Everything a logged-in
  user triggers forwards *that user's* token instead (§5).
- `<tool>-web`: standard flow on, PKCE `S256`, `redirectUris` + `webOrigins` for the tool's dev /
  staging / prod origins, token audience **must include** `uniche-platform`. Tokens are held **in
  memory only** (never web storage); silent refresh via a hidden iframe (`check-sso`).
- `<tool>-svc`: client-credentials, audience `uniche-platform`. Its tokens carry
  `preferred_username = service-account-<tool>-svc` — that is how the Catalogue recognises a
  service account.
- Register both in the Catalogue's `authoring_tools` row for the tool (`slug`, `oidcClientId`,
  `baseUrl`, `runtimeApiUrl`).
- **Issuer-consistency invariant (the #1 cause of token rejection):** the SPA's `IDP_URL`, the
  backend's `IDP_ISSUER_URI`, and the issuer the browser actually sees **must be byte-identical**
  (e.g. `https://idp.uniche-eccch.eu/realms/uniche`). A trailing slash or host mismatch ⇒ all tokens
  rejected.

---

## 3. Backend = OAuth2 resource server

Every `/api/v1` route requires a valid bearer token; only `/health` is public. Validation mirrors
the Catalogue's `AudienceValidator`:

1. Fetch + cache the realm **JWKS** from `${ISSUER}/protocol/openid-connect/certs`.
2. Verify **signature** (RS256), **issuer**, **expiry**, and **audience contains `uniche-platform`**.
3. Build a `Principal { subject, token, email, preferred_username }`. The **raw token is kept** so it
   can be forwarded to the Catalogue.
4. Distinguish a **service account** (`preferred_username` starts with `service-account-`) from a
   user token — only the reconcile sweep uses the former.

> Existence of a user ≠ authorization. A valid token proves identity; the Catalogue decides rights.

---

## 4. Canonical project identity

**The Catalogue's project UUID is the project id everywhere.** A tool stores **companion rows keyed
by that UUID** (its assets/jobs/etc. hang off it). No ID-mapping table; all upserts are idempotent
on that key. Tool-specific, non-platform fields (e.g. a local `description`, editor state) live only
in the tool and are *not* pushed to the Catalogue.

This single choice is what makes create-up, lazy-JIT and reconcile mutually consistent with **zero
conflict resolution**.

---

## 5. Token flows — who sends which token

There are exactly two outbound patterns to the Catalogue:

- **User-driven (the default):** the request is happening because a logged-in user did something.
  The backend **forwards the user's bearer token** verbatim. The Catalogue authorizes it against the
  rule above — the tool never re-implements authz. Covers: opening/listing/creating/editing/deleting
  projects.
- **Service-driven (background only):** no user is present (the periodic reconcile sweep). The
  backend obtains its **own** token via `<tool>-svc` client-credentials and calls a service-scoped
  endpoint. This is the *only* reason a confidential client exists.

See [`diagrams/00-overview-token-flow.txt`](./diagrams/00-overview-token-flow.txt).

---

## 6. Project lifecycle

### 6.1 Authentication (SPA)
Authorization-Code + PKCE with `check-sso` silent login; tokens in memory; the SPA injects
`Authorization: Bearer <token>` on every backend call and refreshes shortly before expiry; a `401`
bounces the user back through the IdP. See [`diagrams/01-frontend-login-pkce.txt`](./diagrams/01-frontend-login-pkce.txt).

### 6.2 Open a project — access check + **lazy-JIT** provisioning
On any project-scoped request, the backend calls `GET /projects/{id}` **with the user's token**:
- **200** ⇒ the user is authorized; the backend **upserts the companion row** (id = Catalogue UUID,
  org_id, name) and proceeds. First access from a portal deep-link (`?project={uuid}`) provisions the
  row instantly — no pre-registration, no webhook.
- **404** ⇒ no access *or* the project is gone; return 404 and **soft-delete any stale local row**
  (this is also the lazy-delete path, §7.2).

This one call **is both the per-request authorization check and the provisioning source**. See
[`diagrams/02-project-open-lazy-jit.txt`](./diagrams/02-project-open-lazy-jit.txt).

### 6.3 List projects — the picker (live, complete)
Built from the **user's token** over existing Catalogue endpoints:
1. `GET /me/authorization` → `managedOrganisations[]` + `projectMemberships[{projectId, orgId}]`.
2. Candidate orgs = managed orgs ∪ the orgs of the memberships.
3. For each org, `GET /organisations/{orgId}/projects` and keep those whose `tool.slug` matches this
   tool.
4. Merge any tool-local fields (e.g. `description`) from companion rows.

Complete and near-real-time, tool-scoped, and **no service account** required. See
[`diagrams/04-project-list-picker.txt`](./diagrams/04-project-list-picker.txt).

### 6.4 Create a project from the tool UI — **create-up** + org selection
Only **managers-of-org** may create (the Catalogue enforces this). The tool UI therefore:
- Sources the **organisation picker** from `managedOrganisations` (names resolved via
  `GET /organisations`); preselects when there is exactly one; **hides "New project" entirely when
  the user manages no org** (a curator), pointing them to the Portal.
- Collects `name` (+ a `slug`, auto-derived from the name, editable) and any tool-local fields.
- Calls the backend, which calls `POST /organisations/{orgId}/projects` **with the user's token** and
  body `{ name, slug, toolSlug: "<tool-slug>" }`. The Catalogue returns the canonical UUID; the tool
  stores the companion row keyed by it (idempotent, so a later picker refresh is a no-op).

See [`diagrams/03-project-create-up.txt`](./diagrams/03-project-create-up.txt).

> `toolSlug` is **required** by the Catalogue and immutable after creation. The Catalogue has **no
> description field** — keep descriptions/other tool state local.

---

## 7. Reconciliation — keeping the tool in sync with deletions

Projects can disappear from a tool's world in two ways. The tool must handle **both**.

### 7.1 Deletion initiated **from the authoring-tool UI** (user-driven, immediate)
A manager deletes a project inside the tool. The backend **proxies** `DELETE /projects/{id}` to the
Catalogue **with the user's token**:
- Catalogue is the authority: it soft-deletes the project (or returns **403** if the caller is not a
  manager — surface that cleanly; curators simply can't delete).
- On success, the tool **soft-deletes its companion row** and schedules **storage cleanup** for that
  project's assets.

The same proxy pattern applies to editing the project **name** (`PUT /projects/{id}`, manager-only);
tool-local fields like `description` are updated locally without touching the Catalogue.

See [`diagrams/05-project-delete-from-ui.txt`](./diagrams/05-project-delete-from-ui.txt).

### 7.2 Deletion/archival initiated **elsewhere** (Portal, another tool, admin)
The Catalogue makes **no outbound calls** — it never notifies tools. Tools converge in two
complementary ways:

- **Lazy (immediate for the active user, Phase 1):** the next time anyone opens/uses that project,
  `GET /projects/{id}` returns **404** → the tool soft-deletes its companion row (§6.2). The picker,
  being live, simply stops listing it. This keeps *correctness* with zero infrastructure.
- **Reconcile sweep (eventual, for storage GC — Phase 2):** lazy handling never reclaims storage for
  projects nobody reopens. A **periodic background job** (e.g. every ~5 min) using the **`<tool>-svc`
  service token** fixes that:
  1. List **this tool's** projects from the Catalogue (see §8, the tool-scoped endpoint) — or
     point-check known local project ids via `GET /projects/{id}/access?subject=`.
  2. For local companion rows whose project is **absent or `ARCHIVED`** in the Catalogue:
     **soft-delete the row and GC its storage**.
  3. Optionally upsert rows for projects present but not yet local (warms an own-DB picker if a tool
     chooses that variant).

  A 5-minute latency for *storage cleanup* is acceptable because *correctness* (no access to a
  deleted project) is already guaranteed by the lazy 404. See
  [`diagrams/06-reconcile-sweep.txt`](./diagrams/06-reconcile-sweep.txt).

> **No webhooks.** Lazy-JIT + reconcile make a future "poke from the Catalogue" a pure latency
> optimization, so nothing built here is wasted if one is added later.

---

## 8. Catalogue endpoints used (all under `/api/v1`)

| Endpoint | Token | Purpose |
|---|---|---|
| `GET /me/authorization` | user | `{subject, platformAdmin, managedOrganisations[], projectMemberships[{projectId,orgId,role}], etag, ttlSeconds}`. Cache ~45s with ETag. |
| `GET /organisations` | user | Orgs visible to the caller — resolve org **names** for the picker. |
| `GET /organisations/{orgId}/projects` | user | Projects in an org the caller can see (manager: all; curator: own). Each carries `tool`. |
| `GET /projects/{id}` | user | Access-checked fetch → `{id, orgId, name, slug, status, tool{slug,…}, createdAt, updatedAt}`. **404 if not allowed/deleted.** Drives access + lazy-JIT. |
| `POST /organisations/{orgId}/projects` | user | Create-up. Body `{name, slug, toolSlug}`. **Manager-of-org only.** |
| `PUT /projects/{id}` | user | Edit **name** only (slug & tool immutable). Manager-of-org only. |
| `DELETE /projects/{id}` | user | Soft-delete. Manager-of-org only. |
| `GET /projects/{id}/access?subject=` | user **or** service | Service-to-service point check → `{allowed, reason}`. Useful for reconcile point-checks. |
| `GET /tools/{slug}/projects?status=&since=` | **service** | **(Phase 2 — to be added)** tool-scoped project list for the reconcile sweep. |

### The Phase-2 tool-scoped endpoint (authorizing a service account)
Service-account tokens are recognised by `preferred_username = service-account-<clientId>`, but the
Catalogue does **not** yet link a tool to its service account. To add `GET /tools/{slug}/projects`
safely:
- Add a `service_account_subject` (or `service_account_client_id`) column to `authoring_tools`.
- Authorize the call iff the caller is a platform admin **or** the token's service-account identity
  matches the row for `{slug}`. This keeps each tool's service account scoped to its own tool.

---

## 9. Configuration summary

**Tool backend** (`.env`):
```
IDP_ISSUER_URI=https://idp.uniche-eccch.eu/realms/uniche   # == browser-visible issuer
REQUIRED_AUDIENCE=uniche-platform
CATALOGUE_BASE_URL=https://catalogue.example/              # no /api/v1 suffix
TOOL_SLUG=<tool-slug>
# Phase 2 only (service account for reconcile):
IDP_TOKEN_URL=${IDP_ISSUER_URI}/protocol/openid-connect/token
<TOOL>_SVC_CLIENT_ID=<tool>-svc
<TOOL>_SVC_CLIENT_SECRET=…
RECONCILE_INTERVAL_SECONDS=300
```

**Tool SPA** (runtime-injected `window.__UNICHE_CONFIG__`, regenerated from env at container start):
```
IDP_URL, REALM=uniche, CLIENT_ID=<tool>-web, AUDIENCE=uniche-platform,
CATALOGUE_URL, <TOOL>_API_URL
```

**Catalogue** (`.env`): add the tool's SPA + service origins to `CORS_ALLOWED_ORIGINS`.

---

## 10. Reusable kit (so each new tool is config-only)

- **Frontend platform package** — lift the Portal's `src/platform/` (keycloak-js wrapper +
  framework-free `can()` rule + short-TTL `/me/authorization` cache) verbatim; each tool supplies
  only `clientId` + URLs.
- **Backend `uniche-auth` library** — the resource-server JWT dependency (issuer + audience + JWKS
  cache), the Catalogue authz client (user-token forwarding + point-check cache), the
  service-account token helper, and the reconcile/create-up client. Each tool wires `ISSUER_URI`,
  `CATALOGUE_BASE_URL`, `TOOL_SLUG`, and (Phase 2) service creds.
- **The contract every tool follows:** *Catalogue is authority; key local data by the Catalogue
  project UUID; create = create-up + lazy-JIT on access; list = read the Catalogue; delete from UI =
  proxy to the Catalogue + local cleanup; delete elsewhere = lazy 404 + reconcile sweep; the
  Catalogue makes no outbound calls.*

---

## 11. Asset bytes (a resource-server gotcha)

If a tool serves binary content (images/video/audio) over an authenticated route, plain
`<img src="…/download">` / anchor links **cannot carry the bearer token** and will `401`. Either:
- fetch the bytes with the token and render via an **object URL** (`URL.createObjectURL`), revoking
  on unmount — the Media Editor's `useAssetObjectUrl` + `<AuthedMedia>`; or
- issue **short-lived signed URLs** from the backend.

Don't silently drop auth on the bytes route just to make `<img>` work.

---

## Sequence diagrams

Each file in [`diagrams/`](./diagrams) is a standalone Mermaid `sequenceDiagram` (paste into any
Mermaid renderer / [mermaid.live](https://mermaid.live)):

| File | Shows |
|---|---|
| `00-overview-token-flow.txt` | The two token types (user PKCE token vs service-account token) and where each flows. |
| `01-frontend-login-pkce.txt` | Silent SSO / PKCE login, in-memory tokens, refresh, 401 re-login. |
| `02-project-open-lazy-jit.txt` | Opening a project: access check + lazy-JIT provisioning; 404 ⇒ lazy delete. |
| `03-project-create-up.txt` | Org picker + create-up to the Catalogue with the user token. |
| `04-project-list-picker.txt` | Live picker built from `/me/authorization` ∩ org projects. |
| `05-project-delete-from-ui.txt` | Deleting from the tool UI: proxy to the Catalogue + local cleanup. |
| `06-reconcile-sweep.txt` | Phase-2 periodic reconcile with the service-account token (storage GC). |
