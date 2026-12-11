# facil.io / iodine: Infinite loop in fio_json_parse

- **Library:** facil.io / iodine
- **Ecosystem:** C (Ruby gem)
- **IDs:** CVE-2026-41146
- **Class:** Infinite loop / DoS
- **Affected:** Before commit 5128747
- **Fixed:** Commit 5128747
- **Severity:** High, CVSS v4 8.7
- **Published:** 2026-04-22
- **Category:** JSON library

## Details

`fio_json_parse` loops forever on some malformed input, for example `"[i"`.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-41146
