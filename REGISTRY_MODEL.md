# Registry Model

This document defines the v0 registry domain model and package lifecycle for Skill packages.

## Scope

The registry is package-centric in v0. Its responsibilities are limited to:

- storing immutable package versions
- indexing package metadata for lookup and discovery
- resolving manifests and package artifacts by namespace, package, and version

The registry is not the execution runtime. It does not define how a Skill runs after installation, and it does not absorb hosted trust, approval, or enterprise policy features into the portable package standard.

## Core Entities

### Namespace

A namespace is the top-level ownership boundary for packages.

- uniquely identifies a publisher-owned scope
- groups related packages for authorization and discovery
- acts as the first segment in package addressing

Examples:

- `openai/example-skill`
- `acme/deploy-helper`

### Publisher

A publisher is the principal allowed to manage one or more namespaces.

- owns or administers namespaces
- creates new package versions
- provides the identity anchor referenced by trust checks

Publisher identity is a registry concern. Reputation, organizational verification, and other hosted trust overlays remain separate from the portable package format.

### Package

A package is the named Skill artifact line within a namespace.

- belongs to exactly one namespace
- contains multiple immutable versions over time
- exposes metadata used for discovery and resolution

The package is the durable listing. Individual releases are represented as versions beneath it.

### Version

A version is one immutable published release of a package.

- binds a manifest to a specific artifact archive
- records the resolved integrity metadata for that artifact
- cannot be mutated after publication

If a publisher needs to change bytes or manifest contents, they must publish a new version instead of overwriting an existing one.

## Canonical Addressing

The registry should model package identity with these fields:

- `namespace`
- `package`
- `version`
- `publisher`

Together they support a canonical resolution flow:

1. identify the target package by namespace and package name
2. select a concrete immutable version
3. fetch package metadata and manifest for that version
4. fetch the corresponding artifact by digest or registry URL

This keeps package discovery separate from local installation and execution behavior.

## Publication Flow

Publishing creates a new immutable package version. The v0 publication flow is:

1. Publisher selects a namespace and package name they are authorized to manage.
2. Publisher submits a manifest plus package artifact for a new version.
3. Registry performs schema-level validation and package-level validation.
4. Registry verifies namespace authorization, digest consistency, and any applicable trust or policy checks.
5. Registry stores the artifact and indexed metadata for the new immutable version.
6. Registry returns the published package reference and version status.

Expected v0 outcomes:

- publish accepted
- publish rejected
- publish accepted with warnings for non-blocking trust gaps

## Resolution Flow

Resolution retrieves metadata for installation or inspection without invoking the package.

The v0 resolution flow is:

1. Client requests a package by namespace, package name, and version or version selector.
2. Registry resolves that request to a concrete immutable version.
3. Registry returns package metadata, manifest, and artifact location or digest.
4. Client applies install-time policy and trust checks before downloading or installing.
5. Client downloads the artifact associated with the resolved version.

The registry stops at metadata resolution and artifact delivery. Local environment checks, credential wiring, and runtime enforcement belong to install and execute phases outside the registry boundary.

## Lifecycle Boundaries

The package lifecycle spans more than the registry, but the registry-owned stages are narrow:

- draft package assembly: outside registry scope
- publish validation and persistence: registry scope
- package discovery and metadata resolution: registry scope
- installation into a local environment: outside registry scope
- execution and observation: outside registry scope

This boundary prevents the registry model from collapsing into a full runtime orchestration model.

## MVP Constraints

To keep v0 implementation-ready and narrow:

- versions are immutable once published
- registry records package metadata and artifact references, not execution state
- discovery is driven by indexed package metadata, not runtime telemetry
- trust and policy models inform publish and resolution decisions without becoming registry-specific metadata forks

Future hosted products may add richer search, provenance, or approval layers, but the v0 registry model should stay focused on package storage, indexing, and metadata resolution.
