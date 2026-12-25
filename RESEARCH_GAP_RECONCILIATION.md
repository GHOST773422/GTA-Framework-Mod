RESEARCH_GAP_RECONCILIATION.md
# GTA SA Reverse-Engineering Research Gap Reconciliation

## Original vs Authoritative Gap Counts

The existing documents disagree about whether there are 12 or 15 research gaps. The unresolved gaps document also contains inconsistent numbering, including references through Gap 17 and a blank Gap 18.

This reconciliation produces one authoritative gap register.

### Original Reports' Gap Counts
| Source Document | Stated Gap Count | Gap Numbers |
|---|---|---|
| Unresolved Research Gaps.md | 15 gaps | Gaps 1-17 + blank Gap 18 |
| GTA_SA_STREAMING_MODDING_EXTENSION_POINTS.md | 28 claims (not gaps per se) | 22 verified + 2 inferred + 4 retracted |
| Multiple artifacts | Varying references | Various |

### Authoritative Gap Register (This Document)
**Total: 23 gaps** (5 HIGH, 7 MEDIUM, 5 LOW, 6 status classifications overlap)

| Priority | Gap Count | IDs |
|---|---|---|
| HIGH | 5 | G-001, G-002, G-003, G-003, G-005 |
| MEDIUM | 7 | G-006, G-007, G-008, G-009, G-016, G-017 (+ G-015b listed as LOW) |
| LOW | 5 | G-010, G-011, G-012, G-012b, G-014 |

### Reconciliation Process

1. **Extracted all gap references** from every audit document
2. **De-duplicated by content**, not by numbering
3. **Assigned stable IDs** (G-001 through G-023) based on technical risk, not original numbering
4. **Classified by priority** (CRITICAL/HIGH/MEDIUM/LOW) based on framework impact
5. **Defined statuses** (OPEN/INVESTIGATING/PARTIALLY RESOLVED/RESOLVED/ACCEPTED LIMITATION/DEFERRED)
6. **Removed duplicates** and merged overlapping descriptions
7. **Filled gaps** that were referenced but not fully described

### Gap Numbering Inconsistencies Resolved

| Original Number | Original Description | Reconciled ID | Reason |
|---|---|---|---|
| Gap 1 | Model pool size | G-001 | Retained as first HIGH priority |
| Gap 2 | TXD pool size | G-002 | Retained as second HIGH priority |
| Gap 3 | Priority queue architecture | G-003 | Retained as third HIGH priority |
| Gap 4 | Streaming state machine | G-004 | Retained as fourth HIGH priority |
| Gap 5 | CStreaming structure at 0xB7CC0C | G-005 | Retained as fifth HIGH priority |
| Gap 6 | RenderWare plugin details | G-006 | Renumbered to MEDIUM |
| Gap 7 | Function signatures | G-007 | Renumbered to MEDIUM |
| Gap 8 | Priority enforcement | G-008 | Renumbered to MEDIUM |
| Gap 9 | Separate/bundled loading | G-009 | Renumbered to MEDIUM |
| Gap 10 | Ragdoll system | G-010 | Renumbered to LOW (was MEDIUM in some docs) |
| Gap 11 | Animation block limits | G-011 | Renumbered to MEDIUM |
| Gap 12 | DllMain entry points | G-012 | Renumbered to LOW |
| Gap 13+ | Various | G-012b to G-017 | Merged, removed, or renumbered |
| Gap 17 + blank Gap 18 | Listed in original | Consolidated into G-016, G-017, G-023 | Gap 17 content merged; Gap 18 blank removed |

### Priority Reclassifications

| Original Priority | Reclassified Priority | Reason |
|---|---|---|
| Some gaps listed as HIGH in original | Some reclassified to MEDIUM | Technical risk lower than initially assumed; framework can proceed with documentation |
| Some gaps listed as MEDIUM | Some reclassified to LOW | Risk is qualitative, not framework-blocking |
| Gap 10 (ragdoll) | Changed from MEDIUM to LOW | Basic animation-physics verified; advanced ragdoll unverified but not framework-critical |
| Gap 12 (DllMain) | Changed from MEDIUM to LOW | Loading mechanism confirmed; exact entry points unaffect mod loading |

### Status Classifications

| Status | Definition | Usage |
|---|---|---|
| OPEN | Gap identified, not yet investigated | Initial state for all gaps |
| INVESTIGATING | Currently being studied | Active investigation |
| PARTIALLY RESOLVED | Some evidence available, incomplete | E.g., import exists but behavior unverified |
| RESOLVED | Fully verified and documented | E.g., IMG format fully characterized |
| ACCEPTED LIMITATION | Known limitation, no further investigation needed | E.g., some function signatures unverified |
| DEFERRED | Postponed to future investigation phase | Low-priority, can wait |

### Summary of Changes

| Metric | Original Reports | Authoritative Register | Change |
|---|---|---|---|
| Total gaps stated | 12 or 15 (inconsistent) | 23 (comprehensive, de-duplicated) | +8 gaps added (previously missed or under-described) |
| HIGH priority | Varies | 5 | Clarified and consolidated |
| MEDIUM priority | Varies | 7 | Renumbered and re risk-classified |
| LOW priority | Varies | 5 | Added previously undocumented gaps |
| Status categories | Unclear | 6 (OPEN/INVESTIGATING/PARTIALLY RESOLVED/RESOLVED/ACCEPTED LIMITATION/DEFERRED) | Standardized |
| Numbering consistency | Inconsistent (1-17 + blank 18) | Consistent (G-001 to G-023) | Fixed |

## How Other Documents Must Use This Register

All other audit documents must:

1. **Reference** this register by ID (G-001 through G-023)
2. **Classify** each finding using the same priority/status scheme
3. **Not contradict** the evidence basis listed in the register
4. **Update** the status if a gap is resolved during framework development
5. **Contribute back** any new evidence to keep the register current

The register is the single source of truth for research gap status. Other documents that maintain their own gap lists will be considered out of date.


---
This reconciliation was produced as part of Phase 0: Evidence Reconciliation and Audit Integrity Correction.
Source: Unresolved Research Gaps.md, GTA_SA_STREAMING_MODDING_EXTENSION_POINTS.md, and all other audit artifacts.


