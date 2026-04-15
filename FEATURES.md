# Features

This file tracks the current planning and implementation queue for the standards-first development cycle.

## Completed

- `US-001` Skill manifest v0 schema and validation fixtures
- `US-002` Trust, permissions, and policy primitives
- `US-003` Registry and package lifecycle foundations
- `US-004` Project context pack for autonomous coding sessions

## Ready Now

- No open stories remain in the current cycle.

## Context Pack Definition

- `PROJECT_INSTRUCTIONS.md` is the startup contract for autonomous sessions.
- `README.md` is the discovery index that links every canonical planning artifact in startup order.
- `VISION.md`, `PRD.md`, `SPEC.md`, `TRUST_MODEL.md`, `POLICY_MODEL.md`, `REGISTRY_MODEL.md`, and `IMPLEMENTATION_PLAN.md` remain the source-of-truth docs for terminology and boundaries.
- `prd.json` and `progress.txt` carry execution state and cumulative learnings rather than product definitions.

## Next Cycle Direction

- scaffold validation tooling against `spec/skill-manifest.schema.json`
- scaffold registry publish and resolve flows against `REGISTRY_MODEL.md`
- keep runtime execution work out of scope until registry and package validation foundations are implemented
- preserve the canonical startup context order in `PROJECT_INSTRUCTIONS.md` and mirror that index from `README.md` as new planning artifacts are added
