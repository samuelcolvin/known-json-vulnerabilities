# Cpanel::JSON::XS: UTF-8 BOM plus a throwing filter callback causes an invalid free

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-9516
- **Class:** Invalid free / DoS
- **Affected:** Before 4.41
- **Fixed:** 4.41
- **Severity:** High, CVSS 7.5
- **Published:** 2026-06-03
- **Category:** JSON library

## Details

`decode_json` skips a UTF-8 BOM by moving the scalar's string pointer and restores it only on normal return. If a filter callback throws, freeing the scalar later passes a bad pointer and aborts the interpreter.

## Checking another library

**Probe:** Prepend a UTF-8 BOM and install an object filter that throws. Catch the exception and release or reuse the input scalar under a memory sanitizer.

**Expected result:** Exception paths restore any borrowed pointer adjustment and preserve allocation ownership. Test the no-BOM and normally returning filter controls too.

## Sources

- https://openwall.com/lists/oss-security/2026/06/03/5
- https://nvd.nist.gov/vuln/detail/CVE-2026-9516
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/9xxx/CVE-2026-9516.json
