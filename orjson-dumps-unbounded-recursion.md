# orjson: No recursion limit in dumps() on deeply nested input

- **Library:** orjson
- **Ecosystem:** Python
- **IDs:** CVE-2025-67221, GHSA-hx9q-6w63-j58v, PYSEC-2026-107
- **Class:** Uncontrolled recursion / DoS (CWE-770)
- **Affected:** 3.10.6 to < 3.11.6 (per Snyk)
- **Fixed:** 3.11.6
- **Severity:** High, CVSS v4 7.7
- **Published:** 2026-01-22
- **Category:** JSON library

## Details

`orjson.dumps()` has no recursion limit when serializing deeply nested `dict`/`list` structures. Deep enough input exhausts the native stack and crashes the process. The CVE carries a 2025 number but was published in January 2026.

## Checking another library

**Probe:** Construct nested lists/dicts through object APIs, then serialize near and beyond the chosen depth limit, including cycles and callback-produced values.

**Expected result:** Serialization rejects excessive depth without exhausting the native stack and releases partial output on failure. Parse-time limits do not cover these input objects.

## Sources

- https://advisories.gitlab.com/pypi/orjson/CVE-2025-67221/
- https://security.snyk.io/vuln/SNYK-PYTHON-ORJSON-15123465
- https://nvd.nist.gov/vuln/detail/CVE-2025-67221
- https://github.com/advisories/GHSA-hx9q-6w63-j58v
- https://osv.dev/vulnerability/PYSEC-2026-107
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/67xxx/CVE-2025-67221.json
