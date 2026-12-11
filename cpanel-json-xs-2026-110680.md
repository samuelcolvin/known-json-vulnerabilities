# Cpanel::JSON::XS: OOB write in encode_hv when a tied hash grows during canonical encoding

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110680
- **Class:** OOB write
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** CVSS 6.5-9.1 across the batch
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

OOB write in encode_hv when a tied hash grows during canonical encoding. One of 15 CVEs fixed in Cpanel::JSON::XS 4.80 (released 2026-10-14) and announced on oss-security by Stig Palmquist. The announcement gives only a one-line summary per CVE.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110680
