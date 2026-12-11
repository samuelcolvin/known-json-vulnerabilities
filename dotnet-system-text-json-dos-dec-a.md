# System.Text.Json / .NET runtime: Excessive validation CPU (also System.Formats.Cbor)

- **Library:** System.Text.Json / .NET runtime
- **Ecosystem:** .NET
- **IDs:** CVE-2026-128145, GHSA-jhxf-6qff-p2jg
- **Class:** Algorithmic complexity / CPU exhaustion
- **Affected:** 10.0.0 to 10.0.15, 11.0.0
- **Fixed:** 10.0.16, 11.0.1
- **Severity:** High, CVSS 7.5
- **Published:** 2026-12-10
- **Category:** JSON library

## Details

The vendor advisory describes excessive CPU consumption while validating crafted JSON or CBOR. It lists System.Text.Json and System.Formats.Cbor as affected, but the reviewed description does not identify the exact API, input shape or complexity. A duplicate advisory, GHSA-7rv9-x6r7-hp7m, was withdrawn. Updating a shared runtime does not replace the runtime bundled into a self-contained application; independently referenced packages also need updating.

## Checking another library

**Probe:** Identify validation paths and measure CPU against increasing input size, including malformed values and repeated validation. Obtain the vendor fix or regression input before claiming to reproduce this particular CVE.

**Expected result:** Validation obeys the configured work budget. These exploratory tests cannot establish equivalence or absence of this CVE in another library until its specific failing path is available.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-128145
- https://github.com/advisories/GHSA-jhxf-6qff-p2jg
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/128xxx/CVE-2026-128145.json
