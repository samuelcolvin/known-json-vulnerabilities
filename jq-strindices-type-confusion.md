# jq / libjq: Missing type checks in `_strindices`

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-39956, GHSA-6gc3-3g9p-xx28
- **Class:** Type confusion / memory disclosure
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 6.1
- **Published:** 2026-04-13
- **Category:** JSON library

## Details

`_strindices` does not check its argument types, so a jq program can make it treat a non-string as a string, crashing or reading unrelated memory.

## Checking another library

**Probe:** Call _strindices with null, numbers, booleans, arrays and objects in an assertion-disabled build. Include both argument positions and a valid string control.

**Expected result:** Runtime type checks reject non-strings before accessing string storage. Debug-only assertions do not protect production builds evaluating untrusted filters.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-39956
- https://github.com/advisories/GHSA-6gc3-3g9p-xx28
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/39xxx/CVE-2026-39956.json
