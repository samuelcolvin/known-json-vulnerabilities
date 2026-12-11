# Cpanel::JSON::XS: Incremental values repeatedly validate the buffer suffix

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110688
- **Class:** Algorithmic complexity / DoS
- **Affected:** 4.51 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

At a non-ASCII character, the decoder validates UTF-8 through the remaining input. Each value decoded from an incremental buffer starts a fresh decoder and repeats that scan. Many buffered non-ASCII values therefore cause quadratic CPU work, even when delivered in a single chunk.

## Checking another library

**Probe:** Buffer many small non-ASCII JSON values in one incremental read; compare N and 2N values and an ASCII control.

**Expected result:** UTF-8 validation does not rescan the full remaining suffix for each value. Work grows approximately linearly with the total bytes.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110688
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110688.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/384309f6a297384e69c851b5d64e1c421d9b2dcc.patch
