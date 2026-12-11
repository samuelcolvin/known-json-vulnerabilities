# jq / libjq: -f program file truncated at NUL

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-41256, GHSA-vf2h-chrj-q3fg
- **Class:** Improper input handling
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

A program loaded with `-f` is truncated at the first NUL byte, so the program that runs differs from the file contents.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-41256
- https://github.com/advisories/GHSA-vf2h-chrj-q3fg
