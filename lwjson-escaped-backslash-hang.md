# lwjson: Escaped backslash miscount hangs the stream parser

- **Library:** lwjson
- **Ecosystem:** C
- **IDs:** CVE-2026-29975
- **Class:** Infinite loop / DoS
- **Affected:** 1.8.1
- **Fixed:** None listed
- **Severity:** High, CVSS 7.5
- **Published:** 2026-05-08
- **Category:** JSON library

## Details

The streaming parser miscounts escaped backslashes inside strings and never leaves the string state.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-29975
