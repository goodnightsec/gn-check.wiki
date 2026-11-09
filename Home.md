# Administration guide

This guide covers deploying and operating Goodnight Check. For endpoint-level details,
see the [API reference](https://github.com/goodnightsec/gn-check/blob/main/docs/API.md); for design rationale and security boundaries, see
[Architecture](https://github.com/goodnightsec/gn-check/blob/main/docs/ARCHITECTURE.md).

`docs/admin/` in the repository is the **source of truth**. GitHub Actions publishes these files to
the [GitHub wiki](https://github.com/goodnightsec/gn-check/wiki) on every push to `main`
and on every `v*` version tag. Edit the Markdown in a pull request; do not edit the wiki in the
GitHub UI.

> [!IMPORTANT]
> The schema baseline is frozen. From that point onward, schema changes ship as new numbered
> migrations that apply forward on an existing database. If this binary is older than the database
> it is pointed at, startup refuses to run — use that newer release. Move portable data with
> template/template-set exports and scan bundles.

## Chapters

- [Deployment](Deployment) — requirements, Docker Compose, published images, production
- [Configuration](Configuration) — environment variables
- [Authentication](Authentication) — OIDC/BFF, sessions, service accounts, mTLS
- [First-run bootstrap](First-run-bootstrap)
- [Operations](Operations) — targets, templates, policies, schedules, scanner fleet, scan email
- [Findings and data](Findings-and-data) — lifecycle, exports, audit, backups, upgrades
- [Troubleshooting](Troubleshooting)

### Single sign-on

- [Keycloak](SSO-Keycloak) — production realm, client, groups, OIDC settings, role check
- [Okta](SSO-Okta) — OIDC application, groups claim, OIDC settings, role check
