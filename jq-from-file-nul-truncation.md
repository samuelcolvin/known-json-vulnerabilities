# jq / libjq: -f program file truncated at NUL

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-41256, GHSA-vf2h-chrj-q3fg
- **Class:** Improper input handling
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

A program loaded with `-f` is truncated at the first NUL byte, so the program that runs differs from the file contents.

## Checking another library

**Probe:** Load a filter file containing a valid prefix, a literal NUL and a distinct suffix; compare the file bytes checked by policy with what the compiler consumes.

**Expected result:** Embedded NUL is rejected or explicitly handled with full-length semantics. A valid compiled prefix must not silently stand for a different complete file.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-41256
- https://github.com/advisories/GHSA-vf2h-chrj-q3fg
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/41xxx/CVE-2026-41256.json
