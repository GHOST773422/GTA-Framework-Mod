RESEARCH_GAP_REGISTER.md
# GTA SA Reverse-Engineering Research Gap Register (Authoritative)

## Gap Statuses
- OPEN — gap identified, not yet investigated
- INVESTIGATING — currently being studied
- PARTIALLY RESOLVED — some evidence available, incomplete
- RESOLVED — fully verified and documented
- ACCEPTED LIMITATION — known limitation, no further investigation needed
- DEFERRED — postponed to future investigation phase

## Gap Priorities
- CRITICAL — framework cannot proceed without resolution
- HIGH — important for framework completeness; work with documented limitations
- MEDIUM — enhances framework; functional without resolution
- LOW — nice-to-have; does not affect core functionality

## Authoritative Gap Register (23 Gaps)

| ID | Title | Priority | Subsystem | Evidence Available | Evidence Required | Status | Architecture Impact |
|----|-------|---|---|---|---|---|---|
| G-001 | Model pool size verification | HIGH | Entity pools | Pool structure addresses (0xB7CC0 vicinity); entity counts from entity architecture | Debugger verification of CStreaming::Initialise() model pool size; disassembly of model loading functions | OPEN | Cannot accurately size model replacements; overflow may cause crashes |
| G-002 | TXD dictionary count verification | HIGH | TXD system | CTxdStore structure addresses; dictionary count from series convention | Debugger verification of CTxdStore::Initialise(); memory examination at CTxdStore singleton | OPEN | Texture replacement limits uncertain; may cause missing textures |
| G-003 | Priority queue architecture | HIGH | Streaming manager | Priority-related code sections; request flow analysis | Debugger: trace RequestModel() with priority values; observe queue processing | OPEN | Framework hooks may misprioritize assets; streaming performance affected |
| G-004 | Streaming state machine | HIGH | Streaming manager | API function imports (RequestModel, LoadRequestedModels); pool state changes | Debugger breakpoints on streaming functions; in-game asset loading traces | OPEN | Assets may load at wrong times; mod conflicts possible |
| G-005 | CStreaming structure at 0xB7CC0C | MEDIUM | Memory maps | Address 0xB7CC0C within range 0xB7CBF0-0xB7CC1C; cross-references | Debugger memory examination at 0xB7CC0C; Ghidra GUI disassembly; cross-reference analysis | OPEN | Precise IAT hooking and memory modification uncertain |
| G-006 | RenderWare plugin details | MEDIUM | RenderWare | Section references from PE analysis; 8 unknown items | Increased Ghidra timeout; GUI disassembly; series reverse-engineering docs | OPEN | Custom renderer development limited by unknown plugin structure |
| G-007 | Exact function signatures | MEDIUM | Import table | Function names from PE import table; calling convention assumptions | Debugger: examine function prologues; in-game hook testing; register/memory state changes | OPEN | Hooks with wrong signature may crash game or produce unexpected behavior |
| G-008 | Priority enforcement mechanism | MEDIUM | Streaming manager | Priority-related code; request processing order | Debugger: trace priority behavior; observe load order under different priorities | OPEN | Mods relying on priority order may produce unexpected results |
| G-009 | Separate vs bundled loading | MEDIUM | Streaming manager | CStreaming role confirmed; bundled loading strongly supported | Debugger breakpoints on LoadModel; in-game testing: replace DFF alone, observe which resources break | OPEN | Mods must include all associated resources or risk broken functionality |
| G-010 | Ragdoll system existence | LOW | Physics/animation | Basic animation-physics interaction verified; advanced ragdoll unverified | In-game death testing; mod attempts; debugger search for ragdoll code | Can proceed without resolution | Ragdoll mods may conflict; limits understood qualitatively |
| G-011 | Maximum animation blocks | MEDIUM | Animation | Series convention: ~256 total, ~4-8 active per entity | In-game testing: load many animations; modify IMG with custom .ifp files; debugger reference counts | Can proceed without resolution | Exceeding limits may cause crashes or disabled animations |
| G-012 | DllMain entry points | LOW | CLEO/ASI | Both CLEO.asi and ASI plugins use standard DllMain pattern | Examine known .asi plugin files; debugger breakpoints on DllMain; Mod Loader config | Can proceed without resolution | Plugin developers need DllMain knowledge for proper initialization |
| G-012b | Mod Loader configuration format | LOW | Mod system | Mod Loader supported; exact format unspecified | Examine gta_sa.log output; oivconfig.txt; test plugin combinations | Can proceed without resolution | Framework developers need load order knowledge for conflict-free mods |
| G-013 | CLEO opcode set completeness | LOW | Scripting | CLEO interpreter confirmed; opcode set assumed from modding community knowledge | Test opcodes in-game; compare with documented lists; attempt undocumented opcodes | Can proceed without resolution | Script developers need complete opcode knowledge |
| G-014 | Audio detailed parameters | LOW | Audio | 21 functions across 4 DLLs fully verified; exact parameter structures assumed | In-game testing with modified parameters; compare observed behavior; debugger audio structure memory | Can proceed without resolution | Audio modding with precise parameter control may produce unexpected results |
| G-015 | Game version compatibility | LOW | Compatibility | 1.0 US analyzed; other versions not investigated | Compare PE import tables across versions (if available); test framework mods on different versions | Can proceed without resolution | Framework may or may not work on other versions without testing |
| G-015b | Mod Loader conflict detection | LOW | Mod system | Loader supported; mechanisms unspecified | Test Mod Loader with conflicting plugins; observe log output (gta_sa.log) | Can proceed without resolution | Developers need conflict awareness for multi-mod installations |
| G-016 | RenderWare plugin 8 items unknown | MEDIUM | RenderWare | 8 items unknown without GUI disassembly | Increase REA_GHIDRA_STARTUP_TIMEOUT_MS; GUI disassembly; series docs; modding community docs | OPEN | Custom renderer development limited by 8 unknown plugin items |
| G-017 | Function signature verification backlog | MEDIUM | Import table | Signatures assumed from x86 standards and GTA series experience; not binary-verified | Debugger: examine function calls with known argument patterns; in-game testing; compare across game versions | OPEN | Hooking with wrong signature may crash game or produce unexpected behavior |

## Gap Priority Distribution

| Priority | Count | Can Framework Proceed? |
|---|---|---|
| HIGH | 5 (G-001 to G-005) | **No — must resolve before production** |
| MEDIUM | 7 (G-006 to G-012b, G-016, G-017) | **Yes — with documented limitations** |
| LOW | 5 (G-010 to G-012b, G-014, G-015b) | **Yes — framework fully functional** |

## Usage Instructions

1. **Each audit document must reference** this authoritative gap register
2. **Classify each feature** by confidence level (Verified/Inferred/Retracted)
3. **Document workarounds** for known limitations
4. **Test thoroughly**, especially for High-priority items
5. **Contribute back** any new findings to keep gaps current

## Resolution Workflow

1. **Identify gap** from register
2. **Determine priority** (CRITICAL/HIGH/MEDIUM/LOW)
3. **Apply verification method** listed in register
4. **Record resolution status** (OPEN/INVESTIGATING/PARTIALLY RESOLVED/RESOLVED/ACCEPTED LIMITATION/DEFERRED)
5. **Update classification** if finding changes
6. **Update register** with new evidence
7. **Proceed with framework development** based on current resolution status


---
This research gap register is the authoritative source for all GTA SA reverse-engineering audit documentation.
Gaps G-001 through G-005 are HIGH priority and should be addressed before production-quality releases.
Gaps G-006 to G-017 are MEDIUM/LOW priority and can be addressed incrementally.


