# Authify Wiki

Authify is a multi-tenant identity provider built with Elixir and Phoenix that delivers OAuth2/OIDC and SAML 2.0 to every tenant from a single deployment. This wiki breaks the project into focused guides so the main repository README can stay concise.

## Quick Links

- [Getting Started](Getting-Started) – prerequisites, local setup, first-tenant bootstrap
- [Architecture](Architecture) – multi-tenant model, protocols, core components
- [Management API](Management-API) – versioning, scopes, request examples
- [Operations](Operations) – deployment targets, metrics, backups, scaling
- [Security](Security) – hardening checklist, responsible disclosure, roadmap items
- [Roadmap](Roadmap) – priorities, completed work, planned initiatives
- [User’s Guide](User-Guide) – sign-in, MFA, dashboard, and self-service basics

## Audience Map

| Audience                | Start Here              | Why |
|-------------------------|-------------------------|-----|
| New integrators         | [Getting Started](Getting-Started) | Install, configure, and launch your first org in minutes. |
| Protocol implementers   | [Architecture](Architecture) | Understand flows, data isolation, and component boundaries. |
| Platform operators      | [Operations](Operations) | Reference deployment matrices, observability, and recovery. |
| Security reviewers      | [Security](Security) | Review controls, disclosure process, and upcoming work. |
| API consumers           | [Management API](Management-API) | Authenticate, discover scopes, and explore OpenAPI docs. |
| Contributors            | [CONTRIBUTING.md](https://github.com/authify/authify/blob/main/CONTRIBUTING.md) | Follow workflow, testing, and documentation requirements. |

## Repository Overview

- **Source code**: [authify/authify](https://github.com/authify/authify)
- **Wiki**: This space – canonical home for extended documentation
- **Issue tracker**: [GitHub Issues](https://github.com/authify/authify/issues)
- **Discussions**: [GitHub Discussions](https://github.com/authify/authify/discussions)

> Looking for the quick-start snippet? It now lives in [Getting Started](Getting-Started). The root README links back to this wiki for deeper context.
