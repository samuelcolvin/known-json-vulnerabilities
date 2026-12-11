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

## Checking another library

**Probe:** Vary positive and negative indent values together with input depth, including the product boundary, using reduced limits when appropriate.

**Expected result:** Multiplication/addition is checked before reservation and negative indentation has safe documented behavior. Record whether the application actually lets callers influence indent.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-32875
- https://github.com/advisories/GHSA-c8rr-9gxc-jprv
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/32xxx/CVE-2026-32875.json
