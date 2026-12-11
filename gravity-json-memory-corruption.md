# Gravity (gravity_json.c): Memory corruption in the bundled JSON parser

- **Library:** Gravity (gravity_json.c)
- **Ecosystem:** C
- **IDs:** CVE-2026-90714
- **Class:** Memory corruption
- **Affected:** 0.9.0 to 0.9.7
- **Fixed:** 0.9.8
- **Severity:** Medium, CVSS 6.3
- **Published:** 2026-09-14
- **Category:** JSON parser embedded in another project

## Details

The JSON parser in the Gravity language runtime (`gravity_json.c`) corrupts memory on crafted input.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-90714
