# Trust Model

This document defines the implementation-ready trust primitives for Skill package publishing, installation, and execution in v0.

## Goals

- Keep the portable Skill standard explicit and machine-readable.
- Separate package metadata from hosted verification and enterprise policy products.
- Define trust layers that can later map to manifest enums, registry checks, and runtime enforcement hooks.

## Trust Layers

Trust is evaluated across five independent layers. A package may satisfy one layer and still fail another.

### 1. Publisher Identity

Question: who claims authorship of this package version?

Open-standard surfaces:

- `metadata.publisher`: declared publisher slug or namespace owner
- `metadata.homepage` and `metadata.repository`: optional discovery links
- `integrity.signature`: optional signing metadata for portable verification

Verification expectations:

- The publisher namespace must exist in the registry.
- The publisher must be authorized to publish to the package namespace.
- If signing is used, the signature must chain to a publisher-controlled key.

### 2. Artifact Integrity

Question: are the bits the installer received the same bits the publisher released?

Open-standard surfaces:

- `integrity.digest`
- `integrity.algorithm`
- package archive contents referenced by the manifest

Verification expectations:

- The archive digest must match the manifest declaration.
- Immutable versions must never be overwritten in the registry.
- Reproducible package assembly is preferred, but not required for v0.

### 3. Execution Safety

Question: what can this Skill do when it runs?

Open-standard surfaces:

- `execution.runtime`
- `execution.entry`
- `permissions`
- `sideEffects`
- `auth`

Verification expectations:

- Declared permissions must match the installer and runtime policy model.
- Side-effect class must be evaluated before execution.
- Unsupported runtimes or undeclared capabilities are hard failures.

### 4. Observability

Question: can an operator inspect what happened before, during, and after execution?

Open-standard surfaces:

- `testing`
- manifest-declared entrypoints and fixtures

Hosted or operator-managed features:

- execution logs
- install audit trails
- package provenance records
- policy decision logs

Expectation:

- The standard should expose enough metadata to label and test behavior.
- Detailed telemetry storage and audit UX are deployment concerns, not manifest requirements.

### 5. Reputation

Question: should this package be trusted beyond structural validity?

Open-standard surfaces:

- none required in v0 beyond publisher identity references

Hosted or community features:

- publisher verification badges
- download metrics
- policy allowlists and denylists
- incident history
- human reviews or ratings

Expectation:

- Reputation informs policy decisions, but it is not part of the portable manifest contract.

## Trust Evaluation Outcomes

The system should treat trust checks as explicit outcomes that later code can model with enums or status fields:

- `verified`: evidence satisfied the required trust layer
- `unverified`: metadata exists but proof is missing
- `unsupported`: the environment cannot evaluate this layer
- `rejected`: the package failed a required trust rule

## Open Standard vs Hosted Trust Features

Portable Skill metadata should describe what a package claims about identity, integrity, execution, and testability.

The following remain outside the open standard and belong to hosted registry or enterprise offerings:

- publisher KYC or legal verification
- malware scanning pipelines
- organization-specific approval workflows
- policy bundles tied to private infrastructure
- reputation scoring and incident response tooling

The boundary matters: v0 metadata must be portable across registries, while policy and verification products may add stronger checks without forking the manifest format.
