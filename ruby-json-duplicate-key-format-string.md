# json (Ruby gem): Format-string injection with allow_duplicate_key: false

- **Library:** json (Ruby gem)
- **Ecosystem:** Ruby
- **IDs:** CVE-2026-33210, GHSA-3m6g-2423-7cp3
- **Class:** Format string (CWE-134)
- **Affected:** 2.14.0 to < 2.15.2.1, 2.16.0 to < 2.17.1.2, 2.18.0 to < 2.18.3, 2.19.0 to < 2.19.2
- **Fixed:** 2.15.2.1, 2.17.1.2, 2.18.3, 2.19.2
- **Severity:** High, CVSS v4 8.3
- **Published:** 2026-03-18
- **Category:** JSON library

## Details

When parsing with `allow_duplicate_key: false` (not the default), the duplicate key name is passed as a format string when raising the error, giving DoS or information disclosure.

## Checking another library

**Probe:** Disable duplicate keys and repeat keys containing percent-format syntax such as %s and %% along with long and Unicode keys. Inspect the resulting exception under instrumentation.

**Expected result:** Attacker-controlled names are format arguments, never the format string itself. Errors should preserve literal key content without reading unrelated arguments or memory.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-33210
- https://github.com/advisories/GHSA-3m6g-2423-7cp3
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/33xxx/CVE-2026-33210.json
