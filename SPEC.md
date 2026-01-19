# Playground System Specification

A multi-project monorepo enabling rapid implementation and deployment of experimental ideas.

## 1. Introduction & Goals

**Purpose:** Provide a frictionless environment to spin up new projects quickly without infrastructure overhead.

**Goals:**
- Minimal setup time for new projects
- Consistent deployment pipeline across all projects
- Flexible technology choices per project
- Automatic preview environments per branch

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        playground/                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ project1 │  │ project2 │  │ project3 │  │   ...    │        │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │
└───────┼─────────────┼─────────────┼─────────────┼───────────────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │    Coolify     │
                    │  (Self-hosted) │
                    └───────┬────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ project1 │  │ project2 │  │ project3 │
        │   db     │  │   db     │  │   db     │
        └──────────┘  └──────────┘  └──────────┘
              │             │             │
              └─────────────┴─────────────┘
                            │
                            ▼
                  ┌──────────────────┐
                  │  PostgreSQL      │
                  │  (Azure)         │
                  └──────────────────┘
```

## 3. Repository Structure

```
playground/
├── SPEC.md
├── project1/
│   ├── Dockerfile          # Required for deployment
│   ├── docker-compose.yml  # Optional, for local dev
│   └── ...                 # Freeform structure
├── project2/
│   ├── Dockerfile
│   └── ...
└── projectN/
    └── ...
```

**Rules:**
- Each project lives in `./projectname/` (lowercase, alphanumeric + hyphens)
- Each project must have a `Dockerfile` at its root
- Internal structure is freeform (choose your own stack)

## 4. Database Strategy

**Provider:** Single Azure PostgreSQL instance

**Per-Project Isolation:**
- Each project gets its own logical database
- Database name matches project directory name
- Connection string provided via `DATABASE_URL` environment variable

**Migrations:**
- Per-project tool choice (Prisma, Drizzle, raw SQL, etc.)
- Run migrations as part of deployment or container startup
- No shared migration orchestration

**Connection String Format:**
```
DATABASE_URL=postgresql://user:password@host:5432/projectname
```

## 5. Deployment Pipeline

**Platform:** Coolify (self-hosted PaaS)

**Trigger:** Auto-deploy on push to any branch

**Process:**
1. Push to `playground` repository
2. Coolify detects changes in `./projectname/`
3. Builds Docker image from `./projectname/Dockerfile`
4. Creates/updates database if needed
5. Injects `DATABASE_URL` and other env vars
6. Deploys container
7. Routes traffic via URL scheme

**CI/CD:**
- No mandatory CI checks
- Auto-deploy on push
- Optional: add project-specific GitHub Actions if needed

**Infrastructure Path:**
| Environment | Platform |
|-------------|----------|
| Local/Test  | Docker Compose |
| Production  | Coolify → Azure AKS (future) |

## 6. URL Scheme & Routing

**Pattern:**
```
{branch}.{project}.playground.example.com
```

**Examples:**
- `main.myapp.playground.example.com` - main branch
- `feature-auth.myapp.playground.example.com` - feature branch
- `main.api-service.playground.example.com` - different project

**Access Control:** Public by default (no authentication layer)

## 7. Environment Variables

**Auto-Injected:**
| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string for project's database |

**Custom Variables:**
- Managed through Coolify's environment variables UI
- Scoped per project
- Supports secrets (encrypted storage)

**Best Practices:**
- Never commit secrets to repository
- Use Coolify UI for all sensitive configuration
- Document required env vars in project README

## 8. Adding a New Project

### Step-by-Step

1. **Create project directory**
   ```bash
   mkdir ./myproject
   cd ./myproject
   ```

2. **Initialize your project** (any stack)
   ```bash
   # Examples:
   npm init         # Node.js
   cargo init       # Rust
   go mod init      # Go
   ```

3. **Create Dockerfile**
   ```dockerfile
   # Example for Node.js
   FROM node:20-alpine
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci --production
   COPY . .
   EXPOSE 3000
   CMD ["node", "index.js"]
   ```

4. **Configure in Coolify**
   - Add new application
   - Point to `playground` repo, subdirectory `./myproject`
   - Set build context to project directory
   - Configure domain: `*.myproject.playground.example.com`

5. **Set environment variables in Coolify**
   - `DATABASE_URL` is auto-injected
   - Add any project-specific variables

6. **Push and deploy**
   ```bash
   git add ./myproject
   git commit -m "Add myproject"
   git push
   ```

7. **Access your project**
   ```
   https://main.myproject.playground.example.com
   ```

### Checklist for New Projects

- [ ] Directory created at `./projectname/`
- [ ] `Dockerfile` present at project root
- [ ] Application listens on port defined in Dockerfile `EXPOSE`
- [ ] Database migrations run on startup (if applicable)
- [ ] Coolify application configured
- [ ] Domain routing configured

## 9. Future Considerations

### Azure AKS Migration
- Current: Coolify on single VM
- Future: Migrate to Azure Kubernetes Service for scale
- Projects remain unchanged (Docker-based)
- Update Coolify to deploy to AKS cluster

### Monitoring (Out of Scope)
- Not implemented in initial version
- Future options: Prometheus, Grafana, Azure Monitor
- Consider per-project opt-in monitoring

### Potential Enhancements
- Shared services (Redis, S3-compatible storage)
- Project templates/scaffolding
- Automated database backups
- Cost allocation per project
