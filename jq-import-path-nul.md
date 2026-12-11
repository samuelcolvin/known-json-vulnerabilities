# jq / libjq: NUL bytes in import paths

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-43895, GHSA-7q7g-mrq3-phxr
- **Class:** Improper input handling
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 4.4
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

Module import paths containing NUL are truncated, so a different file is loaded than the one named.

## Checking another library

**Probe:** Pass an import path containing an embedded NUL and a suffix through module and data-file resolution in a temporary fixture directory.

**Expected result:** Policy checks and actual file opening use the same full path, or NUL is rejected before lookup. This requires attacker influence over the import string.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-43895
- https://github.com/advisories/GHSA-7q7g-mrq3-phxr
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/43xxx/CVE-2026-43895.json
