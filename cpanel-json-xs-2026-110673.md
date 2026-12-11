# Cpanel::JSON::XS: Tagged-value nesting bypasses max_depth

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110673
- **Class:** Uncontrolled recursion / DoS
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `allow_tags`, both the tag and its value can recursively contain another tagged value. `decode_tag` does not charge those calls against `max_depth`; a sequence of opening parentheses can exhaust the native stack before a syntax error is returned.

## Checking another library

**Probe:** Enable tagged values and a small depth cap; alternate nested tags with arrays/objects, and try a run of opening parentheses.

**Expected result:** All recursive grammar forms share the depth budget and fail before exhausting the native stack.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110673
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110673.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/995eb484a9351753e2a8ec3317918b5b4a4e086a.patch
