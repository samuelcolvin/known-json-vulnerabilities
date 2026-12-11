# System.Text.Json / .NET runtime: Unbounded property-name cache exhausts memory

- **Library:** System.Text.Json / .NET runtime
- **Ecosystem:** .NET
- **IDs:** CVE-2026-136570, GHSA-mr7c-36pq-2g89
- **Class:** Unbounded cache / memory exhaustion
- **Affected:** 10.0.0 to 10.0.15, 11.0.0
- **Fixed:** 10.0.16, 11.0.1
- **Severity:** High, CVSS 7.5
- **Published:** 2026-12-11
- **Category:** JSON library

## Details

The vendor advisory identifies unbounded caching of JSON property names in System.Text.Json. Attacker-selected names accumulate in a cache, allowing memory exhaustion. This is distinct from the validation CPU issue CVE-2026-128145 despite matching fixed versions. The reviewed description does not specify the cache lifetime, exact entry point or eviction implementation.

## Checking another library

**Probe:** Submit many distinct property names through a reused reader/serializer context and across repeated requests, then measure retained memory after garbage collection. Compare with repeated identical names and fresh contexts to establish cache lifetime. Inspect capacity and eviction bounds.

**Expected result:** Cache retention has a defined bound independent of the lifetime total of attacker-selected names. This tests the disclosed class; the exact CVE regression still requires the vendor's failing path.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-136570
- https://github.com/advisories/GHSA-mr7c-36pq-2g89
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/136xxx/CVE-2026-136570.json
