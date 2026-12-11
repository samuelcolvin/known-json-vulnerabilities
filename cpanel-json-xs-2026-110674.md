# Cpanel::JSON::XS: Duplicate non-ASCII bare keys cause type confusion

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110674
- **Class:** Type confusion
- **Affected:** 4.33 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `allow_barekey` (also enabled by `relaxed`), insertion treats a non-ASCII key as UTF-8 while lookup uses its raw bytes. A duplicate therefore evades detection. With `dupkeys_as_arrayref`, from 4.41, a bare duplicate can replace the accumulator array with a scalar; a subsequent quoted duplicate treats that scalar as an array reference.

## Checking another library

**Probe:** Enable bare keys and duplicate-as-array handling; alternate bare and quoted spellings of the same non-ASCII key with scalar and container values.

**Expected result:** Lookup and insertion use the same decoded key identity; duplicate accumulators never change into an unchecked scalar pointer.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110674
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110674.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/c52037857d6a99d96ebd1ce3e2fa769505f028cf.patch
