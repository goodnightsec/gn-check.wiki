# Administration guide

This guide covers deploying and operating Nuclei Security Center (NSC). For endpoint-level details,
see the [API reference](https://github.com/Nikolasel/nuclei-security-center/blob/main/docs/API.md); for design rationale and security boundaries, see
[Architecture](https://github.com/Nikolasel/nuclei-security-center/blob/main/docs/ARCHITECTURE.md).

`docs/admin/` in the repository is the **source of truth**. GitHub Actions publishes these files to
the [GitHub wiki](https://github.com/Nikolasel/nuclei-security-center/wiki) on every push to `main`
and on every `v*` version tag. Edit the Markdown in a pull request; do not edit the wiki in the
GitHub UI.

> [!IMPORTANT]
> Beta deployments start from an **empty Postgres database**. Alpha databases are not upgradeable to
> beta: the schema baseline was frozen at the alpha→beta boundary, so back up any data you need to
> retain, deploy with a new empty database, and move portable data with template/template-set exports
> and scan bundles. The backend rejects an unsupported migration history at startup instead of
> attempting a partial upgrade. From beta onward, schema changes ship as new numbered migrations that
> apply forward on an existing database.

## Chapters

- [Deployment](Deployment) — requirements, Docker Compose, published images, production
- [Configuration](Configuration) — environment variables
- [Authentication](Authentication) — OIDC/BFF, sessions, service accounts, mTLS
- [First-run bootstrap](First-run-bootstrap)
- [Operations](Operations) — targets, templates, policies, schedules, scanner fleet, scan email
- [Findings and data](Findings-and-data) — lifecycle, exports, audit, backups, upgrades
- [Troubleshooting](Troubleshooting)
