# flatcc: JSON number parser over-read

- **Library:** flatcc
- **Ecosystem:** C
- **IDs:** CVE-2026-116733
- **Class:** OOB read
- **Affected:** ≤ 0.6.4
- **Fixed:** Not stated
- **Severity:** Low, CVSS 3.7 (v4 6.3)
- **Published:** 2026-10-26
- **Category:** JSON library

## Details

flatcc's JSON parser reads past the end of the input when parsing some numbers.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-116733
