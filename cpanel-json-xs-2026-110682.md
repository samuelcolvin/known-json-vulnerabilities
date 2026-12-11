# Cpanel::JSON::XS: Chunk boundaries change top-level scalar framing

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110682
- **Class:** Parser differential
- **Affected:** 4.42 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With the default `allow_nonref`, `incr_parse` can finalize an undelimited top-level scalar before the stream establishes its end. The bytes `12` become one number in one read, but can become two numbers if read as `1` then `2`. An application’s transport framing must not depend on arbitrary read boundaries.

## Checking another library

**Probe:** Feed top-level 12 as one chunk and as 1 then 2 without an application message boundary; repeat around decimal and exponent fragments.

**Expected result:** Results are invariant under transport chunking for the same framed document. A read boundary is not proof that a scalar token has ended.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110682
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110682.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/f632d6690d82c14cd2d76d648805325201c52b83.patch
