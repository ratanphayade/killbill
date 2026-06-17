# Technical Spec: First-Class OIDC Vendor Support

> **⚠️ SYNTHETIC / DEMO DOCUMENT.** Written for the Seezo Spaces demo (SZ-993).
> Inspired by [killbill/killbill#2256](https://github.com/killbill/killbill/issues/2256).
> Not an official Kill Bill design. Names, endpoints, and internals are
> plausible but invented for demonstration of document ingestion + security
> design review.

| | |
|---|---|
| **Status** | Draft |
| **Author** | Platform Identity Team |
| **Reviewers** | Security, Core Billing, SRE |
| **Target release** | 0.26.x |
| **Tracking issue** | #2256 |
| **Last updated** | 2026-06-17 |

---

## 1. Summary

Kill Bill currently advertises SSO integration with **Okta** and **Auth0** via a
JWT auth realm. Integration with any other OpenID Connect (OIDC) provider
(Keycloak, Microsoft Entra ID, Ping, Google Workspace) is undocumented and
relies on customers reverse-engineering the JWT realm's expectations.

This spec proposes a **first-class, vendor-neutral OIDC integration**: a single
`OIDCRealm` (Apache Shiro realm) that performs OIDC Discovery, validates ID/access
tokens against the provider's published JWKS, and maps provider claims
(groups/roles/scopes) onto Kill Bill's existing RBAC permission model — with
configuration that is the same regardless of vendor.

---

## Feature overview (product view)

### What the customer gets

Today, connecting Kill Bill to a corporate identity provider is a
"works-if-you-guess-the-JWT-shape" exercise that only Okta and Auth0 users have
documented. This feature turns SSO into a **supported, self-serve, any-vendor**
capability:

- **"Bring your own IdP."** An operator pastes their issuer URL + client
  credentials and Kill Bill discovers everything else. No code, no rebuild, no
  per-vendor adapter.
- **One identity, central control.** Employees log into Kaui with their normal
  corporate SSO (and MFA, conditional access, etc. — all enforced by the IdP).
  Off-boarding a user in the IdP instantly cuts their Kill Bill access.
- **Access governed by IdP groups.** "Who can pay invoices in Kill Bill" becomes
  "who is in the `billing-ops` group in our IdP" — managed by IT, auditable, no
  shadow user list inside Kill Bill.
- **Machine clients too.** CI jobs and internal services authenticate with
  OIDC access tokens (client-credentials), so the same trust model covers humans
  and automation.

### Why now / value

| Pain today | With this feature |
|---|---|
| Only Okta/Auth0 "supported"; Keycloak/Entra/Ping/Google are DIY | Any OIDC-compliant vendor, same setup |
| Roles compiled into the JWT realm; changing access = redeploy | Group/scope to role mapping is config, per tenant |
| Signing key is a static PEM; rotation = downtime | JWKS auto-rotation, zero restart |
| Separate Kill Bill user list to maintain & deprovision | Identities + lifecycle owned by the IdP |
| No clear story for auditors on "how is access granted" | Deterministic claim to permission mapping + audit log |

### User stories

- **As a Kill Bill operator**, I want to connect Kill Bill to my own OIDC
  provider by entering just an issuer URL and client ID/secret, so I don't have
  to read source code to wire up SSO.
- **As an IT/identity admin**, I want Kill Bill access to follow my existing
  IdP groups, so I manage entitlements in one place and revoke them centrally.
- **As a finance/billing user**, I want to log into Kaui with my company SSO
  (and MFA), so I don't need a separate Kill Bill password.
- **As a security/compliance reviewer**, I want every login and the exact
  role/permission it was granted recorded, so access decisions are auditable.
- **As a platform/integration engineer**, I want my CI service to call the
  Kill Bill API with an OIDC access token, so automation uses the same auth
  path as humans.
- **As a multi-business-unit operator**, I want per-tenant OIDC config, so each
  business unit can use its own IdP and group-to-role mapping.

### Personas

| Persona | Cares about | Touch point |
|---|---|---|
| **Operator / SRE** | quick, vendor-neutral setup; no downtime on key rotation | config API / Kaui SSO settings |
| **IdP / IT admin** | group ownership, central deprovisioning | their IdP (groups), mapping table |
| **End user (billing/finance/support)** | painless SSO login | Kaui login button |
| **Machine client** | stable bearer-token auth | API `Authorization: Bearer` |
| **Auditor / security** | who-can-do-what, evidence trail | audit log, mapping config |

### Scenarios (narrative)

1. **First-time setup (Keycloak).** Operator opens Kaui, goes to *Settings,
   Single Sign-On*, enters the Keycloak realm issuer URL + `client_id`/secret,
   clicks *Test connection* (Kill Bill runs discovery + fetches JWKS and reports
   OK), maps `kb-admins` to `admin` and `billing-ops` to `invoice_manager`,
   saves, and enables SSO for the tenant. Local admin login stays available as
   break-glass.
2. **Daily login.** A billing analyst clicks *Log in with SSO*, authenticates at
   the company IdP (with MFA), lands back in Kaui with exactly the permissions
   their `billing-ops` group maps to.
3. **Granting access.** A new hire needs invoice access. IT adds them to the
   `billing-ops` IdP group. Next login, they have `invoice:*` in Kill Bill — no
   Kill Bill change.
4. **Off-boarding.** IT disables the leaver in the IdP. Their existing token is
   short-lived and the logout/revocation cache covers active sessions; no new
   token can be issued. Access is gone without touching Kill Bill.
5. **Key rotation.** The IdP rotates signing keys overnight. Kill Bill sees an
   unknown `kid`, refreshes JWKS, and keeps validating — no restart, no outage.
6. **Mis-mapping caught.** An operator forgets to map a group. The user logs in
   (identity proven) but gets `403` everywhere; the
   `oidc.authz.empty_permissions` metric + a clear Kaui banner point them at the
   missing mapping instead of a silent dead-end.

### User experience

**Admin (Kaui SSO settings):** a guided form — Issuer URL, Client ID, Client
Secret (write-only; shown redacted after save), claim names (prefilled
`groups`/`scope`), and two mapping tables (group-to-role, scope-to-permission)
with add/remove rows. A **Test connection** button validates discovery + JWKS
before save. SSO can be toggled per tenant; the local DB realm always remains as
fallback.

**End user:** a *Log in with SSO* button alongside the existing
username/password form. On success, straight into Kaui. On failure, a generic
"Could not sign you in" message (no token internals leaked), with a *try local
login* link for break-glass.

### Per-vendor quickstart

Same three inputs for every vendor — only the issuer URL differs:

| Vendor | Issuer URL pattern |
|---|---|
| **Keycloak** | `https://<host>/realms/<realm>` |
| **Microsoft Entra ID** | `https://login.microsoftonline.com/<tenant-id>/v2.0` |
| **Google Workspace** | `https://accounts.google.com` |
| **Ping / PingFederate** | `https://<host>/<env>` |
| **Okta** (now just a preset) | `https://<org>.okta.com/oauth2/<server>` |
| **Auth0** (now just a preset) | `https://<tenant>.auth0.com/` |

Group-claim naming differs by vendor (e.g. Entra emits `groups` as object IDs,
Keycloak as names); the configurable `roles_claim` + mapping table absorb that
difference without code changes.

### Feature acceptance criteria

- **AC1** — Given a valid issuer URL + client credentials for *any* compliant
  OIDC provider, When the operator saves and tests, Then discovery + JWKS
  succeed and SSO can be enabled without a code change or restart.
- **AC2** — Given a user in a mapped IdP group, When they log in via SSO, Then
  they receive exactly the Kill Bill permissions that group maps to — no more.
- **AC3** — Given a user in *no* mapped group, When they log in, Then they are
  authenticated but have zero permissions (every guarded endpoint `403`s).
- **AC4** — Given the IdP rotates signing keys, When a token signed by a new key
  arrives, Then Kill Bill validates it after an automatic JWKS refresh (no
  restart, no failed requests beyond the refresh window).
- **AC5** — Given SSO is enabled, When a machine client presents a valid OIDC
  access token, Then API calls authenticate via the same realm as browser users.
- **AC6** — Given a tenant has its own OIDC config, When users of another tenant
  authenticate, Then they are isolated to their own tenant's issuer + mappings.
- **AC7** — Given any auth failure, When the response is returned, Then it
  carries no token contents or internal reason, and the client secret never
  appears in any API response or log.

---

## 2. Goals

- Authenticate Kill Bill API + Kaui (admin UI) sessions against **any
  spec-compliant OIDC provider** using only the issuer URL + client credentials.
- Validate tokens correctly: signature (JWKS), `iss`, `aud`, `exp`/`nbf`,
  and (for the auth-code flow) `nonce`.
- Map provider **groups → Kill Bill roles** and **scopes → Kill Bill
  permissions**, configurable per tenant.
- Support both **bearer-token** API auth (machine clients) and
  **authorization-code + PKCE** browser login (Kaui).
- Ship sane, secure defaults; no secrets in the catalog or logs.

## 3. Non-Goals

- Replacing the existing local Shiro DB realm (`username`/`password`) — it
  remains the fallback for break-glass admin access.
- SCIM user/group provisioning (tracked separately).
- SAML.
- Acting as an OIDC **provider** — Kill Bill remains a relying party only.

## 4. Background — auth today

```
Client ──Authorization: Bearer <jwt>──▶ KillBillFilter
                                            │
                                            ▼
                                     Shiro SecurityManager
                                            │
              ┌─────────────────────────────┼─────────────────────────────┐
              ▼                             ▼                              ▼
        KillBillJndiLdapRealm        IniRealm (local DB)            JWTRealm (Okta/Auth0)
```

- Auth is brokered by **Apache Shiro**. A request carries either Basic creds
  or a bearer JWT; a chain of realms attempts authentication.
- The current `JWTRealm` hardcodes assumptions about Okta/Auth0 claim names
  (`https://<tenant>/roles`) and reads the signing key from a single static
  PEM in `shiro.ini`. There is no JWKS rotation, no discovery, and the
  claim→role mapping is compiled in.
- RBAC: permissions are strings like `account:create`, `invoice:pay`,
  `admin:*`. Roles are named bundles of permissions stored in
  `roles` / `role_definitions` tables. A user resolves to a permission set the
  `Permission` enum checks per endpoint.

## 5. Proposed design

### 5.1 New component: `OIDCRealm`

A new Shiro `AuthenticatingRealm` + `AuthorizingRealm` that supersedes the
Okta/Auth0-specific `JWTRealm` (which becomes a thin subclass preset).

Responsibilities:
1. **Discovery** — on startup (and refresh interval) fetch
   `${issuer}/.well-known/openid-configuration`; cache `jwks_uri`,
   `authorization_endpoint`, `token_endpoint`, `issuer`,
   `id_token_signing_alg_values_supported`.
2. **Key management** — fetch + cache JWKS; refresh on unknown `kid`
   (bounded, rate-limited) so provider key rotation needs no restart.
3. **Token validation** — verify signature, then claims (see §5.3).
4. **Authorization** — translate validated claims into a Shiro
   `AuthorizationInfo` (roles + permissions) via the mapping in §5.4.

### 5.2 Flows

**A. Bearer token (API / machine clients)**

```
Client ──Bearer access_token──▶ KillBillFilter ──▶ OIDCRealm.doGetAuthenticationInfo
                                                        │ validate sig + claims (JWKS)
                                                        ▼
                                                  AuthorizationInfo (roles, perms)
```

**B. Authorization Code + PKCE (Kaui browser login)**

```
Browser ─▶ /1.0/kb/security/oidc/login
   └▶ 302 to authorization_endpoint (state, nonce, code_challenge=S256)
Browser ◀── 302 back to /1.0/kb/security/oidc/callback?code&state
   └▶ Kill Bill exchanges code at token_endpoint (code_verifier)
       validates id_token (nonce!), creates session, sets cookie
```

### 5.3 Token validation rules (normative)

A token is accepted only if **all** hold:

- `alg` ∈ provider's advertised set **and** in our allow-list
  (`RS256`, `ES256`); `alg: none` is rejected unconditionally.
- Signature verifies against a JWKS key whose `kid` matches the header.
- `iss` equals the configured issuer **exactly** (string compare, no prefix).
- `aud` contains our configured `client_id`. Tokens with extra audiences are
  rejected unless `org.killbill.security.oidc.audience.allowAdditional=true`.
- `exp` in the future, `nbf`/`iat` not in the future, within `clockSkew`
  (default 60s).
- Auth-code flow only: `nonce` equals the value Kill Bill generated and bound
  to the session.
- Token is not in the revocation cache (see §5.6).

> Validation failures return `401` with a generic body. The specific reason is
> logged at DEBUG only (never returned to the caller, never logged at INFO with
> the raw token).

### 5.4 Claim → authorization mapping

Configurable, tenant-scoped. Two independent maps:

| Source claim | Maps to | Example |
|---|---|---|
| `groups` (array) | Kill Bill **role** | `kb-admins → admin`, `billing-ops → invoice_manager` |
| `scope` (space-delimited) | Kill Bill **permission** | `kb.invoice.pay → invoice:pay` |

```properties
# global default (per-install)
org.killbill.security.oidc.issuer=https://keycloak.example.com/realms/killbill
org.killbill.security.oidc.clientId=killbill
org.killbill.security.oidc.clientSecret=${OIDC_CLIENT_SECRET}   # env/secret store, never inline
org.killbill.security.oidc.claims.roles=groups
org.killbill.security.oidc.claims.scope=scope
org.killbill.security.oidc.mapping.roles.kb-admins=admin
org.killbill.security.oidc.mapping.scope.kb.invoice.pay=invoice:pay
# unmapped group/scope behaviour: DROP (default) | ERROR
org.killbill.security.oidc.mapping.onUnmapped=DROP
```

Per-tenant overrides live in a new table (§5.5) and win over the global config.

**Default-deny:** a token with zero mappable roles/scopes authenticates (identity
proven) but carries an **empty** permission set — every RBAC-guarded endpoint
returns `403`. There is no implicit "authenticated ⇒ some access" grant.

### 5.5 Data model

```sql
CREATE TABLE oidc_tenant_config (
    record_id        SERIAL PRIMARY KEY,
    tenant_record_id BIGINT NOT NULL,
    issuer           VARCHAR(512) NOT NULL,
    client_id        VARCHAR(255) NOT NULL,
    client_secret_ref VARCHAR(255) NOT NULL,   -- pointer into secret store, NOT the secret
    roles_claim      VARCHAR(128) NOT NULL DEFAULT 'groups',
    scope_claim      VARCHAR(128) NOT NULL DEFAULT 'scope',
    on_unmapped      VARCHAR(16)  NOT NULL DEFAULT 'DROP',
    created_date     DATETIME NOT NULL,
    UNIQUE (tenant_record_id)
);

CREATE TABLE oidc_claim_mapping (
    record_id        SERIAL PRIMARY KEY,
    tenant_record_id BIGINT NOT NULL,
    kind             VARCHAR(8) NOT NULL,       -- 'ROLE' | 'SCOPE'
    source_value     VARCHAR(512) NOT NULL,
    target_value     VARCHAR(255) NOT NULL,
    created_date     DATETIME NOT NULL
);
```

`client_secret_ref` is a handle (e.g. `env:OIDC_CLIENT_SECRET`,
`vault:secret/killbill/oidc#client_secret`). The secret value is **never**
persisted in Kill Bill's DB.

### 5.6 New endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| GET  | `/1.0/kb/security/oidc/login` | none | start auth-code flow |
| GET  | `/1.0/kb/security/oidc/callback` | none | code → session |
| POST | `/1.0/kb/security/oidc/logout` | authenticated | clear session, optional RP-initiated logout |
| GET  | `/1.0/kb/admin/oidc/config` | `admin:config` | read tenant OIDC config (secret redacted) |
| PUT  | `/1.0/kb/admin/oidc/config` | `admin:config` | upsert tenant OIDC config + mappings |

A short-TTL **revocation cache** holds `jti`s seen at logout so a leaked token
can be force-expired before its `exp`.

## 6. Security considerations

- **Token theft / replay** — bearer tokens are short-lived (recommend ≤15m);
  `nonce` blocks auth-code replay; revocation cache covers logout.
- **`alg` confusion / `none`** — explicit allow-list; `none` always rejected;
  HMAC algs rejected for asymmetric providers (no key-confusion).
- **Audience confusion** — `aud` must contain our `client_id`; tokens minted
  for a sibling app in the same IdP are rejected.
- **SSRF via discovery/JWKS** — issuer + `jwks_uri` must be HTTPS and must pass
  an egress allow-list; no redirects to private IP ranges.
- **Open redirect on callback** — post-login redirect target validated against
  a configured allow-list; `state` is single-use + bound to the session.
- **Secret handling** — client secret only via secret store/env; redacted in
  the config API and in all logs.
- **Privilege escalation** — claim→role mapping is the trust boundary; default
  `onUnmapped=DROP` + default-deny permission set prevent an IdP group rename
  from silently granting `admin`.
- **DoS via key refresh** — JWKS refresh on unknown `kid` is rate-limited and
  bounded so a flood of bad `kid`s can't hammer the IdP or the realm.

## 7. Observability

- Audit log entry per login/logout (user, issuer, mapped roles, tenant) — no
  token material.
- Metrics: `oidc.token.validated`, `oidc.token.rejected{reason}`,
  `oidc.jwks.refresh`, `oidc.discovery.failure`.
- A `403` after a successful authentication emits a distinct
  `oidc.authz.empty_permissions` counter to catch mis-mapped tenants fast.

## 8. Rollout & migration

1. Ship `OIDCRealm` **disabled**; existing `JWTRealm` (Okta/Auth0) untouched.
2. Re-implement the Okta/Auth0 presets as thin `OIDCRealm` configs; verify
   parity behind a flag.
3. Enable per-tenant via the new config API; local DB realm stays as
   break-glass.
4. Deprecate the standalone `JWTRealm` one release later.

Backwards-compatible: tenants with no OIDC config keep current behaviour.

## 9. Testing

- Unit: claim mapping, `alg`/`iss`/`aud`/`exp`/`nonce` validation matrix,
  unmapped-claim behaviour.
- Integration: live **Keycloak** in CI (testcontainers) — bearer + auth-code
  flows, key rotation mid-session, logout revocation.
- Negative/security: `alg:none`, wrong `aud`, expired token, tampered
  signature, SSRF issuer, open-redirect callback, secret never in response/log.

## 10. Open questions

- Group→role mapping owned at the **IdP** (groups) or in **Kill Bill** (mapping
  table)? Spec supports both; which is the recommended default?
- Do we need per-tenant *multiple* issuers (one IdP per business unit)?
- Refresh-token handling for long Kaui sessions — silent renew vs re-auth?
