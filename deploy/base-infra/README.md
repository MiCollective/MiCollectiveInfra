# MiCollective Base Infrastructure

**Reusable Docker Compose infrastructure stack for MiCollective applications.**

## Overview

This repository provides the foundational infrastructure services (PostgreSQL, Redis) required by MiCollective applications (MiCura, MiImports, etc.).

### Architecture Principle

**Separation of Concerns:**
- **This repo:** Infrastructure services (databases, caches)
- **Application repos:** Application code and deployment configs
- **Communication:** Applications connect via shared Docker network

### Services Provided

#### Core Services (All Environments)
- **PostgreSQL 17** (with pgvector extension) - Primary database
- **Redis 7** - Caching and session store

#### Development-Only Services
- **pgAdmin 4** - PostgreSQL management UI (port 5050)
- **redis-commander** - Redis management UI (port 8081)

---

## Environment Separation

### Development (`base-infra.dev.compose.yml`)
- ✅ Ports exposed for local access
- ✅ Management UIs included
- ✅ Simple passwords acceptable
- ✅ Data volumes for persistence

### Test (`base-infra.test.compose.yml`)
- ❌ NO ports exposed (internal network only)
- ❌ NO management UIs
- ✅ Vault-sourced passwords required
- ✅ Production-like configuration

### Production (`base-infra.prod.compose.yml`)
- ❌ NO ports exposed (internal network only)
- ❌ NO management UIs
- ✅ Vault-sourced passwords MANDATORY
- ✅ Resource limits enforced
- ✅ Hardened authentication (scram-sha-256)
- ✅ Redis persistence configured

---

## Quick Start

### 1. Clone Repository

```bash
git clone <REPO_URL> C:\repos\micollective\MiCollectiveInfra
cd C:\repos\micollective\MiCollectiveInfra\deploy\base-infra
```

### 2. Create Environment File

```bash
# Development
cp ../env-templates/base-infra.dev.env.template .env
# Edit .env with your passwords
```

### 3. Start Infrastructure

```bash
# Development
docker-compose -f base-infra.dev.compose.yml --env-file .env up -d

# Test
docker-compose -f base-infra.test.compose.yml --env-file .env up -d

# Production
docker-compose -f base-infra.prod.compose.yml --env-file .env up -d
```

### 4. Verify Services

```bash
# Check running containers
docker ps

# Check logs
docker logs micollective-postgres-dev
docker logs micollective-redis-dev

# Access management UIs (dev only)
# pgAdmin: http://localhost:5050
# redis-commander: http://localhost:8081
```

---

## Connecting MiCollective Applications

### Network Requirements

Applications MUST join the `micollective-internal` network:

```yaml
# In your application's compose file
services:
  your-app:
    image: registry.micollective.se/micura/api:latest
    networks:
      - micollective-internal

networks:
  micollective-internal:
    external: true
    name: micollective-internal
```

### Connection Strings

**PostgreSQL:**
```
Host=micollective-postgres-dev;Port=5432;Database=micollective_dev;Username=postgres;Password=<from-env>
```

**Redis:**
```
micollective-redis-dev:6379,password=<from-env>
```

**Environment-Specific Hostnames:**
- Dev: `micollective-postgres-dev`, `micollective-redis-dev`
- Test: `micollective-postgres-test`, `micollective-redis-test`
- Prod: `micollective-postgres-prod`, `micollective-redis-prod`

---

## Security Practices

### ✅ DO

- ✅ Use Vault for test/production passwords
- ✅ Never commit `.env` files to git
- ✅ Use strong passwords (32+ characters)
- ✅ Rotate passwords regularly
- ✅ Use scoped database users per application
- ✅ Enable PostgreSQL RLS in application code

### ❌ DON'T

- ❌ Use default passwords in production
- ❌ Expose ports in test/production
- ❌ Store passwords in compose files
- ❌ Share passwords between environments
- ❌ Use same credentials for multiple apps

### Vault Integration (Production)

```bash
# Retrieve PostgreSQL password from Vault
export POSTGRES_PASSWORD=$(vault kv get -field=password secret/micollective/prod/postgres)

# Retrieve Redis password from Vault
export REDIS_PASSWORD=$(vault kv get -field=password secret/micollective/prod/redis)

# Start with Vault-sourced secrets
docker-compose -f base-infra.prod.compose.yml up -d
```

---

## Volume Management

### Data Persistence

All environments use named volumes for persistence:

- `postgres-data` - PostgreSQL data directory
- `redis-data` - Redis persistence
- `pgadmin-data` - pgAdmin settings (dev only)

### Backup

```bash
# Backup PostgreSQL
docker exec micollective-postgres-dev pg_dump -U postgres micollective_dev > backup.sql

# Backup Redis
docker exec micollective-redis-dev redis-cli --rdb /data/backup.rdb
docker cp micollective-redis-dev:/data/backup.rdb ./backup.rdb
```

### Restore

```bash
# Restore PostgreSQL
docker exec -i micollective-postgres-dev psql -U postgres micollective_dev < backup.sql

# Restore Redis
docker cp ./backup.rdb micollective-redis-dev:/data/dump.rdb
docker restart micollective-redis-dev
```

---

## Troubleshooting

### PostgreSQL Connection Refused

```bash
# Check if container is running
docker ps | grep postgres

# Check logs
docker logs micollective-postgres-dev

# Verify network
docker network inspect micollective-internal
```

### Redis Authentication Failed

```bash
# Test Redis connection
docker exec micollective-redis-dev redis-cli -a <password> ping
# Expected: PONG

# Check password in env file
cat .env | grep REDIS_PASSWORD
```

### Network Not Found

```bash
# Create network manually
docker network create micollective-internal
```

---

## Maintenance

### Updating Images

```bash
# Pull latest images
docker-compose -f base-infra.dev.compose.yml pull

# Recreate containers
docker-compose -f base-infra.dev.compose.yml up -d --force-recreate
```

### Health Checks

```bash
# PostgreSQL health
docker exec micollective-postgres-dev pg_isready -U postgres

# Redis health
docker exec micollective-redis-dev redis-cli -a <password> ping
```

---

## Architecture Decision Records

### Why Separate Infrastructure Repo?

1. **Reusability** - Multiple applications (MiCura, MiImports) share same infra
2. **Version Control** - Infrastructure changes tracked independently
3. **Environment Parity** - Same infra config across dev/test/prod
4. **Security** - Centralized secret management

### Why No Vault in Compose?

- Vault is an external service (not containerized)
- Secrets MUST be retrieved before `docker-compose up`
- Prevents accidental secret exposure in compose files

### Why Internal Network Only (Test/Prod)?

- **Defense in Depth** - No external database access
- **Attack Surface Reduction** - Only application containers can connect
- **Compliance** - Meets security audit requirements

---

## Related Documentation

- [MiCura Deployment Guide](https://github.com/MiCollective/micura/blob/main/deploy/README.md)
- [MiImports Deployment Guide](https://github.com/MiCollective/miimports/blob/main/deploy/README.md)
- [Vault Secrets Management](https://github.com/MiCollective/micura/blob/main/deploy/VAULT_SECRETS.md)

---

## Support

For issues or questions:
- Open issue in this repository
- Contact DevOps team
- See main MiCollective documentation

---

**License:** MIT  
**Maintained by:** MiCollective DevOps Team
