# Fullstack React + Fastify + Postgres Template

Starter repository for a fullstack app with:
- `web`: React + Vite frontend served via Nginx
- `api`: Fastify + Prisma backend for PostgreSQL
- `.github/workflows/deploy.yml`: container build and deployment workflow

Tiny edit.

## Skill Manifest Spec

This repo also contains the v0 Skill manifest contract used for autonomous-agent package planning:

- Canonical schema: [spec/skill-manifest.schema.json](/Users/agentwit/Documents/code/agent-skills-market/spec/skill-manifest.schema.json)
- Spec notes: [SPEC.md](/Users/agentwit/Documents/code/agent-skills-market/SPEC.md)
- Trust model: [TRUST_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/TRUST_MODEL.md)
- Policy model: [POLICY_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/POLICY_MODEL.md)
- Registry model: [REGISTRY_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/REGISTRY_MODEL.md)
- Implementation sequence: [IMPLEMENTATION_PLAN.md](/Users/agentwit/Documents/code/agent-skills-market/IMPLEMENTATION_PLAN.md)
- Validation fixtures: [spec/fixtures/valid/hello-world.manifest.json](/Users/agentwit/Documents/code/agent-skills-market/spec/fixtures/valid/hello-world.manifest.json) and [spec/fixtures/invalid/missing-auth.manifest.json](/Users/agentwit/Documents/code/agent-skills-market/spec/fixtures/invalid/missing-auth.manifest.json)

## Project structure
```
.
├─ web/
├─ api/
├─ .github/workflows/deploy.yml
├─ deploy.config.example.yml
└─ README.md
```

## Quick start

### Web
```bash
cd web
npm install
npm run dev
```

### API
```bash
cd api
npm install
npm run dev
```

`npm run dev` now uses a local SQLite database at `api/prisma/dev.db`.

If you want to run API dev against PostgreSQL instead:
```bash
cd api
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/app"
npm run prisma:generate
npm run dev:postgres
```

## API endpoints
- `GET /health`
- `GET /db/health`
