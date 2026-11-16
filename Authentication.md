# Authentication

How the Vlaams Biodiversiteitsportaal authenticates users across the static
branding frontend, the service worker, and the ALA Grails services — the
reasons behind the current design, and the options we deliberately did *not*
take.

---

## 1. The current setup

### Components

| Component | Role |
|---|---|
| **Keycloak** (realm `vbp`) | OIDC provider. By default **brokers** to an external OIDC IdP (`kc_idp_hint`); holding ctrl while clicking a login button bypasses to the local Keycloak login. |
| **Branding frontend** | `branding/src/auth/auth.ts` — `oidc-client-ts` `UserManager` for the `vbp-branding` public client. The React component library (`vbp-branding`) ports the same logic via `react-oidc-context`. |
| **Service worker** | `src/components/auth/service-worker.ts` in the `vbp-branding` repository, shared through the React-free `@inbo/vbp-branding/auth` export and copied prebuilt to `/service-worker.js` by the branding build — injects `Authorization: Bearer` into same-origin requests to the services, and renews tokens on 401s. |
| **VBP-AUTH cookie** | A 30-minute cookie on the shared domain — written by the frontend on every token renewal and by the services' OIDC callbacks (`security.cookie.maxAge`). Tells the Grails services "this browser has an authenticated user — bootstrap their session". Its expiry is the freshness signal: existence means a renewal or dance happened within the window. |
| **Grails services** | ala-auth plugin: page-level auth = server session + OIDC dance (pac4j). ala-ws-security: `ws` endpoints additionally accept JWT bearer tokens. |

### Two authentication paths

**API calls (XHR/fetch/images) — JWT via the service worker.**

1. The service worker intercepts requests whose URL contains one of the
   service path prefixes (`biocache-service`, `spatial-hub/portal`,
   `species-list`, `image-service`, `collectory`, `alerts`, `logger`,
   `regions`, `spatial-service`, `data-quality-filter-service`).
2. If the `VBP-AUTH` cookie is present, it injects the user's access token as
   `Authorization: Bearer …`. Requests that already carry their own
   `Authorization` header and page **navigations** are never modified.
3. On a `401` response the worker broadcasts a renew request to the open
   tabs, waits (bounded, 5 s) for a fresh token, and retries **once** with the
   new token. Without a renewal it passes the original 401 through — it never
   downgrades an authenticated request to an anonymous one.

The JWT path is per-request and stateless: API calls do not depend on server
sessions at all.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser page
    participant SW as Service Worker
    participant S as Grails service
    participant KC as Keycloak
    participant IdP as External IdP

    rect rgb(232, 244, 255)
        note over B,S: API calls — stateless JWT via the service worker
        B->>SW: fetch /<service>/ws/…
        SW->>S: + Authorization: Bearer (VBP-AUTH cookie present)
        S-->>B: 200 — JWT validated per request
        Note over B,S: 401 → worker asks a tab to renew (refresh grant), retries once
    end

    rect rgb(232, 255, 235)
        note over B,IdP: Page navigations — cookie + OIDC dance (server session)
        B->>S: GET protected page (VBP-AUTH cookie)
        S->>KC: OIDC dance (prompt=none first)
        alt SSO session alive
            KC-->>S: silent code → session established
        else SSO expired, IdP session alive (same browser session)
            KC->>IdP: broker redirect (silent)
            IdP-->>KC: re-auth → new SSO session
            KC-->>S: code → session established
        else IdP session gone (browser restarted)
            IdP-->>B: interactive login — the one-login-per-restart floor
        end
        S-->>B: page rendered
    end
