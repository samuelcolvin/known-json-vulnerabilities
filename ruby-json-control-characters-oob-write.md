# json (Ruby gem): OOB write with allow_control_characters: true

- **Library:** json (Ruby gem)
- **Ecosystem:** Ruby
- **IDs:** CVE-2026-141523, GHSA-cjpr-jw2g-fw99
- **Class:** OOB write
- **Affected:** 2.18.0 to < 2.18.2, 2.19.0 to < 2.19.3
- **Fixed:** 2.18.2, 2.19.3
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-12-01
- **Category:** JSON library

## Details

Parsing with `allow_control_characters: true` can write past the end of a buffer.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-141523
- https://github.com/advisories/GHSA-cjpr-jw2g-fw99
