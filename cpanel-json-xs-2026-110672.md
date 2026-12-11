# Cpanel::JSON::XS: Decoded-key leak on rejected objects

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110672
- **Class:** Memory leak / DoS
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

A long, escaped or non-ASCII key needs a separately allocated scalar. `decode_hv` loses that allocation if the following colon is absent or a duplicate key is rejected. Repeated failed decodes retain attacker-sized keys even when the caller catches every exception.

## Checking another library

**Probe:** Repeat rejected objects with long/escaped keys, testing missing-colon and rejected-duplicate paths; drop all results and catch errors.

**Expected result:** Live allocations stabilize after warm-up. Decoded-key ownership must be released on every error branch.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110672
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110672.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/532b53cf8d2ca5ab6bc24048325566d1f7132425.patch
