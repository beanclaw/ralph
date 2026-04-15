# Agent Skills Market

This repository is the standards-first planning and implementation scaffold for an open Skill package ecosystem for autonomous coding agents.

## Start Here

Autonomous sessions should begin with [PROJECT_INSTRUCTIONS.md](/Users/agentwit/documents/code/agent-skills-market/PROJECT_INSTRUCTIONS.md), then load the canonical docs in the listed order.

The current context pack is:

1. [README.md](/Users/agentwit/documents/code/agent-skills-market/README.md)
2. [VISION.md](/Users/agentwit/documents/code/agent-skills-market/VISION.md)
3. [PRD.md](/Users/agentwit/documents/code/agent-skills-market/PRD.md)
4. [SPEC.md](/Users/agentwit/documents/code/agent-skills-market/SPEC.md)
5. [TRUST_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/TRUST_MODEL.md)
6. [POLICY_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/POLICY_MODEL.md)
7. [REGISTRY_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/REGISTRY_MODEL.md)
8. [IMPLEMENTATION_PLAN.md](/Users/agentwit/documents/code/agent-skills-market/IMPLEMENTATION_PLAN.md)
9. [FEATURES.md](/Users/agentwit/documents/code/agent-skills-market/FEATURES.md)
10. [prd.json](/Users/agentwit/documents/code/agent-skills-market/prd.json)
11. [progress.txt](/Users/agentwit/documents/code/agent-skills-market/progress.txt)

## Canonical Planning Artifacts

- [VISION.md](/Users/agentwit/documents/code/agent-skills-market/VISION.md): product intent, standards-first boundaries, and success criteria
- [PRD.md](/Users/agentwit/documents/code/agent-skills-market/PRD.md): human-readable requirements and story queue for the current cycle
- [SPEC.md](/Users/agentwit/documents/code/agent-skills-market/SPEC.md): Skill manifest v0 contract and validation guidance
- [TRUST_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/TRUST_MODEL.md): trust layers for identity, integrity, execution safety, observability, and reputation
- [POLICY_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/POLICY_MODEL.md): publish, install, and execute checkpoints plus permission and side-effect primitives
- [REGISTRY_MODEL.md](/Users/agentwit/documents/code/agent-skills-market/REGISTRY_MODEL.md): package-centric registry entities and immutable package lifecycle
- [IMPLEMENTATION_PLAN.md](/Users/agentwit/documents/code/agent-skills-market/IMPLEMENTATION_PLAN.md): sequencing for implementation work after planning is settled
- [FEATURES.md](/Users/agentwit/documents/code/agent-skills-market/FEATURES.md): queue snapshot for the current development cycle

## Manifest And Fixtures

- Canonical schema: [spec/skill-manifest.schema.json](/Users/agentwit/documents/code/agent-skills-market/spec/skill-manifest.schema.json)
- Valid fixture: [spec/fixtures/valid/hello-world.manifest.json](/Users/agentwit/documents/code/agent-skills-market/spec/fixtures/valid/hello-world.manifest.json)
- Invalid fixture: [spec/fixtures/invalid/missing-auth.manifest.json](/Users/agentwit/documents/code/agent-skills-market/spec/fixtures/invalid/missing-auth.manifest.json)

Schema validation stays focused on deterministic document structure. Package completeness, registry authorization, and trust-policy checks are defined in the companion canonical docs rather than in the JSON Schema itself.

## Repo Layout

```text
.
├─ api/
├─ web/
├─ spec/
│  ├─ fixtures/
│  └─ skill-manifest.schema.json
├─ README.md
├─ VISION.md
├─ PRD.md
├─ SPEC.md
├─ TRUST_MODEL.md
├─ POLICY_MODEL.md
├─ REGISTRY_MODEL.md
├─ IMPLEMENTATION_PLAN.md
├─ FEATURES.md
├─ PROJECT_INSTRUCTIONS.md
├─ prd.json
└─ progress.txt
```

## App Scaffold

The repository still includes the underlying fullstack starter app:

- `web`: React + Vite frontend
- `api`: Fastify + Prisma backend
- `.github/workflows/deploy.yml`: container build and deployment workflow

### Quick Start

```bash
cd web
npm install
npm run dev
```

```bash
cd api
npm install
npm run dev
```

`api` development defaults to SQLite at `api/prisma/dev.db`. To run the API against PostgreSQL instead:

```bash
cd api
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/app"
npm run prisma:generate
npm run dev:postgres
```
