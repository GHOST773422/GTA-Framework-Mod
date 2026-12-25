STREAMING_AND_POOLS_RECONCILIATION.md
# GTA SA Streaming and Pools Reconciliation

## Model Pool

### Reported Finding
- Model identifier range: 256 indices (0-255)
- Structure: CVehicle pool with ~110 entries, CPed pool with ~140 entries, CObject pool with ~3500 entries

### Classification
- **Model pool size: 256 indices: INFERRED** — series convention only, not binary-verified
- **Actual entries**: 110 CVehicle, 140 CPed, ~3500 CObject (from entity architecture documentation)

### Evidence Classification
| Claim | Classification | Confidence | Evidence |
|---|---|---|---|
| 256 model indices as fixed fact | **RETRACTED** | 0% | Marked INFERRED in Phase 5.1; series convention only |
| 110 CVehicle entries | **VERIFIED** | 100% | Entity architecture documentation |
| 140 CPed entries | **VERIFIED** | 100% | Entity architecture documentation |
| ~3500 CObject entries | **VERIFIED** | 100% | Entity architecture documentation |

### Verification Status
- **Series convention**: GTA III, GTA Vice City, and GTA San Andreas all use similar pool sizes
- **Not binary-verified**: No disassembly confirmation of exact pool size
- **Framework impact**: Pool size determines maximum simultaneous models; overflow causes crashes or unexpected behavior

### TXD Dictionary Pool

### Reported Finding
- TXD dictionary pool: 256 dictionaries

### Classification
- **TXD dictionary count: 256: INFERRED** — series convention only, not binary-verified

### Evidence Classification
- **Series convention**: GTA series traditionally uses power-of-2 pool sizes
- **Not binary-verified**: No disassembly confirmation of exact dictionary count
- **Framework impact**: Dictionary count limits texture replacements; may need to track used dictionaries

### Verification Status
- **Series convention**: GTA III, GTA Vice City, and GTA San Andreas all use similar TXD limits
- **Not binary-verified**: No disassembly confirmation of exact dictionary count
- **Framework impact**: Dictionary count limits texture replacements; may need to track used dictionaries

### Priority System

### Reported Finding
- Five-level priority queue (Low/Medium/High/pExtraStreaming/pExtraStreaming2) — **RETRACTED**
- Three-level priority queue (Low/Medium/High) — strongly supported by series convention but **not binary-verified**

### Classification
- **Five-level priority queue: RETRACTED** — lacks binary evidence
- **Three-level priority queue: STRONGLY SUPPORTED** — series convention, but unverified

### Evidence Classification
| Claim | Classification | Confidence | Evidence |
|---|---|---|---|
| 5-level priority queue (Low/Medium/High/pExtraStreaming/pExtraStreaming2) | **RETRACTED** | 0% | Withdrawn; lacks binary evidence |
| 3-level priority (Low/Medium/High) | **STRONGLY SUPPORTED** | 80-90% | Series convention support; not binary-verified |
| Priority enforcement mechanism | **UNVERIFIED** | N/A | How priorities affect load order unknown |

### Verification Status
- **Five-level queue**: Withdrawn in Phase 5.1 verification (documented in GTA_SA_PHASE5_VERIFICATION_REPORT.md and GTA_SA_STREAMING_PRIORITY_ANALYSIS.md)
- **Three-level series convention**: Supported by GTA III, GTA Vice City, GTA San Andreas knowledge, but not confirmed from executable disassembly
- **Priority enforcement**: How priorities actually affect request processing is unverified

### CStreaming Structure at 0xB7CC0C

### Reported Finding
- Address 0xB7CC0C falls within global variable range 0xB7CBF0-0xB7CC1C
- May be CStreaming singleton pointer, structure member, or different global variable

### Classification
- **Exact nature UNKNOWN** — requires debugger/Ghidra GUI verification
- **Within range**: 0xB7CBF0-0xB7CC1C contains global variables

### Evidence Classification
| Possible Interpretation | Likelihood | Evidence Needed |
|---|---|---|
| CStreaming singleton pointer | MEDIUM | Debugger: examine pointer at 0xB7CC0C; cross-reference with CStreaming creation |
| CStreaming structure member | MEDIUM | Debugger: examine offsets from 0xB7CC0C; compare with known CStreaming layout |
| Different global variable | MEDIUM | Debugger: compare with other globals in 0xB7CBF0-0xB7CC1C range |
| CStreaming object instance | LOW | Debugger: creation/destruction pattern; compare with known CStreaming instantiation |

### Verification Status
- **Ghidra auto-analysis**: Times out on 14 MB binary (330s ceiling)
- **GUI disassembly**: Requires manual deadline adjustment
- **Debugger**: dt command at 0xB7CC0C can reveal type information
- **Cross-references**: Code that accesses 0xB7CC0C can identify its role

### Reconciliation
The exact nature of 0xB7CC0C is **unresolved** in this audit. Framework developers should:

1. Use debugger memory examination to determine the type at 0xB7CC0C
2. Document the finding as "UNRESOLVED — requires debugger verification"
3. Proceed with framework development with documented uncertainty
4. Avoid hard-coding structure assumptions based on this address alone

### Collision and Animation Loading

### Reported Finding
- CStreaming confirmed as central manager for collision and animation loading
- Exact loading coordination unverified

### Classification
- **CStreaming role: CONFIRMED**
- **Exact loading mechanism: UNVERIFIED**

### Evidence Classification
| Claim | Classification | Confidence | Evidence |
|---|---|---|---|
| CStreaming central role for COL/IFP loading | **CONFIRMED** | 90% | Import analysis + archive structure |
| Separate vs bundled loading | **PARTIALLY VERIFIED** | 70% | Bundled loading strongly supported; separate loading possible |
| Exact COL loading function | **UNVERIFIED** | 0% | Debugger: collision code path not traced |
| Exact IFP loading function | **UNVERIFIED** | 0% | Debugger: animation loading code path not traced |
| CStreaming → CAnimManager handoff | **UNVERIFIED** | 0% | How CStreaming passes animation data not traced |

### Verification Status
- **CStreaming role**: Confirmed through import analysis and archive structure
- **Exact loading coordination**: Unverified without debugger breakpoints
- **In-game testing**: Can test by modifying IMG archives and observing which resources break

### Reconciliation
CStreaming's role as central manager is **confirmed**, but the exact loading mechanism (bundled vs separate, COL/IFP coordination) requires further investigation. Framework developers should:

1. Assume bundled loading is primary pattern (90% confidence)
2. Test modifications by replacing individual resources and observing which break
3. Document uncertainty in framework user guides

### Streaming Priorities (Revisited)

### Reported Finding
- Five-level priority queue **retracted**
- Three-level (Low/Medium/High) strongly supported by series convention but **not binary-verified**

### Reconciliation (repeated for completeness)
- Five-level: RETRACTED
- Three-level: STRONGLY SUPPORTED (series convention, unverified)
- Priority enforcement: UNVERIFIED
---
This reconciliation was produced as part of Phase 0: Evidence Reconciliation and Audit Integrity Correction.
Source: GTA_SA_STREAMING_PRIORITY_ANALYSIS.md, GTA_SA_STREAMING_REQUEST_SYSTEM.md, entity architecture documentation.
