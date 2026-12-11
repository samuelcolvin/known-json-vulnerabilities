# json (Ruby gem): Use-after-free in JSON::ResumableParser#partial_value

- **Library:** json (Ruby gem)
- **Ecosystem:** Ruby
- **IDs:** CVE-2026-71847, GHSA-9hj4-r449-hfvc
- **Class:** Use after free
- **Affected:** 2.20.0 to 2.21.1
- **Fixed:** 2.21.2
- **Severity:** Low
- **Published:** 2026-07-31
- **Category:** JSON library

## Details

`JSON::ResumableParser#partial_value` can use freed memory on the duplicate-key warning path.

## Checking another library

**Probe:** Feed an incomplete object with duplicate keys, consume/release the earlier input buffer, then request partial_value while warnings are enabled.

**Expected result:** Partial reconstruction and warning positions use live storage or stable offsets. Test after buffer refill/consumption, not only on a complete document.

## Sources

- https://www.kodemsecurity.com/cve-archive/cve-2026-71847
- https://nvd.nist.gov/vuln/detail/CVE-2026-71847
- https://github.com/advisories/GHSA-9hj4-r449-hfvc
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/71xxx/CVE-2026-71847.json
