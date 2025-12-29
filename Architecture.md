# Architecture

Authify is built as a **multi-tenant identity provider** that serves multiple organizations from a single deployment. This page explains the core design, data isolation model, and request flows.

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Authify                              │
├─────────────────────────────────────────────────────────────┤
│  Organization A          │  Organization B                  │
│  ├─ Users                │  ├─ Users                        │
│  ├─ OAuth Apps           │  ├─ OAuth Apps                   │
│  ├─ SAML Providers       │  ├─ SAML Providers               │
│  └─ Settings             │  └─ Settings                     │
├─────────────────────────────────────────────────────────────┤
│                   Management API                            │
│  ├─ Organization API     │  ├─ Authentication               │
│  ├─ Users API            │  ├─ OpenAPI Docs                 │
│  └─ Applications API     │  └─ HATEOAS Navigation           │
├─────────────────────────────────────────────────────────────┤
│              Identity Protocol Endpoints                    │
│  ├─ OIDC (/:org_slug/.well-known/openid_configuration)      │
│  ├─ OAuth 2.0 (/:org_slug/oauth/authorize, /token)          │
│  └─ SAML 2.0 (/:org_slug/saml/sso, /metadata)               │
└─────────────────────────────────────────────────────────────┘
```

## Conceptual Layers

A single runtime instance securely serves many organizations with strict data and rate isolation:

```
Clients ──> [ Protocol Layer ] ──> [ Core Domain ] ──> [ Infrastructure ]
Browsers      OIDC/OAuth            Orgs / Users         MySQL (state)
Relying       SAML SSO/SLO          OAuth Apps           ETS (caches)
Parties       Mgmt API (HATEOAS)    SAML Providers       PubSub (cluster)
Automation    Auth Pipeline         Config Engine        Telemetry
```

## Multi-Tenancy Model

### Organization Resolution

Each request is resolved to an organization via (priority order):

1. **Custom domain** (CNAME → mapped org)
2. **Subdomain** (`<org>.tenant-base-domain`)
3. **Path segment** (`/:org_slug/...`) fallback

### Data Isolation

Data isolation is enforced at the query layer:

- Every domain aggregate includes an `organization_id` foreign key
- Cross-org access is prevented by scoping queries through context modules (e.g. `Organizations`, `OAuth`, `SAML`)
- Multi-tenant tests prove isolation (Org A cannot see Org B data/tokens/apps)

### Configuration & Rate Limiting

Organizations store dynamic feature flags and per-scope rate limits:

- **Super admin quotas** act as hard ceilings
- **Org overrides** can only lower or equal them
- **In-memory ETS caches** accelerate reads
- **PubSub broadcasts** invalidate caches on change

## Core Entities

| Entity | Purpose | Notes |
| --- | --- | --- |
| **Organization** | Tenant boundary | Holds feature flags & domain settings |
| **User** | Auth principal | Scoped to one organization; roles (admin/user) |
| **Group** | User & app organization | Groups users together and controls OAuth and SAML app visibility for users |
| **OAuth Application** | OIDC/OAuth client | Redirect URIs, grant types, scopes |
| **Authorization Code / Tokens** | OAuth artifacts | Short-lived codes, access & refresh tokens |
| **SAML Service Provider** | External SP config | ACS/SLO URLs, attribute mapping, certificate usage |
| **SAML Session** | Federated session state | Supports coordinated SLO across SPs |
| **Certificate** | IdP signing (SAML/JWKS) | Active certificate used for signatures |
| **Configuration** | Typed setting container | Schema-driven, includes rate limits & feature toggles |
| **Invitation** | Onboarding flow | Email token, auto-verify on acceptance |
| **Personal Access Token** | User API auth | Scope-constrained bearer alternative |

## Request Flows

### OIDC Authorization Code Flow

1. Client hits `/:org/oauth/authorize` with client_id, redirect_uri, scopes
2. Auth pipeline loads org, validates client, ensures scopes permitted
3. User session established (login if needed) → consent screen (if required)
4. Authorization code issued (org + client scoped)
5. Client exchanges code at `/:org/oauth/token` → access & ID tokens (JWT) minted
6. Management API or resource server consumes bearer token (scopes enforced)

### SAML SSO / SLO Flow

#### SSO (Single Sign-On)

1. SP sends AuthnRequest → IdP validates SP & user session
2. Assertion generated & signed with RSA-SHA256
3. Browser posts to SP ACS

#### SLO (Single Logout)

1. Logout request received (SP-initiated or IdP-initiated)
2. IdP coordinates termination of all active SAML sessions for the user
3. Responses signed and returned

## Configuration System

Polymorphic configuration model with code-based schemas:

**Global settings** (`authify-global` organization):
- Organization self-registration control (default: disabled)
- Site name customization
- Support email configuration

**Organization-specific settings**:
- User invitation toggle
- SAML feature toggle
- OAuth/OIDC feature toggle
- SMTP configuration (encrypted credentials)
- Rate limits per scope (auth, oauth, saml, api)

## Rate Limiting

Hierarchical, per-organization rate limiting to prevent abuse:

- **Scopes**: `auth` (login & password flows), `oauth` (authorization & token), `saml` (SSO/SLO), `api` (Management API)
- **Fixed 60-second window** per scope via ETS-backed counter strategy (Hammer)
- **Quotas** (super admin only) set upper bounds
- **Org limits** (org admins) can lower quotas
- **HTTP 429** responses when exceeded
- **In-memory caching** for performance with PubSub invalidation

## Token Management

- **JWT issuance** via Guardian with RS256 signing
- **Access tokens** for API authentication (configurable lifetime)
- **ID tokens** for OIDC claims with standard scopes (openid, profile, email)
- **Refresh tokens** for long-lived sessions
- **Personal Access Tokens** for user-specific automation with scoped permissions

## SAML Implementation

- **RSA-SHA256 with XMLDSig** for assertion signing
- **X509 library** for certificate management
- **Self-signed certificate generation** via web UI or API
- **Certificate activation workflow** for key rotation
- **Metadata endpoint** per organization (`/:org_slug/saml/metadata`)
- **HTTP-Redirect and HTTP-POST** bindings supported
- **Configurable attribute mapping** per service provider

## Operational Characteristics

| Aspect | Characteristic |
| --- | --- |
| **Stateless Web Layer** | Horizontal scaling; no sticky sessions required |
| **Token Storage** | DB for refresh / access (revocation / auditing); signed JWT for presentation |
| **Caching** | ETS + PubSub invalidation for configuration & rate limits |
| **Metrics** | Prometheus exporter (HTTP, DB, VM, business metrics on port 9568) |
| **Clustering** | Optional (Kubernetes DNS via libcluster) for PubSub fanout & distribution |
| **Database** | MySQL 8.0+ with Ecto migrations and connection pooling |

## Next Steps

- **[Getting Started](Getting-Started)** - Install and configure your first org
- **[Management API](Management-API)** - Explore programmatic access
- **[Operations](Operations)** - Deploy to production
- **[Security](Security)** - Understand security controls and hardening
- **[Roadmap](Roadmap)** - See planned features and improvements
