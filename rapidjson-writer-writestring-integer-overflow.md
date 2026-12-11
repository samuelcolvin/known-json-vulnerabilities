# RapidJSON: Integer overflow in Writer::WriteString

- **Library:** RapidJSON
- **Ecosystem:** C++
- **IDs:** CVE-2026-137415
- **Class:** Integer overflow
- **Affected:** 1.0, 1.1.0
- **Fixed:** No fix
- **Severity:** High, CVSS 7.3 (v4 6.9), public PoC
- **Published:** 2026-11-26
- **Category:** JSON library

## Details

The buffer size calculation in `Writer::WriteString` can overflow for very long strings, leading to undersized buffer reservation.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-137415
