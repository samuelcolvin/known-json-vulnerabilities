# Cpanel::JSON::XS: Type confusion in decode_hv with dupkeys_as_arrayref

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-9334
- **Class:** Type confusion (CWE-843)
- **Affected:** Before 4.41
- **Fixed:** 4.41
- **Severity:** High, CVSS 7.3
- **Published:** 2026-06-03
- **Category:** JSON library

## Details

With `dupkeys_as_arrayref`, `decode_hv` can treat a plain scalar as a pointer to an array.

## Sources

- https://openwall.com/lists/oss-security/2026/06/03/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-9334
