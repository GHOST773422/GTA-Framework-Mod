# Implementation Roadmap

**Current phase:** Phase 0 — architecture and evidence baseline.  
**Rule:** No production engine patching until target identity, evidence, and rollback requirements are satisfied.

## Phase 0 — Architecture and evidence baseline

Deliver:
- Master architecture and decision ledger.
- Reverse-engineering evidence register and exact executable fingerprint.
- Engine compatibility matrix.
- Plugin API proposal and versioning policy.
- Test and quality gates.
- Toolchain, repository, branch, and build conventions.
- Verified inventory of imports, archives, pools, and candidate hook sites.

Exit criteria:
- Scope and non-goals approved.
- Conflicting historical decisions reconciled or explicitly marked unknown.
- Target executable fingerprint independently verified.
- Every production candidate hook has evidence and a validation plan.
- No unresolved critical assumption is silently treated as fact.

## Phase 1 — Runtime bootstrap

Implement a minimal, observable bootstrap and executable-profile detector. Establish safe startup, logging, diagnostics, configuration loading, and clean shutdown. Do not add broad gameplay features yet.

Exit criteria: supported target is detected reliably; unsupported targets fail safely; startup/shutdown are repeatable; no unvalidated patch is installed.

## Phase 2 — Core runtime services

Implement lifecycle/module registry, configuration and migration, logging, event dispatcher, scheduler, dependency graph, capability declarations, resource ownership, diagnostics, and fault-reporting foundations.

Exit criteria: unit and integration tests cover lifecycle ordering, failure paths, dependency resolution, and teardown.

## Phase 3 — Asset and resource foundation

Implement virtual file system, package metadata, path safety, resource identity, asset validation, deterministic precedence, caching, and streaming coordination.

Exit criteria: malformed packages are rejected; conflicts are reported; resources can be traced to their source and lifetime.

## Phase 4 — Graphics and rendering

Establish a controlled RenderWare integration boundary and D3D9-first renderer architecture. Add instrumentation before optimization. Introduce optional rendering features behind capability/profile checks.

Exit criteria: baseline rendering remains stable; feature toggles and rollback work; performance and visual regressions are measured.

## Phase 5 — Shared gameplay and world services

Build entity identity, world/streaming integration, time and event services, vehicle/ped adapters, physics/animation boundaries, input/camera/audio routing, persistence, and mission/gameplay integration.

Exit criteria: cross-system contracts are documented; save/load and lifecycle tests pass; original game behaviour is preserved where no feature is enabled.

## Phase 6 — Specialized simulation

Add approved domain modules incrementally: transport, infrastructure, civilian life, population, businesses/economy, legal and public services at the agreed simplified scope, and other selected world systems. Keep explicitly deferred systems out of the initial critical path.

Exit criteria: each module has independent enablement, dependency declarations, simulation budgets, persistence rules, and integration tests.

## Phase 7 — Developer tools and distribution

Build launcher/profile management, mod/package management, SDK headers and examples, asset validation tools, diagnostics viewer/export, documentation, reproducible packaging, and update/repair workflows. Integrate with external editors/IDEs; do not build a dedicated IDE.

Exit criteria: clean install, upgrade, rollback, repair, and uninstall paths are tested; packages are verifiable and release artifacts reproducible.

## Phase 8 — Advanced compatibility and multiplayer

Investigate additional executable editions, operating environments, advanced legacy-mod interoperability, and multiplayer/online architecture only after single-player runtime and compatibility foundations are stable.

Exit criteria: separate support profiles, threat model, synchronization model, and compatibility test programme are approved before implementation.

## Dependency order

Evidence and executable identity → bootstrap → core services → resource foundation → renderer and engine adapters → shared gameplay/world services → specialized simulation → tools/distribution → advanced compatibility.

## Delivery discipline

Use small reviewable changes. Each phase must have design review, tests, diagnostics, performance baselines where relevant, and documented rollback. Avoid implementing several high-risk engine subsystems simultaneously.
