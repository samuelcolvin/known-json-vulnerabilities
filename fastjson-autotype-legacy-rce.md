# fastjson: AutoType inclusion of functionality from an untrusted control sphere

- **Library:** fastjson
- **Ecosystem:** Java
- **IDs:** CVE-2025-70974, GHSA-jm7w-5684-pvh8
- **Class:** Deserialization / RCE
- **Affected:** < 1.2.48
- **Fixed:** 1.2.48
- **Severity:** Critical, CVSS 10.0
- **Published:** 2026-01-09
- **Category:** JSON library

## Details

A long-known fastjson AutoType RCE in releases before 1.2.48 that received a CVE and a reviewed advisory only in January 2026.

## Checking another library

**Probe:** Trace how untrusted @type names select classes. Use harmless test classes with constructor/setter counters, varying configured AutoType and class allowlists.

**Expected result:** Denied types are rejected before loading, initialization or method calls. Assess dangerous behavior in available classes separately; plain scalar/object decoding is not equivalent to object reconstruction.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2025-70974
- https://github.com/advisories/GHSA-jm7w-5684-pvh8
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2025/70xxx/CVE-2025-70974.json
