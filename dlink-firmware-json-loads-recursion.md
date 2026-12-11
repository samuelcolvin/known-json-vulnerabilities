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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-148951
