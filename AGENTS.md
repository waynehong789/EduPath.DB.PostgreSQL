# EduPath PostgreSQL infrastructure — Codex guidance

This repository owns local PostgreSQL Docker infrastructure and future AWS database infrastructure (configuration, security, networking and operations). **Do not** maintain business Prisma schema, migrations, seed or API data-access code here; these belong to `EduPath.Api.Node`.

- Local dev PostgreSQL was previously accessed from host as `127.0.0.1:5433`; verify current compose/environment.
- Protect volumes: never run destructive reset/down -v or drop databases without explicit approval and backup.
- RDS production plans should use private subnets, restricted security groups, encryption, backups and secrets management.
- Prefer economical Sydney (`ap-southeast-2`) development configurations, but never assume Free Tier eligibility.
- Document any changes affecting API connection strings, PostgreSQL version, users or ports.
- Run available validation and report actual outcomes.
