# Apache Lucy: Stack buffer overflow in the JSON parser's error reporter

- **Library:** Apache Lucy
- **Ecosystem:** C
- **IDs:** CVE-2026-61486
- **Class:** Stack buffer overflow
- **Affected:** All versions
- **Fixed:** lucysearch 0.8.0; no new Apache release
- **Severity:** Not stated
- **Published:** 2026-08-05
- **Category:** JSON parser embedded in another project

## Details

Malformed JSON reaches an unsafe stack-based diagnostic buffer. The Apache project is retired, but the current CVE record says the separately maintained lucysearch project fixed the issue in 0.8.0. Do not infer that every project carrying the Lucy name is permanently unpatched.

## Checking another library

**Probe:** Send malformed JSON with long offending tokens through error reporting under ASan. Vary the position and size of the malformed token; successful parsing does not exercise this path.

**Expected result:** Diagnostic formatting respects destination capacity and input length. The public CVE does not provide the precise overflowing format operation, so obtain the upstream regression for an exact reproduction.

## Sources

- https://www.openwall.com/lists/oss-security/2026/08/05/7
- https://nvd.nist.gov/vuln/detail/CVE-2026-61486
- https://github.com/lucysearch
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/61xxx/CVE-2026-61486.json