```

**Page navigations (server-rendered Grails pages) — cookie + OIDC dance.**

1. `SsoInterceptor` in the ala-auth plugin only attempts the OIDC dance when
   the `VBP-AUTH` cookie is present. Without the cookie, SSO is skipped and
   `@AlaSecured` endpoints respond 401/403.
2. With the cookie and no live session, the service redirects through
   Keycloak (`prompt=none` first, interactive as fallback). Keycloak in turn
   redirects to the external IdP. If the IdP still remembers the user (its
   session cookie lives until the browser closes), the whole chain completes
   **silently** and a fresh Keycloak SSO session is created.
3. After a successful login the ala-auth callback also re-sets the
   `VBP-AUTH` cookie server-side.

### Token renewal (frontend)

- `signinSilent()` uses the **refresh-token grant** (oidc-client-ts v3
  prefers it whenever a refresh token is present; Keycloak issues regular,
  session-bound refresh tokens on the standard flow). No silent-renew iframe.
- Renewal failures are retried with backoff (1s/2s/4s). **Definitive**
  failures — `login_required`, `interaction_required`, `consent_required`,
  `invalid_grant` — drop the user immediately: the Keycloak session (and with
  it the refresh token) is gone, so "not logged in at all" is the correct
  outcome.
- While a tab is hidden, renewal is *paused* (background tabs cannot renew
  reliably). When the tab becomes visible again, an expired token triggers a
  renewal before the user's first click can hit a backend.
- The service worker can also *ask* for a renewal: when its stored token
  expired or a request got a 401, it broadcasts `requestRenewal`; a tab with
  a still-valid token republishes it instantly, otherwise a real renewal runs.

### The invariant: logged in everywhere properly, or not at all

The frontend user, the `VBP-AUTH` cookie and the service sessions are kept in
lockstep:

- Cookie missing + frontend user present → the user is **removed** (the
  services could not re-establish their sessions, so the portal must not
  claim a login).
- Logout → Keycloak sign-out, cookie and per-service `JSESSIONID` cookies
  cleared.
- A definitive renewal failure → user dropped (see above).

This invariant is what prevents the most confusing failure mode: the portal
saying "logged in" (JWTs work) while every service page bounces to a login.

```mermaid
flowchart TD
    START["Portal page loads"] --> COOKIE{"VBP-AUTH cookie present?"}
    COOKIE -->|"absent"| USER1{"frontend user in storage?"}
    USER1 -->|"yes"| DROP["removeUser + clear cookie<br/>not logged in at all"]
    USER1 -->|"no"| ANON["anonymous — login button available"]
    COOKIE -->|"present"| USER2{"frontend user in storage?"}
    USER2 -->|"yes"| SYNC["keep in sync: every token renewal<br/>re-bumps the cookie AND the SSO session"]
    USER2 -->|"no"| REDIRECT["signinRedirect — silent when the Keycloak/IdP session is alive"]
    SYNC --> EXPIRED{"token expiry, or a 401 from a service"}
    EXPIRED -->|"refresh grant OK"| SYNC
    EXPIRED -->|"login_required / invalid_grant"| DROP
