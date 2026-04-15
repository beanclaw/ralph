# Project Instructions

This file defines the canonical startup context for autonomous coding sessions in this repository.

## Load Order

Read these files before making implementation decisions:

1. `README.md`
2. `VISION.md`
3. `PRD.md`
4. `SPEC.md`
5. `TRUST_MODEL.md`
6. `POLICY_MODEL.md`
7. `REGISTRY_MODEL.md`
8. `IMPLEMENTATION_PLAN.md`
9. `FEATURES.md`
10. `prd.json`
11. `progress.txt`

## Purpose Of Each File

- `README.md`: repository entry point and link index for canonical planning artifacts
- `VISION.md`: product intent, boundaries, and success criteria for the open Skill package standard
- `PRD.md`: human-readable product requirements and story queue for the current implementation cycle
- `SPEC.md`: canonical manifest schema contract and validation guidance
- `TRUST_MODEL.md`: trust layers and verification boundaries
- `POLICY_MODEL.md`: publish, install, and execute policy primitives
- `REGISTRY_MODEL.md`: package-centric registry domain model and lifecycle boundaries
- `IMPLEMENTATION_PLAN.md`: sequencing for implementation work across planning and scaffolding phases
- `FEATURES.md`: current queue and status view for planned work
- `prd.json`: machine-readable source for branch name, story priority, and pass state
- `progress.txt`: cumulative execution log and codebase patterns discovered during implementation

## Working Rules

- Treat the markdown documents above as the human-readable source of truth for terminology and boundaries.
- Treat `prd.json` as the machine-readable execution plan used to pick the next story.
- Treat `README.md` as the discovery index for the context pack, but not as a replacement for the canonical model documents.
- Keep registry concerns separate from installation and execution runtime concerns.
- Keep open-standard metadata separate from hosted verification, approval, and enterprise policy features.
- Update `FEATURES.md`, `prd.json`, and `progress.txt` when story status changes.
