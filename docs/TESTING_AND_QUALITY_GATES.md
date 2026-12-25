# Testing, Reliability, Performance, and Quality Gates

## 1. Quality objectives

The framework must be testable, diagnosable, compatible within declared support profiles, and safe to disable when assumptions fail. Tests should be automated where practical and reproducible on a known executable fingerprint and toolchain.

## 2. Test layers

### Static and build validation
Compiler warnings, static analysis, formatting, dependency/license checks, binary inspection, API/ABI checks, and reproducible build verification.

### Unit tests
Pure logic: configuration parsing, semantic version constraints, dependency graphs, event ordering, resource IDs, serialization, path validation, and policy decisions.

### Runtime integration tests
Bootstrap lifecycle, module ordering, engine-profile selection, hook installation/rollback, scheduler/thread gates, resource loading, save/load, and shutdown.

### Compatibility tests
Known ASI/DLL coexistence, CLEO adapter scenarios, plugin API versions, load order, duplicate hooks, asset conflicts, and supported executable profiles.

### Asset/content tests
Archive parser boundaries, malformed metadata, path traversal, duplicate IDs, invalid assets, unsupported formats, and deterministic resource precedence.

### Stress and long-session tests
Entity/resource churn, streaming pressure, repeated load/unload, high plugin counts, long-duration sessions, memory growth, and recovery after optional-module failure.

### Release workflow tests
Clean installation, upgrade, rollback, repair, uninstall, package integrity, signature/hash verification, and preservation of user data.

## 3. Performance engineering

Measure before optimizing. Track:
- Frame time and percentile distributions, not only average FPS.
- Main-thread and worker-thread CPU time.
- GPU timings where measurable.
- Memory usage, allocation rate, fragmentation indicators, and leaks.
- Streaming latency, queue depth, cache hit rate, and I/O.
- Plugin callback cost and over-budget events.
- Background simulation cost and adaptive workload decisions.

Optimization must respect engine thread safety and deterministic ordering. Work may be moved off-thread only when its data and operations are safe to do so. Hardware-adaptive profiles must have bounded behaviour and user override.

## 4. Runtime observability

Provide structured logs, severity levels, timestamps, module/plugin identity, executable profile, session ID, and correlation IDs. Crash reports should include safe diagnostic context while avoiding secrets and unnecessary personal data. Provide privacy-conscious export controls.

## 5. Reliability requirements

- Validate critical assumptions before patching.
- Keep a registry of installed hooks and owned resources.
- Roll back partial initialization where safe.
- Isolate optional module failure from unrelated modules.
- Detect stale handles and invalid resource lifetimes.
- Exercise repeated startup/shutdown and long-session workloads.
- Make update/repair operations transactional where practical.
- Never claim arbitrary native plugin crashes can always be isolated.

## 6. Quality gates

A feature is not release-ready until:
1. Its scope and API are documented.
2. Supported executable profiles are explicit.
3. Critical engine assumptions have evidence records.
4. Unit and integration tests pass.
5. Failure and rollback paths are tested.
6. Compatibility impacts are documented.
7. Performance budgets and regressions are evaluated.
8. Configuration and save migrations are tested.
9. Security and package validation are reviewed.
10. User-facing documentation and diagnostics are available.

## 7. Release channels

- **Experimental:** rapid iteration; explicit warnings; no stability promise.
- **Beta:** feature-complete candidate with broader compatibility and regression testing.
- **Stable:** quality gates passed for declared support matrix.
- **Hotfix:** narrowly scoped correction with targeted regression tests.

## 8. Reproducibility

Record source commit, compiler and linker versions, SDK/toolchain, build flags, dependency versions, target executable fingerprint, test environment, and artifact hashes. Preserve benchmark baselines and compare candidate builds against them. A regression requires investigation, not automatic acceptance.

## 9. Phase 0 gate

Before Phase 1 begins, confirm the target binary fingerprint, normalize reverse-engineering inventories, define toolchain/build conventions, review the architecture and decision ledger, and agree on the minimal bootstrap test plan.
