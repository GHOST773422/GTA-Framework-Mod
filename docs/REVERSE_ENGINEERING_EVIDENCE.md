# Reverse-Engineering Evidence Register

**Purpose:** Separate observed facts from hypotheses and prevent unverified reverse-engineering claims from becoming production assumptions.

## 1. Target executable identity

The project targets GTA San Andreas classic PC, US 1.0, 32-bit x86, Windows.

| Attribute | Reported value | Confidence / action |
|---|---|---|
| File | `gta_sa.exe` | Filename is not identity proof |
| Size | 14,383,616 bytes | Reported; remeasure locally |
| SHA-256 | `a5112e9cbbb0d06f271399697abe2a4e76aa8ea94568f51dfea19117518d7521` | Reported fingerprint; independently recompute before use |
| PE format | PE32 x86 | Reported; validate with PE parser |
| Image base | `0x400000` | Reported; validate preferred and loaded bases |

No production patch may be enabled based only on a filename, game label, or assumed version. Runtime detection must verify a cryptographic fingerprint or a rigorously validated signature profile with documented confidence.

## 2. Reported engine and archive observations

| Observation | Reported evidence | Required follow-up |
|---|---|---|
| IMG archive header | 512 bytes | Validate against multiple known archives and parser tests |
| IMG directory entry | 40 bytes | Confirm field offsets, encoding, alignment, and version handling |
| IMG file count | 16,316 entries | Recount directly from source archive |
| IMG magic/version | `VER2` | Validate exact bytes and format variants |
| Entity pools | Vehicle 110, Ped 140, Object 3500 | Determine whether values are capacities, current counts, or build-specific |
| Imports | Earlier report said 13 imports | Reconcile with DLL/import inventory and actual PE import tables |
| Audio | 21 functions reported across vorbisfile/WINMM/EAX/DSOUND | Reconcile symbol and function counts |
| RenderWare/D3D9 | 13 DLLs reported in an earlier inventory | Verify dependency chain and distinguish imports from runtime-loaded modules |
| IAT hooking | Considered viable for imported functions | Verify per-import call sites and protection/relocation behaviour |

These are research leads, not final ABI or runtime contracts.

## 3. Explicitly unverified or withdrawn claims

Do not use the following as implementation facts until new evidence is collected:

- Five-level streaming priority queue.
- SHA-256 hashes for IMG directory entries as an engine-native feature.
- Flags named `bLoadAll`, `bUseImageBank`, and `bReady`.
- Members named `pExtraStreaming` and `pExtraStreaming2`.
- Model pool capacity 256 and TXD pool capacity 256.
- Animation active limits of 4–8 per entity.
- Exact semantics of a three-level Low/Medium/High priority model.
- Any reconstructed function name without an address, disassembly, call-site evidence, and validation.
- Any internal function being treated as an IAT hook target merely because it has a name.
- Any assumed structure layout, offset, calling convention, or singleton address without exact-binary validation.

A reported `CStreaming` singleton address of `0xB7CC0C` is a research lead only and requires exact-binary validation.

## 4. Hooking and engine access policy

IAT hooks may be appropriate for selected imported functions after import-table and call-path validation. They are not a universal method for internal engine functions. Internal hooks require a separate, evidence-backed mechanism such as a validated call-site patch or function detour, with instruction-boundary analysis, calling-convention verification, thread-safety review, and rollback strategy.

CLEO and ASI are distinct extension formats and must be handled through explicit compatibility adapters rather than conflated.

## 5. Evidence record schema

Every production-relevant claim must have a record with:

- Evidence ID and claim.
- Exact executable SHA-256 and file size.
- Tool and tool version.
- Evidence type: static disassembly, dynamic trace, symbol/import data, controlled experiment, file-format sample, or corroboration.
- Address/RVA/file offset, if applicable.
- Architecture, calling convention, and relevant register/stack assumptions.
- Confidence: verified, strongly supported, inferred, or unknown.
- Reproduction steps and validation test.
- Known limitations and conflicting observations.
- Reviewer and date.

## 6. Confidence definitions

- **Verified:** independently reproduced on the exact target binary and supported by direct evidence plus a repeatable test.
- **Strongly supported:** multiple independent evidence sources agree, but one validation step remains.
- **Inferred:** plausible interpretation or naming based on indirect evidence; never sufficient alone for a production patch.
- **Unknown:** not established or contradicted by available evidence.

## 7. Report normalization issues

Earlier research summaries contain count inconsistencies: imported DLL/function totals differ between sections; evidence counts do not reconcile with stated totals; document counts vary; audio function counts may overlap categories. Normalize from raw reports and binary artifacts before publishing aggregate percentages or declaring coverage.

## 8. Required Phase 0 work

1. Obtain the exact target executable from the intended installation.
2. Recompute SHA-256 and file size.
3. Archive PE headers, sections, imports, relocations, and version resources.
4. Reconcile all prior import and DLL inventories.
5. Rebuild the IMG parser against multiple source archives and validate boundaries.
6. Revisit entity pool observations and determine capacity semantics.
7. Convert every intended hook into a dedicated evidence record and test.
8. Maintain a list of unsupported assumptions and prohibit their use in production code.
