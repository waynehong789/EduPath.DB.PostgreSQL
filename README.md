# EduPath.DB.PostgreSQL — PostgreSQL infrastructure only

This repository is responsible for **database infrastructure and operations**, not business schema or data-access code. It does not contain Prisma, seed code, question banks or question-generation skills.

## What's here

- `docker-compose.yml`: local PostgreSQL 16 for development.
- `.env.example`: local database settings (copy to `.env`; do not commit it).
- This README: operational boundary and AWS deployment considerations.

## Local PostgreSQL

```bash
cp .env.example .env
docker compose up -d postgres
docker compose ps
```

Then work in **EduPath.Api.Node** to run `npm install`, `npm run db:migrate -- --name init` (fresh DB only), `npm run db:seed` and start the API. The API holds `prisma/schema.prisma` and the committed migration history; it uses `DATABASE_URL` from **its own** `.env`.

## AWS RDS PostgreSQL

Infrastructure here may be extended with reviewed IaC for VPC subnet groups, parameter groups, RDS instances, backups, monitoring, security groups, secrets and alarms. Do not store passwords or state secrets in Git.

- Use private RDS access and least-privilege network rules.
- Schedule backups and test restore procedures.
- Apply business migrations from **EduPath.Api.Node** using a controlled migration job with connectivity to RDS, before rolling out incompatible API changes.
- Updating this infrastructure repository does **not** change application tables.

A physical PostgreSQL instance can later host distinct logical databases for independently owned microservices, but a service should not directly mutate another service's tables.
