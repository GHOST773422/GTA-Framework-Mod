# Architecture Decision Ledger

**Purpose:** Record decisions, deferrals, and unresolved approval status. This ledger distinguishes user-approved directions from recommendations whose approval cannot be conclusively reconstructed.

## Status definitions

- **Approved:** Explicitly selected or confirmed by the project owner.
- **Deferred:** Explicitly postponed or excluded from the initial implementation.
- **Approved with reduced scope:** Included, but intentionally simplified.
- **Recommended / approval uncertain:** A recommendation exists, but explicit approval is not established in the available project record.
- **Needs reconciliation:** Source answers are incomplete, contradictory, or not available in sufficient detail.

## Confirmed baseline decisions

| Area | Recorded direction | Status |
|---|---|---|
| Initial game target | GTA SA classic PC, US 1.0 | Approved |
| Initial platform | Windows x86 first | Approved |
| Runtime | Hybrid ASI/DLL with optional launcher | Approved |
| Deployment | Portable, managed, and developer-oriented modes | Approved |
| Engine integration | Layered bootstrap, executable resolver, hook framework | Approved |
| Rendering | Modular renderer; RenderWare compatibility; D3D9 first | Approved |
| IDE | No dedicated IDE; integrate with external tools/editors | Approved |
| Launcher | Normal, safe, diagnostic, and developer modes | Approved |
| Native extensions | ASI/DLL plugin platform with lifecycle and versioning | Approved |
| Plugin governance | Capabilities, permissions, dependencies, compatibility checks | Approved |
| Initial gameplay | Single-player first; multiplayer later | Approved |
| Save architecture | Unified framework save layer with original-save adapters | Approved |
| Gameplay integration | Unified cross-system integration architecture | Approved |
| Specialized world integration | Shared integration services with specialized domain behaviour | Approved |
| Dependencies | Version-aware dependency graph and declarations | Approved |
| Compatibility | Legacy ASI/CLEO and community-mod integration adapters; no universal guarantee | Approved |
| Economy currency | Original in-game currency | Approved |
| Crafting | No crafting skill progression; recipes available immediately | Approved |
| Localization | English default with internationalization support | Approved |
| Accessibility | Accessibility provisions included | Approved |
| Fuel and maintenance | Fuel system direction selected; detailed answer sequence retained in prior questionnaire record | Approved |
| Transport | Unified transport architecture; specialized transport retains domain-specific behaviour | Approved |
| Performance | Unified monitoring, CPU/GPU/memory/streaming/frame-time and adaptive workload engineering | Approved |
| Testing | Automated, integration, compatibility, asset, stress, and regression testing | Approved |
| Reliability | Crash diagnostics, recovery, long-session stability, install/update/repair reliability | Approved |
| Release | Reproducible builds, release channels, integrity, documentation, long-term maintenance | Approved |

## Explicitly deferred or excluded

| Area | Direction | Status |
|---|---|---|
| Dedicated IDE | Not part of the framework | Deferred / excluded |
| Multiplayer and online services | Later phase, after single-player foundations | Deferred |
| Replay/recording/photo/cinematic capture | Later consideration | Deferred |
| Urban planning and zoning | Does not fit current scope | Deferred |
| Interior design and furnishing | Later consideration | Deferred |
| Agriculture, farming, livestock | Later consideration | Deferred |
| Broadcasting and media simulation | Later consideration | Deferred |
| Education simulation | Later consideration | Deferred |
| Tourism and hospitality | Later consideration | Deferred |
| Food, restaurants, and cooking | Later consideration | Deferred |
| Government/public administration | Later consideration | Deferred |
| Employment and careers | Later consideration | Deferred |
| Household/family management | Later consideration | Deferred |
| Wildlife simulation | Deferred from specialized world scope |
| Advanced autonomous/predictive transport | Deferred |
| Advanced wholesale, returns, and online retail | Deferred |
| Advanced legal systems (witnesses, prison activities, rehabilitation) | Deferred; initial legal scope reduced |
| Advanced aviation/maritime/rail simulation | Simplified initial scope; expansion later |
| Full country-by-country regulatory simulation | Not planned for initial scope |

## Batches requiring approval reconciliation

Some earlier questionnaire batches contain recommendations or partial answers without an explicit approval signal in the retained project record. They must not be represented as fully approved solely because a recommendation was presented.

| Batch / area | Current record |
|---|---|
| Batch 26 — appearance/clothing | Recommendation recorded; approval needs reconciliation |
| Batches 28–31 — transport/multiplayer/online adjacent decisions | Approval detail incomplete; reconcile against original submitted answers |
| Batches 32–41 — security, QA, documentation, collaboration, build, licensing, hardware, localization, accessibility, saves | Some answer records incomplete or ambiguous; reconcile |
| Batch 41 | Submission was truncated in retained record |
| Batches 42–79 | Use the explicit deferrals and approved simplified scopes listed above; individual question-level selections may need recovery for a complete audit |
| Batch 86 | All 25 questions accepted through the user's general instruction “Recommend” |

## Batch 86 — approved recommendations

The user approved the recommended direction for Questions 2101–2125:

1. Unified performance engineering architecture.
2. Comprehensive runtime performance monitoring.
3. CPU and main-thread optimization.
4. GPU and rendering optimization.
5. Memory allocation, budgets, and leak diagnostics.
6. Resource loading and streaming optimization.
7. Frame-time stability and scheduling.
8. Adaptive background simulation.
9. Plugin performance monitoring.
10. Hardware-adaptive profiles.
11. Reproducible benchmarks and regression tests.
12. Automated testing architecture.
13. Engine/runtime integration testing.
14. Plugin and third-party compatibility testing.
15. Asset/content validation.
16. Stress, load, and capacity testing.
17. Crash diagnostics and reporting.
18. Fault recovery and reliability.
19. Long-session stability and leak detection.
20. Installation, update, and repair reliability.
21. Reproducible builds and packaging.
22. Stable, beta, and experimental release channels.
23. Release security and integrity.
24. Documentation and release readiness.
25. Long-term maintenance and framework evolution.

## Change process

Every new architectural decision should record: ID, date, context, options considered, selected direction, rationale, consequences, affected documents/APIs, migration needs, and approval status. Superseded decisions remain in the ledger with a link to the replacement.
