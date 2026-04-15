# Policy Model

This document defines the policy primitives that govern Skill packages at publish time, install time, and execute time.

## Policy Goals

- Make policy evaluation points explicit so registry and runtime code can share terminology.
- Define permission and side-effect categories tightly enough to become enums and rule checks.
- Preserve a clean separation between open manifest metadata and hosted enforcement products.

## Evaluation Points

### Publish Time

Publish-time policy runs when a new immutable package version is submitted to a registry.

Required checks:

- manifest passes JSON Schema validation
- package-level validation succeeds for referenced files and archive structure
- publisher is authorized for the target namespace
- artifact digest and optional signature validate
- manifest permission and side-effect declarations use allowed values

Typical outcomes:

- accept package version
- reject package version
- accept with warnings for non-blocking trust gaps such as missing optional signatures

### Install Time

Install-time policy runs when an operator or agent resolves a package version for local use.

Required checks:

- package version exists and is immutable
- requested package satisfies local trust requirements
- requested permissions are allowed in the destination environment
- side-effect class is compatible with the install target
- organization or user policy does not block the publisher, namespace, or version

Typical outcomes:

- install allowed
- install blocked pending approval
- install denied

### Execute Time

Execute-time policy runs immediately before and during invocation of a Skill.

Required checks:

- runtime matches the declared execution contract
- invocation-scoped credentials satisfy the declared `auth` mode
- requested operations stay within granted permissions
- side effects remain consistent with the declared class
- execution can be observed or audited to the extent required by the operator

Typical outcomes:

- execution allowed
- execution allowed with sandbox restrictions
- execution denied
- execution interrupted on policy violation

## Permission Semantics

Permissions describe capability classes, not product-specific toggles. v0 should keep these values portable and small.

### Permission Levels

- `none`: the package must not use this capability
- `read`: the package may inspect existing state without mutating it
- `write`: the package may create, update, or delete state

These levels are intentionally monotonic so policy engines can compare requested access to allowed access with simple ordering logic.

### Permission Categories

- `filesystem`: access to local files or mounted workspace contents
- `network`: outbound network access
- `process`: spawning subprocesses or shell commands

Implementations may later add finer-grained subfields, but v0 policy should treat these three categories as the canonical top-level decision surface.

## Side-Effect Classes

Side effects summarize operational risk so installers and runtimes can make fast decisions before inspecting low-level code.

- `none`: no mutation outside ephemeral in-memory computation
- `workspace`: mutates local workspace files only
- `local-system`: mutates local machine state outside the workspace, such as user config or installed tools
- `external-service`: mutates remote systems over the network

Policy engines should assume increasing review requirements from `none` through `external-service`.

## Baseline Rule Shape

Future code can model policy rules with a simple structure:

- scope: publish, install, or execute
- subject: publisher, package, version, or invocation
- condition: trust status, permission level, side-effect class, runtime, or namespace match
- effect: allow, warn, require approval, deny

This document does not prescribe a rule language yet. It only fixes the primitives that rule engines must understand.

## Open Standard vs Hosted Policy Features

Open-standard metadata includes:

- manifest-declared permissions
- manifest-declared side effects
- manifest-declared auth and execution contract
- optional integrity and identity hints

Hosted or enterprise policy features include:

- org-specific allowlists and denylists
- approval workflows and exception handling
- mandatory malware scanning or secret scanning
- custom trust thresholds
- tenant-specific audit retention and reporting

The standard defines the inputs to policy. Hosted products define how strict those policies are and how they are enforced.
