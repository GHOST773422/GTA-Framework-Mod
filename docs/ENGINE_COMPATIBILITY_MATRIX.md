# Engine and Ecosystem Compatibility Matrix

**Status:** Initial support policy. A row marked “planned” is not an implemented or tested compatibility claim.

## 1. Game and platform targets

| Target | Initial status | Policy |
|---|---|---|
| GTA SA classic PC US 1.0 | Primary target | First executable profile; verify exact fingerprint |
| Other classic PC executable revisions | Later | Separate fingerprint and compatibility profile per build |
| Steam / digital re-releases | Later / investigate | Do not assume binary equivalence |
| Definitive Edition | Out of initial scope | Different engine and platform architecture |
| Windows x86 | Primary target | Initial runtime and testing environment |
| Windows x64 host | Compatibility consideration | 32-bit game process remains the initial runtime target |
| Linux / Wine | Later investigation | Require dedicated testing and loader strategy |
| macOS | Not planned initially | Reassess only with a concrete target |
| Console editions | Out of scope | No initial support commitment |

## 2. Extension ecosystem

| Extension type | Intended approach | Compatibility caveat |
|---|---|---|
| ASI plugins | Native plugin discovery and lifecycle integration | Requires loader coexistence and ABI validation |
| DLL plugins | Explicit module registration and dependency checks | Do not load arbitrary DLLs without policy |
| CLEO scripts | Dedicated adapter/interop layer | CLEO is not an ASI plugin format |
| Script extensions | Versioned scripting bindings | Runtime and language support to be selected and documented |
| Existing community mods | Known compatibility profiles and diagnostics | No universal compatibility guarantee |
| Native hooks/patches | Hook ownership registry and conflict detection | Conflicting binary patches may be impossible to reconcile |
| Asset mods | Virtual file system and package/resource precedence | Define deterministic priority and conflict rules |

## 3. Compatibility dimensions

Compatibility is evaluated across:
- Executable fingerprint and edition.
- Operating system and process architecture.
- Loader and plugin ABI version.
- Hook/patch overlap and ownership.
- Asset and archive format variants.
- Save-game and configuration schema versions.
- Rendering backend and graphics driver behaviour.
- Script runtime and opcode availability.
- Load order, dependencies, and resource precedence.

## 4. Runtime compatibility behaviour

At startup, the framework should identify the executable profile, enumerate available modules, validate declared dependencies, detect known conflicts, and report unsupported combinations. A critical mismatch blocks dependent patches; optional modules can be disabled independently. Diagnostic mode should produce a machine-readable compatibility report.

## 5. Support levels

- **Supported:** automated tests pass on the declared environment and the combination is documented.
- **Compatible by adapter:** a specific integration path is tested and mediated by a compatibility module.
- **Experimental:** available for testing but not covered by stable guarantees.
- **Unsupported:** known incompatible or not validated; activation is blocked or explicitly warned.
- **Unknown:** insufficient evidence; never silently label as supported.

## 6. Compatibility test matrix

Each release should test the primary executable in clean baseline conditions, framework-only conditions, and a curated set of representative extension combinations. Test both clean installation and upgrade/repair. Preserve test logs, executable fingerprints, plugin manifests, and configuration snapshots.
