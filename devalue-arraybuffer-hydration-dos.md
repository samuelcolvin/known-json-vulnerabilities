# devalue: ArrayBuffer hydration DoS

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-22775, GHSA-g2pg-6438-jwpf
- **Class:** Resource exhaustion / DoS
- **Affected:** 5.1.0 to < 5.6.2
- **Fixed:** 5.6.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-01-15
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

ArrayBuffer hydration assumes its encoded input is a base64 string. Missing type validation before base64 decoding lets malformed serialized values drive disproportionate resource use. Check this separately from the typed-array constructor overload issue in CVE-2026-22774.

## Checking another library

**Probe:** Supply non-string serialized values where ArrayBuffer hydration expects base64, including numbers and reference-like values. Exercise custom revivers separately from the default path.

**Expected result:** Validate representation and decoded size before allocation. Malformed types must not select allocation/coercion behavior with cost unrelated to the encoded input length.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-22775
- https://github.com/advisories/GHSA-g2pg-6438-jwpf
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/22xxx/CVE-2026-22775.json
