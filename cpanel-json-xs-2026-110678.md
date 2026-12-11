# Cpanel::JSON::XS: Incremental buffering exceeds max_size

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110678
- **Class:** Memory exhaustion
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

`incr_parse` checks scan progress rather than the amount of buffered input. A leading NUL stops progress; calls in void context also avoid the check. More chunks can then accumulate beyond `max_size` before a complete value exists.

## Checking another library

**Probe:** Feed incremental chunks beginning with NUL and continuing past a small max_size; exercise calls in scalar, list and void contexts.

**Expected result:** Buffered bytes, not just scan progress, stay within the budget before append. Context must not bypass the limit.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110678
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110678.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/d516f296b1714e06b0fb9eaae72f4558ae3d83d6.patch
