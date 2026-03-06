# MiCollective Infrastructure

**Centralized infrastructure services for MiCollective applications.**

## Purpose

This repository provides reusable Docker Compose templates for infrastructure services shared across MiCollective applications (MiCura, MiImports, etc.).

## What's Included

- **PostgreSQL 17** with pgvector extension
- **Redis 7** for caching and sessions
- **Development tools** (pgAdmin, redis-commander)
- **Environment-specific configs** (dev, test, prod)

## Quick Links

- [Base Infrastructure Documentation](./deploy/base-infra/README.md)
- [Environment Templates](./deploy/env-templates/)

## Getting Started

```bash
# Navigate to base infrastructure
cd deploy/base-infra

# Copy environment template
cp ../env-templates/base-infra.dev.env.template .env

# Edit .env with your passwords
nano .env

# Start infrastructure
docker-compose -f base-infra.dev.compose.yml --env-file .env up -d
```

## Architecture

```
┌─────────────────────────────────────────────┐
│   MiCollective Applications (External)     │
│   - MiCura                                  │
│   - MiImports                               │
└─────────────────┬───────────────────────────┘
                  │
                  │ connects via
                  │ micollective-internal network
                  │
┌─────────────────▼───────────────────────────┐
│   MiCollectiveInfra (This Repo)            │
│   ┌─────────────────────────────────────┐  │
│   │ PostgreSQL 17 (pgvector)            │  │
│   │ - Dev:  port 5432 exposed           │  │
│   │ - Test: internal only               │  │
│   │ - Prod: internal only               │  │
│   └─────────────────────────────────────┘  │
│   ┌─────────────────────────────────────┐  │
│   │ Redis 7                             │  │
│   │ - Dev:  port 6379 exposed           │  │
│   │ - Test: internal only               │  │
│   │ - Prod: internal only               │  │
│   └─────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

## Security

- ✅ No Vault in compose (external service)
- ✅ Secrets via env files (never committed)
- ✅ No ports exposed in test/prod
- ✅ Internal network isolation
- ✅ Hardened authentication in production

See [Base Infrastructure README](./deploy/base-infra/README.md) for security best practices.

## Repository Structure

```
MiCollectiveInfra/
├── deploy/
│   ├── base-infra/
│   │   ├── base-infra.dev.compose.yml
│   │   ├── base-infra.test.compose.yml
│   │   ├── base-infra.prod.compose.yml
│   │   └── README.md
│   └── env-templates/
│       ├── base-infra.dev.env.template
│       ├── base-infra.test.env.template
│       └── base-infra.prod.env.template
├── .gitignore
└── README.md (this file)
```

## Contributing

This repository follows minimal change principles:

1. **No multi-line PowerShell commands**
2. **Security-first** (no secrets in git)
3. **Environment separation** (dev/test/prod)
4. **External Vault** (not containerized)

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

## License

MIT

---

**Maintained by:** MiCollective DevOps Team
