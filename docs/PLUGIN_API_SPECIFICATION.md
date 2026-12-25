# Native Plugin API — Initial Specification

**Status:** Design proposal only. No stable ABI has been implemented or frozen.

## 1. Goals

Provide a versioned, documented extension contract for native ASI/DLL plugins. The API should minimize direct dependence on private game structures, expose stable framework services, support dependency validation, and make lifecycle and ownership explicit.

## 2. Compatibility identity

A plugin manifest should include:
- Stable reverse-domain or publisher-qualified plugin ID.
- Plugin name, version, publisher, and description.
- Supported framework API major/minor range.
- Supported game executable profile IDs.
- Required and optional plugin dependencies with version constraints.
- Declared capabilities.
- Load phase and optional ordering constraints.
- Entry point and architecture requirements.
- Optional content/package identifiers.

## 3. API versioning

Use semantic versioning for framework releases and a separately versioned plugin API contract. Major API versions may break ABI; minor versions add backward-compatible functionality; patch versions fix behaviour without changing the contract. Plugins negotiate the API version during initialization and must reject unsupported major versions.

Do not expose C++ standard-library types, compiler-specific exceptions, or unstable class layouts across the binary boundary. Prefer a C-compatible ABI with opaque handles, fixed-width types, explicit structure sizes, and caller-provided version fields.

## 4. Lifecycle proposal

1. Discover manifest and binary.
2. Validate architecture, profile, API range, dependencies, conflicts, and capabilities.
3. Load module into process.
4. Resolve the documented entry point.
5. Negotiate API version and receive a host-services table.
6. Initialize plugin and register services/callbacks.
7. Activate only after required dependencies are ready.
8. Quiesce callbacks and tasks during shutdown.
9. Release owned resources and unregister services.
10. Unload only when safe; otherwise mark resident until process exit.

Native plugins execute in-process. The framework cannot guarantee containment of arbitrary memory corruption or crashes.

## 5. Host services

The initial service catalogue is expected to include:
- Logging and diagnostics.
- Version/profile information.
- Configuration access with schema validation.
- Event subscription and dispatch.
- Scheduler/task registration with thread-affinity declarations.
- Resource and virtual-file-system access.
- Entity handles and validated queries.
- Input/audio/render extension points where explicitly supported.
- Persistence and save-data namespaces.
- Dependency and service discovery.
- Capability query and permission reporting.

Every service needs ownership, lifetime, error, threading, and version rules before release.

## 6. Capabilities and permissions

Capabilities are declared in the manifest and checked by the host. Examples include file access within approved namespaces, input registration, rendering extension points, asset registration, entity observation, and gameplay mutation. High-impact capabilities should require explicit user consent and be visible in diagnostics. Capability checks are not a sandbox for native code.

## 7. Threading and callbacks

Every callback documents its allowed thread, re-entrancy behaviour, execution budget, and shutdown semantics. Game-engine mutation is restricted to validated engine-safe contexts. Background work may process independent data but must marshal engine changes through approved queues.

## 8. Memory and resource ownership

Use opaque handles and explicit acquire/release functions. Document whether buffers are borrowed, transferred, or copied. The host must not retain plugin-owned pointers beyond the documented lifetime. Callbacks must be unregistered before plugin unload.

## 9. Error model

Use stable error codes and structured diagnostics. Initialization failures must identify the plugin, API version, failed dependency/capability, and remediation. Optional plugins may be disabled without blocking the framework; required dependency failures prevent dependent activation.

## 10. Compatibility and security

Validate manifests and package contents before loading. Record plugin hashes and versions. Detect known hook conflicts and incompatible API ranges. Do not imply that signature checks make arbitrary native code safe. Publish the exact trust model and user consent rules.

## 11. Freeze criteria

The ABI is not stable until prototypes, ownership, calling conventions, structure packing, thread rules, lifecycle tests, compiler/toolchain policy, and binary compatibility tests are complete. Provide a sample plugin and compatibility test suite before declaring API 1.0.
