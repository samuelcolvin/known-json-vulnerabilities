# ujson: Integer overflow in indent buffer sizing

- **Library:** ujson
- **Ecosystem:** Python
- **IDs:** CVE-2026-32875, GHSA-c8rr-9gxc-jprv
- **Class:** Integer overflow / buffer overflow
- **Affected:** 5.1.0 to 5.11.0
- **Fixed:** 5.12.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-03-18
- **Category:** JSON library

## Details

The output buffer size calculation overflows for a large `indent`, causing a buffer overflow and segfault. A large negative `indent` causes an infinite loop. 5.12.0 caps `indent` at 1000.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-32875
- https://github.com/advisories/GHSA-c8rr-9gxc-jprv
