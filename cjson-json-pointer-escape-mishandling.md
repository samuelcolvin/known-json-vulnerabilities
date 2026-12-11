# cJSON: JSON Pointer ~0/~1 escape mishandling in decode_pointer_inplace()

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-29036
- **Class:** Improper decoding / wrong-target write
- **Affected:** 1.5.0 to 1.7.19
- **Fixed:** No upstream release
- **Severity:** High, CVSS 7.5 (v4 8.7)
- **Published:** 2026-08-11
- **Category:** JSON library

## Details

`decode_pointer_inplace()` mishandles the `~0` and `~1` escapes, so JSON Patch operations can resolve to different keys than the pointer names.

## Checking another library

**Probe:** Create distinct keys named slash, tilde and the literal sequences ~0 and ~1. Resolve and mutate them through escaped pointers, including ~01 and mixed adjacent escapes.

**Expected result:** Decode each escape exactly once and target precisely the intended key. Authorization and mutation must resolve the same pointer representation.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-29036
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/29xxx/CVE-2026-29036.json
