# Vision

The project defines an open, implementation-ready Skill package standard for autonomous coding agents.

## Product Direction

The first cycle is standards-first. The goal is to remove ambiguity before runtime or registry code expands:

- a canonical manifest contract for portable Skill packages
- explicit trust and policy primitives that can map to code without reinvention
- a narrow registry model focused on immutable package storage, indexing, and metadata resolution
- a stable startup context pack so future agent sessions can begin implementation immediately

## Core Boundaries

- The portable standard describes package metadata, not hosted trust products.
- The registry resolves package metadata and artifacts, not runtime execution.
- Policy primitives define inputs and checkpoints, not enterprise workflow UX.
- Runtime orchestration, tenant-specific approval systems, and reputation overlays are out of scope for this cycle.

## Success Criteria

This cycle succeeds when future coding sessions can load the canonical docs, pick up the next story from `prd.json`, and implement features without another round of product-definition work.
