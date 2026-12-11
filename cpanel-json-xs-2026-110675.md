# Cpanel::JSON::XS: Bare keys bypass UTF-8 validation

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110675
- **Class:** Improper input validation
- **Affected:** 4.33 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `utf8` and `allow_barekey`, bare keys receive the UTF-8 flag without validation, unlike quoted keys and values. Invalid bytes can survive decoding and make later case conversion or serialization fail. This requires the permissive bare-key path.

## Checking another library

**Probe:** Under bare-key/UTF-8 options, feed invalid UTF-8, control bytes and backslashes into bare and quoted keys; then case-convert and re-encode any accepted key.

**Expected result:** Accepted strings satisfy their encoding invariant. Permissive syntax must not manufacture an invalid runtime UTF-8 string.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110675
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110675.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/c2cd02281b9d6904ca0aff2740154e742abc070c.patch
