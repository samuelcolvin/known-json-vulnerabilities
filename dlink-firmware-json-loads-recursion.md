# D-Link firmware json_loads: Unbounded recursion in json_loads

- **Library:** D-Link firmware json_loads
- **Ecosystem:** C (firmware)
- **IDs:** CVE-2026-148951
- **Class:** Uncontrolled recursion / DoS
- **Affected:** Not stated
- **Fixed:** Not stated
- **Severity:** High, CVSS 7.5
- **Published:** 2026-12-10
- **Category:** JSON parser embedded in another project

## Details

The `json_loads` routine in D-Link device firmware recurses without limit on nested input.

## Checking another library

**Probe:** Increase array and object depth through the firmware’s actual request parser, including truncated nesting. Identify whether json_loads is a bundled library or a local implementation before mapping affected versions.

**Expected result:** Depth is checked before recursive descent and error cleanup. A bounded parser error should leave the service responsive; the shared function name alone does not identify an upstream library.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-148951
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/148xxx/CVE-2026-148951.json
