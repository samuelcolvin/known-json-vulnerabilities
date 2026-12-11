# Cpanel::JSON::XS: Throwing THAW leaks decoded tagged arguments

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110685
- **Class:** Memory leak / DoS
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `allow_tags`, the parser decodes the class name and arguments before calling `THAW`. Cleanup happens only after a normal return. If the application’s `THAW` throws, the decoded arguments remain allocated even if the caller catches the exception.

## Checking another library

**Probe:** Enable tags and use a controlled THAW method that throws after receiving a large decoded argument graph; repeat while catching errors.

**Expected result:** The argument graph and class-name temporaries are freed even when user code unwinds out of decoding.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110685
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110685.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/9ab010221c069a7af9ef7463454ecd3b8ace9c58.patch
