# simdjson_plus PHP extension (MISP): Encoder buffer overflow on certain doubles

- **Library:** simdjson_plus PHP extension (MISP)
- **Ecosystem:** PHP / C
- **IDs:** CVE-2026-146998
- **Class:** Buffer overflow
- **Affected:** simdjson_plus 1.0.0, MISP < 2.5.54
- **Fixed:** MISP 2.5.54
- **Severity:** Critical, CVSS v4 10.0
- **Published:** 2026-12-08
- **Category:** JSON parser embedded in another project

## Details

The simdjson_plus encoder overflows its buffer when encoding some double values.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-146998
