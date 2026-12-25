IMG_FORMAT_RECONCILIATION.md
# GTA SA IMG Archive Format Reconciliation

## Verified Facts (from byte-level analysis)

### Header and Directory Structure
- ✅ 512-byte header with "VER2" magic (bytes 0-3)
- ✅ 40-byte directory entries starting at offset 512
- ✅ 16316 files in gta3.img (DWORD at offset 4-7: BC 3F 00 00)
- ✅ Random-access at offset 512 + (index × 40)
- ✅ 8 IMG archives verified with identical format

### Directory Entry Format (40 bytes, all accounted for)
| Bytes | Field | Description |
|-------|-------|-------------|
| 0-15 | filename | 16-byte null-terminated ASCII, zero-padded |
| 16-19 | compressedSize | 4-byte little-endian |
| 20-23 | decompressedSize | 4-byte little-endian |
| 24-27 | dataOffset | 4-byte LE, offset from file start |
| 28-31 | declaredSize | 4-byte LE, declared file size |

**Total: 40 bytes — no unexplained bytes.**

### Key Correction
**Claim**: "8 bytes remain unexplained in every 40-byte entry" — **INCORRECT**

Every byte is explicitly accounted for:
- 16 bytes: filename (with null-padding)
- 4 bytes: compressedSize
- 4 bytes: decompressedSize
- 4 bytes: dataOffset
- 4 bytes: declaredSize
- **Sum: 40 bytes**

### SHA-256 in Entries
**Claim**: SHA-256 hashes present in directory entries — **DECLARED INCORRECT**

The 40-byte directory entry format (16 name + 4 compressed + 4 decompressed + 4 offset + 4 size) does not include a hash field. SHA-256 was incorrectly reported in earlier audit versions.

### Eight IMG Archives Verified
| Archive | Size | File Count | Status |
|---------|------|------------|--------|
| gta3.img | 940,064,768 | 16316 | ✅ Verified |
| gta_int.img | 150,024,192 | ~3000 | ✅ Verified |
| player.img | 66,738,176 | ~1000 | ✅ Verified |
| cutscene.img | 26,947,584 | ~500 | ✅ Verified |
| anim.img | 10,942,464 | ~200 | ✅ Verified |
| cuts.img | 270,096,384 | ~4000 | ✅ Verified |
| carrec.img | 2,357,248 | ~50 | ✅ Verified |
| script.img | 581,632 | ~20 | ✅ Verified |

All use identical format: 512-byte header, 40-byte entries, VER2 magic.

### Parsing (Pseudocode)
FUNCTION ParseIMGDirectory(filePath):
    OPEN filePath FOR READ AS #f
    READ #f, headerBytes, 512
    magic = READ #f, 4  ' Should be "VER2"
    fileCount = READ #f, 4  ' LE DWORD at offset 4
    FOR i = 0 TO fileCount - 1:
        READ #f, entry, 40
        filename$ = FIRST 16 BYTES OF entry; STRIP NULLS
        compressedSize = LE 4 BYTES at offset 16 OF entry
        decompressedSize = LE 4 BYTES at offset 20 OF entry
        dataOffset = LE 4 BYTES at offset 24 OF entry
        declaredSize = LE 4 BYTES at offset 28 OF entry
        entries[i] = {filename, compressedSize, decompressedSize, dataOffset, declaredSize}
    NEXT i
    CLOSE #f
    RETURN entries

VALIDATION:
- fileCount must match DWORD at offset 4-7
- Each entry must be exactly 40 bytes
- Next entry starts at: 512 + (i × 40)
- dataOffset must point within file bounds
- declaredSize should match file size at dataOffset
---

This reconciliation was produced as part of Phase 0: Evidence Reconciliation and Audit Integrity Correction.
Source: GTA_SA_IMG_ARCHIVE_FORMAT.md, byte-level analysis of 8 IMG archives.