```

---

## 2. Why these choices, and why persistent auth is off the table

### Why the cookie exists at all

Without it, a service page with no session simply answers 401/403 — the
"unauthenticated" popups users used to report. With it, the same request is
routed into the **login flow** instead: silent when Keycloak's SSO session is
alive, a normal login page when it is not. The cookie never causes a raw
error; it converts one into a recoverable flow.

### Why session-scoped everything (no persistent auth)

We deliberately tried and reverted offline tokens + `localStorage`
persistence. Reasons:

1. **The IdP session is browser-session-scoped.** The external IdP issues no
   persistent cookies, so it cannot remember a user across a browser restart.
   Nothing in the chain can bypass that: only the IdP can issue proof of
   identity.
2. **Keycloak cannot reactivate an SSO session from a refresh token.** The
   refresh grant is a token-endpoint CORS call; it mints tokens but gives the
   browser no SSO cookies. SSO sessions are only created at the authorize
   endpoint.
3. Therefore offline tokens produce exactly one state: the portal *looks*
   logged in (offline token renews the JWT) while every service page demands
   an interactive login — "logged in with JWT, but not with the cookie" is
   just asking for confusion. Mechanically: an offline token is bound to a
   separate, persisted *offline* session, so refreshing it never touches the
   online SSO session the Grails dance depends on — that is the feature's
   purpose, not a bug, which is also why no setting can bridge it. With the
   IdP being browser-session-scoped, even
   the service-side login page cannot be avoided across restarts.

With regular (session-bound) refresh tokens instead, all clocks agree: the
refresh token dies with the Keycloak SSO session, the cookie's freshness
window is the same 30 minutes, and a renewal failure cleanly logs the user
out instead of promising a session the services can never bootstrap.

### Why no Remember-me

Remember-me's checkbox lives on Keycloak's own login form. The brokered flow
auto-redirects to the external IdP and never shows that form, so it cannot be
ticked — and there is no server-side way to force it. (It would also require
persistent Keycloak SSO cookies, which only help if they exist.)

### The resulting floor

- **Within a browser session: fully silent.** Offline-free renewals keep the
  portal alive; when the Keycloak SSO session idles out, the first service
  navigation self-heals through the IdP (whose cookie lives until the browser
  closes) without any user interaction.
- **Across a browser restart: one interactive IdP login**, at the first
  protected service page. The portal itself restores nothing (by design) and
  the cookie/session-scoped storage died with the browser. This is a hard
  floor given the IdP's session policy — see the options below for what it
  would take to move it.

### Session timeouts (keep these aligned)

- Keycloak SSO Idle: **30 min** — reset by every token refresh, so any open
  page under the portal's scope keeps the session alive continuously; it only
  idles out when nothing has renewed for 30 minutes (closed browser, or a
  long-buried tab)
- Grails `server.servlet.session.timeout`: Tomcat default **30 min**
- Cookie freshness window: **30 min**, enforced by the cookie's own expiry —
  frontend (`SSO_IDLE_TIMEOUT_MS`) and service callbacks
  (`security.cookie.maxAge: 1800`) use the same value, so no staleness checks
  exist anywhere: the browser deletes the cookie when the window lapses.

If you change one, change all three. Misalignment is what originally created
the "cookie says fresh, IdP says dead" desync windows.

---

## 3. Options going forward

### a) SSO keep-alive (not implemented — build only on evidence)

If the silent redirect flash on the first service navigation after a quiet
period turns out to annoy users, add a **soft keep-alive**: while the tab is
visible, every ~20 minutes run
`signinSilent({ forceIframeAuth: true })` and **ignore** a `login_required`
failure (it only means "SSO stale" — never treat it as a logout trigger; the
refresh grant remains the renewal path). This pushes the Keycloak SSO idle
timer and keeps the cookie's promise truthful.

Why not by default: the iframe reads Keycloak cookies in a third-party
context — Safari blocks this and Chrome is phasing it out, so the keep-alive
will silently not work in an increasing share of browsers. A keep-alive that
only works sometimes is not a foundation. Measure first (see RUM below).

### b) JWT-secured page requests — NOT viable, do not pursue

Browsers attach no credentials to top-level navigations except cookies; there
is no way to instruct a browser to send a JWT "when loading pages from this
domain". A service worker can technically rewrite *controlled* navigation
requests, but the first navigation after a browser restart runs before any
service worker is active — so the return-visit case this idea exists for is
exactly the one it cannot cover. Within a session the OIDC dance already
self-heals silently, so the leftover benefit is marginal, at the cost of
betting page auth on nonstandard plumbing (prefetch/prerender, bfcache and
SW-versioning edge cases). The floor of one interactive IdP login per browser
restart stands for any cookie/dance-based auth.

### c) ala-security UX: make the login dance cancellable

`PromptNoneClient` currently falls back to the interactive login page when
Keycloak returns `login_required`. Returning to the app as an anonymous user
(with a login button) instead would remove the "stuck on a login page I
cannot cancel" experience. Upstream change.

### d) API coverage

- `image-service/read` is requested by both frontends; other covered
  services (`species-list`, `collectory`, …) require authentication only.
- When adding a service to the worker's `jwtPaths`, verify in dev that its
  endpoints accept browser JWTs (curl with a `vbp-branding` token) and that
  no service overrides `security.jwt.accepted-audiences`/`required-scopes`.

---

## RUM: what to watch

Auth failures are recorded as **`auth401`** custom events in CloudWatch RUM
(subscribed in `branding/src/monitoring/aws-rum.ts` from a window event
dispatched by the auth layer; the service worker reports via postMessage so
hub-app XHRs are covered too). Note: events only fire for the 1% of sampled
RUM sessions.

Payload: `source` (`service-worker` | `renewal`), `service` (path prefix),
`path` (no query string), `recovered`, `hadToken`, `hadCookie`.

Patterns and what they mean:

| Pattern | Meaning | Action |
|---|---|---|
| `source=service-worker`, `recovered=true` | A 401 was healed by a renewal + retry | Healthy, but frequent bursts suggest the token lifetime is too short |
| `source=service-worker`, `recovered=false`, `hadToken=true` | Token rejected even after renewal — scope/audience misconfig on that service, or a renewal that didn't land in time | Check the service's JWT config; look at which `service` |
| `source=service-worker`, `hadToken=false`, `hadCookie=true` | Cookie present but no frontend user — state desync; the invariant should prevent this | Investigate — this should be rare |
| `source=renewal`, `recovered=false` | Silent renewal definitively failed (SSO session gone) | Expected right after browser restarts / long absences; frequent during active sessions = problem |
| Synthetic 401 "Timed out waiting for access token" | Worker waited 5 s for a token that never arrived (client/worker race) | Should be very rare; if not, look at page init ordering |

Also watch the generic RUM `http` telemetry for 401/403 counts per service
around deployments of the auth changes, and correlate `auth401` volume with
the pattern table above before reaching for the keep-alive (a).