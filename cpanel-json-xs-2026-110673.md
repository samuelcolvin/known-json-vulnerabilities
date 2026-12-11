# Cpanel::JSON::XS: Nested tagged values under allow_tags exhaust the stack

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110673
- **Class:** Uncontrolled recursion / DoS
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** CVSS 6.5-9.1 across the batch
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

Nested tagged values under allow_tags exhaust the stack. One of 15 CVEs fixed in Cpanel::JSON::XS 4.80 (released 2026-10-14) and announced on oss-security by Stig Palmquist. The announcement gives only a one-line summary per CVE.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110673
