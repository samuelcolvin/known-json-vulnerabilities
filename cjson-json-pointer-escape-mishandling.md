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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-29036
