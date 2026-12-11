# JSON (Elixir stdlib): Unbounded integer literal length

- **Library:** JSON (Elixir stdlib)
- **Ecosystem:** Elixir
- **IDs:** CVE-2026-115274
- **Class:** Algorithmic complexity / DoS
- **Affected:** 1.18.0-rc0 to < 1.18.6, 1.19 to < 1.19.7, 1.20 to < 1.20.5
- **Fixed:** 1.18.6, 1.19.7, 1.20.5
- **Severity:** Medium, CVSS v4 6.9
- **Published:** 2026-10-30
- **Category:** JSON library

## Details

The `JSON` module accepts integer literals of unbounded length, so a huge integer costs disproportionate CPU and memory to decode.

## Checking another library

**Probe:** Compare long integer tokens with strings of identical length, increasing digit count and exercising decode and decode! with the application’s request path.

**Expected result:** Numeric conversion has a digit/work limit before binary_to_integer. Record scheduler time and the error contract; a body-size limit alone may allow expensive big-integer work.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-115274
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/115xxx/CVE-2026-115274.json
