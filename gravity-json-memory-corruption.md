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

## Checking another library

**Probe:** Locate the referenced fix and use its minimized input against the embedded parser under ASan/UBSan, checking truncation and cleanup as well as the main parse loop.

**Expected result:** No memory corruption occurs. The reviewed public summary does not identify a precise function or input shape; generic malformed-input fuzzing is not sufficient evidence to close this specific report.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-90714
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/90xxx/CVE-2026-90714.json
