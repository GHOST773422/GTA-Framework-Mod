# GTA Framework Mod

A modular, extensible framework and development ecosystem for **Grand Theft Auto: San Andreas (classic PC)**, beginning with the Windows x86, US 1.0 executable.

The project covers engine integration, graphics and rendering, gameplay systems, world simulation, native plugin development, mod compatibility, and developer tools. It is designed as more than an ASI loader.

> **Current status: Phase 0 — architecture and evidence baseline.** No working runtime, loader, launcher, SDK, or gameplay implementation is claimed at this stage. Engine addresses, structure layouts, limits, and hook targets must be verified against the exact target executable before production use.

## Initial target

- **Game:** GTA San Andreas classic PC, US 1.0
- **Platform:** Windows x86 first
- **Runtime direction:** Hybrid ASI/DLL, optional launcher
- **Core:** Native C/C++
- **Rendering:** RenderWare-compatible architecture, D3D9 first
- **Extensions:** Versioned native plugin API, future scripting bindings
- **Gameplay:** Single-player foundation first; multiplayer later
- **Developer tools:** External IDE/editor integration; no dedicated IDE

## Phase 0 documents

| Document | Purpose |
|---|---|
| [Master Architecture](docs/MASTER_ARCHITECTURE.md) | System layers, boundaries, lifecycle, and subsystem integration |
| [Decision Ledger](docs/DECISION_LEDGER.md) | Approved decisions, deferrals, and unresolved approval status |
| [Reverse-Engineering Evidence](docs/REVERSE_ENGINEERING_EVIDENCE.md) | Executable fingerprint, evidence confidence, and verification rules |
| [Engine Compatibility Matrix](docs/ENGINE_COMPATIBILITY_MATRIX.md) | Target editions, platforms, loaders, and compatibility policy |
| [Implementation Roadmap](docs/IMPLEMENTATION_ROADMAP.md) | Phases, dependencies, and exit criteria |
| [Plugin API Specification](docs/PLUGIN_API_SPECIFICATION.md) | Proposed native extension contract; not yet a frozen ABI |
| [Testing and Quality Gates](docs/TESTING_AND_QUALITY_GATES.md) | Test strategy, performance, reliability, and release criteria |

## Architecture principles

1. **Evidence before patching:** production addresses, hooks, layouts, and limits require reproducible evidence tied to an executable fingerprint.
2. **Preserve original behaviour:** prefer additive services and controlled adapters; make invasive replacements explicit and reversible where practical.
3. **Modular ownership:** subsystems and plugins have documented lifecycle, dependencies, capabilities, threading, and version contracts.
4. **Measured compatibility:** support known combinations and publish limitations; do not promise universal compatibility with arbitrary mods.
5. **Safe failure:** validate critical assumptions before patching and provide diagnostic startup paths.
6. **Performance budgets:** measure frame time, CPU/GPU cost, memory, and streaming before optimizing.
7. **Reproducible delivery:** builds, tests, packages, and releases are traceable to source revisions and toolchain versions.

## Development phases

| Phase | Status |
|---|---|
| 0 — Architecture and evidence baseline | In progress |
| 1 — Runtime bootstrap | Not started |
| 2 — Core runtime services | Not started |
| 3 — Asset and resource foundation | Not started |
| 4 — Graphics and rendering | Not started |
| 5 — Shared gameplay and world services | Not started |
| 6 — Specialized simulation | Not started |
| 7 — Developer tools and distribution | Not started |
| 8 — Advanced compatibility and multiplayer | Deferred until foundations are stable |

## Engineering policy

Architecture changes should update the relevant specification and decision record together. Reverse-engineering claims must include the binary fingerprint, evidence type, confidence, validation method, and limitations. Native plugins run in-process; the framework cannot guarantee isolation from arbitrary native plugin faults.

See the documents in [docs/](docs/) before implementing runtime code.
