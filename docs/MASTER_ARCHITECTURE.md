# Master Architecture Specification

**Status:** Phase 0 baseline — proposed architecture, not implementation evidence.  
**Initial target:** GTA San Andreas classic PC, US 1.0, Windows x86.

## 1. Product scope

GTA Framework Mod is a modular framework and development ecosystem for extending, integrating, diagnosing, and distributing modifications for GTA San Andreas. It is not only an ASI loader. The intended platform includes a native runtime, verified engine-access layer, shared services, plugin and scripting interfaces, content/resource infrastructure, rendering and world systems, gameplay and simulation modules, compatibility adapters, and developer/distribution tools.

The initial release is single-player and Windows-first. Other game editions, operating systems, multiplayer, and online services are later compatibility targets and must not constrain the first stable runtime unnecessarily.

## 2. Architecture principles

- Evidence-backed engine access: every production address, hook, structure layout, and capacity is tied to an exact executable fingerprint and validation record.
- Modular ownership: each subsystem has explicit responsibilities, lifecycle, dependencies, thread-affinity, and public contracts.
- Compatibility by adapters: preserve original game behaviour where possible and isolate edition-specific logic.
- Safe startup and failure: validate the environment before patching; provide safe, diagnostic, and developer modes.
- Explicit capabilities: plugins declare permissions and dependencies; the runtime exposes only documented interfaces.
- Deterministic boundaries: centralize clocks, scheduling, event ordering, identity, persistence, and random-seed policy where reproducibility matters.
- Measurable performance: define budgets and capture baselines before optimization.
- Reproducible delivery: builds, packages, tests, and releases are traceable to source and toolchain versions.

## 3. Layered architecture

### L0 — Bootstrap and deployment
ASI/DLL entry integration, optional launcher, executable fingerprinting, startup profiles, runtime discovery, safe-mode selection, dependency checks, and initialization sequencing. Loader-specific code stays thin.

### L1 — Core runtime
Lifecycle coordinator, module registry, logging, configuration, diagnostics, memory/resource accounting, task scheduler, event dispatcher, capability checks, version negotiation, and fault containment boundaries.

### L2 — Engine access and compatibility
Executable profiles, signature/address resolution, typed wrappers, validated structure views, hook and patch manager, calling-convention adapters, engine-thread gates, and edition adapters. No raw address is exposed as a stable public API.

### L3 — Shared platform services
Entity identity and lookup, resource registry, virtual file system, asset streaming coordination, time/tick services, persistence, dependency graph, localization, input routing, audio routing, and service discovery.

### L4 — Domain subsystems
Rendering and presentation; world and streaming; vehicles and transport; pedestrians and AI; weapons and combat; physics and animation; missions and activities; economy and businesses; environment and weather; audio, input, camera; specialized civilian and infrastructure simulation.

### L5 — Extension platform
Versioned native plugin API, plugin lifecycle, metadata and manifests, dependency resolution, capability/permission declarations, scripting bindings, compatibility shims, and extension diagnostics.

### L6 — Developer and distribution tools
Launcher, profile manager, mod/package manager, SDK headers and examples, asset validation/conversion tools, logs and crash reports, test harnesses, benchmark runner, documentation, and release packaging. External IDEs/editors are supported; a dedicated IDE is out of scope.

## 4. Runtime lifecycle

1. Detect process and executable identity.
2. Select a compatible executable profile and startup mode.
3. Validate required modules, dependencies, and configuration.
4. Initialize logging and diagnostics before complex patching.
5. Resolve required engine symbols and validate assumptions.
6. Install only validated hooks/patches, recording ownership and rollback data.
7. Initialize core services, then domain modules in dependency order.
8. Publish plugin interfaces only after their contracts are ready.
9. Run scheduled work with explicit thread affinity and budgets.
10. On shutdown or controlled failure, stop extensions, release owned resources, and restore reversible changes where safe.

A failed critical validation must prevent dependent modules from activating. Optional modules may be disabled with a clear diagnostic.

## 5. Extension model

Plugins are identified by stable IDs and semantic versions. Manifests declare framework API range, game profile support, dependencies, load phase, capabilities, and optional conflicts. The runtime validates manifests and resolves a dependency graph before loading. Native code is not a security sandbox: a native plugin can still crash or corrupt the process. Capability checks are policy and observability controls, not a guarantee of isolation.

## 6. Cross-cutting contracts

- Version all public APIs and serialized schemas.
- Define ownership and lifetime for every pointer, handle, callback, and resource.
- Document thread affinity and re-entrancy rules.
- Use stable IDs for persisted entities and content references.
- Make registration and teardown idempotent where practical.
- Avoid hidden cross-subsystem mutation; use documented services/events.
- Record compatibility decisions and deprecations.

## 7. Subsystem integration

Subsystems integrate through shared services and explicit interfaces rather than direct private-memory access. Specialized systems may implement domain-specific simulation while consuming common identity, time, event, resource, persistence, and diagnostics services. Integration must define ordering, failure behaviour, and performance budgets.

## 8. Security and trust boundaries

Treat third-party plugins, packages, scripts, configuration, and downloaded assets as untrusted inputs. Validate package paths, sizes, hashes, metadata, and version constraints. Require explicit user consent for privileged capabilities. Do not claim native plugin isolation or protection from arbitrary in-process code.

## 9. Non-goals for the initial foundation

- A dedicated IDE.
- Guaranteed compatibility with every existing mod.
- Multiplayer or online services in the first stable single-player foundation.
- Blind patching of undocumented engine functions.
- Full emulation of every GTA edition before the first target is stable.
- Replacing every original game subsystem without measured need.

## 10. Architecture change control

Changes to layer boundaries, public APIs, executable support, save formats, plugin lifecycle, or compatibility guarantees require a decision record, migration plan, tests, and documentation updates.
