# Skill Manifest Spec

This repository now defines the canonical v0 Skill manifest contract in [spec/skill-manifest.schema.json](/Users/agentwit/Documents/code/agent-skills-market/spec/skill-manifest.schema.json).

## Scope

The v0 schema is the machine-readable baseline for portable Skill packages. It requires these top-level sections:

- `metadata`
- `interface`
- `execution`
- `auth`
- `permissions`
- `sideEffects`
- `integrity`
- `testing`

The schema is intentionally strict at the document level. Top-level and nested objects use `additionalProperties: false` where the contract needs deterministic parsing, so manifest authors cannot silently invent fields that tooling ignores.

## Validation Fixtures

Reference fixtures live alongside the schema:

- Valid fixture: [spec/fixtures/valid/hello-world.manifest.json](/Users/agentwit/Documents/code/agent-skills-market/spec/fixtures/valid/hello-world.manifest.json)
- Invalid fixture: [spec/fixtures/invalid/missing-auth.manifest.json](/Users/agentwit/Documents/code/agent-skills-market/spec/fixtures/invalid/missing-auth.manifest.json)

These fixtures are intended for validator smoke tests:

- The valid fixture should pass JSON Schema validation unchanged.
- The invalid fixture should fail because it omits the required `auth` section.

## Schema-Level vs Package-Level Validation

Schema-level validation answers: "Does this manifest conform to the v0 document contract?"

It covers structural guarantees such as required sections, field types, enums, and basic string formats.

Package-level validation answers: "Is this Skill package complete and publishable?"

That broader validation happens outside JSON Schema and includes checks such as:

- Whether `execution.entry` actually exists in the package archive
- Whether referenced testing fixtures are present on disk
- Whether the declared digest matches the packaged artifact
- Whether publisher identity and policy requirements are satisfied

The split is deliberate. JSON Schema keeps manifest parsing deterministic, while package-level validation enforces artifact, registry, and trust rules that depend on files, signatures, or external policy state.

## Trust And Policy References

Manifest validation is only one part of the v0 package contract. The implementation-ready trust and policy primitives live in these companion docs:

- [TRUST_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/TRUST_MODEL.md): trust layers for publisher identity, artifact integrity, execution safety, observability, and reputation
- [POLICY_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/POLICY_MODEL.md): publish-time, install-time, and execute-time policy checkpoints plus canonical permission and side-effect classes

These documents define how portable manifest fields map to future registry and runtime enforcement without turning hosted verification or enterprise policy into mandatory schema fields.

## Registry References

Manifest validation is intentionally narrower than registry behavior. The canonical registry and lifecycle guidance now lives in:

- [REGISTRY_MODEL.md](/Users/agentwit/Documents/code/agent-skills-market/REGISTRY_MODEL.md): namespace, publisher, package, and version entities plus immutable publish and resolution flows
- [IMPLEMENTATION_PLAN.md](/Users/agentwit/Documents/code/agent-skills-market/IMPLEMENTATION_PLAN.md): implementation sequencing that places registry scaffolding after manifest, trust, and policy foundations

These references keep schema validation focused on document correctness while the registry model defines package storage, indexing, and metadata resolution responsibilities.
