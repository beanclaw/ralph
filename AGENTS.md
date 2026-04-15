# Agent Notes

## Canonical Context

- Start each autonomous session with `PROJECT_INSTRUCTIONS.md`, then load the canonical docs it lists in order.
- Use the markdown planning docs for terminology and boundaries, and use `prd.json` only for branch and story execution state.

## Repo Patterns

- Keep canonical planning artifacts at the repo root and cross-link them from `README.md`.
- Use `PROJECT_INSTRUCTIONS.md` for the authoritative load order and keep `README.md` as the lightweight index into that context pack.
- Split planning concerns into single-purpose docs: manifest spec, trust model, policy model, registry model, implementation plan, and feature queue.
- Preserve the standards-first boundary: registry covers immutable package storage and metadata resolution, while installation and execution remain outside registry scope.
