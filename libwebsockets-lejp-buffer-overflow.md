# libwebsockets LEJP: Buffer overflow in the LEJP JSON parser

- **Library:** libwebsockets LEJP
- **Ecosystem:** C
- **IDs:** CVE-2026-95115
- **Class:** Buffer overflow
- **Affected:** Not stated
- **Fixed:** Not stated
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-13
- **Category:** JSON parser embedded in another project

## Details

LEJP, the streaming JSON parser bundled in libwebsockets, can overflow a buffer on crafted input.

## Checking another library

**Probe:** Inspect the fix/reproducer for LEJP’s streaming state machine and fuzz length boundaries, escapes and chunk splits under ASan.

**Expected result:** Every fixed buffer has a check before append and error cleanup is safe. The public CVE names the component but not a minimal trigger, so generic fuzzing alone cannot close this exact issue.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-95115
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/95xxx/CVE-2026-95115.json
