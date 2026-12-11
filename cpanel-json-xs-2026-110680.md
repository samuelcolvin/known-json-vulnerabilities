# Cpanel::JSON::XS: Hash growth overruns canonical key storage

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110680
- **Class:** OOB write
- **Affected:** 4.20 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `canonical`, encoding first counts keys and then collects them into a fixed stack array or a heap allocation sized from that count. A tied or shared hash can grow between the passes. The encoder writes the extra entries before checking that the counts agree, corrupting stack or heap memory.

## Checking another library

**Probe:** Use a tied/shared hash that grows between key counting and collection during canonical output; exercise counts around the stack/heap threshold.

**Expected result:** Capacity is checked before each key write or keys are snapshotted safely; comparing counts after writing is too late.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110680
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110680.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/44c4591cc62ea7f453a0ed931abf24394e1560a1.patch
