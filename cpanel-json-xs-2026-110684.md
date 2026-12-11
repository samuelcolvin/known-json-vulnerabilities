# Cpanel::JSON::XS: Stringification retains objects and temporary strings

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110684
- **Class:** Memory leak / DoS
- **Affected:** 3.0202 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

`encode_stringify` mishandles references when options such as `allow_stringify`, `convert_blessed` or `allow_bignum` select string conversion. Overloaded objects and their reachable graph can remain alive after encoding; some versions also leak the copied string. The application must supply objects using these conversion paths.

## Checking another library

**Probe:** Serialize short-lived objects with overloaded string conversion through each applicable option; drop references and observe finalizers/live allocations.

**Expected result:** Temporary strings and object references are released after encoding, including conversion errors. Plain scalar tests do not cover overloaded objects.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110684
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110684.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/5b15916b5e7841e447664ace51fb50c12d1e0f39.patch
