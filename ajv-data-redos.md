# ajv: ReDoS with $data

- **Library:** ajv
- **Ecosystem:** JavaScript
- **IDs:** CVE-2025-69873, GHSA-2g4f-4pwh-qvx6
- **Class:** ReDoS
- **Affected:** Before 6.14.0 / 8.18.0
- **Fixed:** 6.14.0, 8.18.0
- **Severity:** Medium, CVSS v4 5.5
- **Published:** 2026-02-11
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

With `$data` enabled, a `pattern` taken from the instance document is compiled as a regex, so the attacker supplies both the pattern and the input.

## Checking another library

**Probe:** Enable the data-driven pattern feature and supply a small ambiguous regex plus increasing near-matching strings. Confirm the schema actually reads both pattern and subject from the instance; compare with the feature disabled.

**Expected result:** Validation has a bounded work policy for untrusted regexes. Measure time across increasing inputs; catching an exception after a long synchronous match does not prevent CPU exhaustion.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2025-69873
- https://github.com/advisories/GHSA-2g4f-4pwh-qvx6
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/69xxx/CVE-2025-69873.json
