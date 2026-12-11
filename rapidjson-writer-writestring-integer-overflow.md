# RapidJSON: Integer overflow in Writer::WriteString

- **Library:** RapidJSON
- **Ecosystem:** C++
- **IDs:** CVE-2026-137415
- **Class:** Integer overflow
- **Affected:** 1.0, 1.1.0
- **Fixed:** Commit 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19; released version not established
- **Severity:** High, CVSS 7.3 (v4 6.9), public PoC
- **Published:** 2026-11-26
- **Category:** JSON library

## Details

The buffer size calculation in `Writer::WriteString` can overflow for very long strings, leading to undersized buffer reservation.

## Checking another library

**Probe:** Exercise WriteString’s length times escape-expansion plus quote/terminator arithmetic near the internal integer width, including length-aware strings and SIMD paths.

**Expected result:** Overflow is rejected before Reserve and every subsequent write stays within the reservation. Verify the linked patch in the actual vendored revision rather than assuming all master builds contain it.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-137415
- https://github.com/Tencent/rapidjson/commit/297637bc0a0f00dc504dbc1a47ebdaa577f8ae19
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/137xxx/CVE-2026-137415.json
