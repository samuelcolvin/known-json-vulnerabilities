# System.Text.Json / .NET runtime: .NET denial of service

- **Library:** System.Text.Json / .NET runtime
- **Ecosystem:** .NET
- **IDs:** CVE-2026-120796, GHSA-cpw3-h88j-9f6x
- **Class:** DoS
- **Affected:** 11.0.0 previews to rc3
- **Fixed:** 11.0.0
- **Severity:** Medium, CVSS 4.6 (advisory text 5.3)
- **Published:** 2026-11-10
- **Category:** JSON library

## Details

Microsoft's advisory describes inefficient algorithmic complexity, covers the .NET runtime and lists System.Text.Json as an affected package. The reviewed record does not identify the failing API or input shape, so it cannot yet support a specific cross-library regression test.

## Checking another library

**Probe:** Confirm the exact runtime/package range, then obtain the vendor fix or regression input. As exploratory coverage, test malformed, truncated, wide and deep values through the application’s reader and serializer with measured resource budgets.

**Expected result:** A generic DoS class and version range do not identify this CVE’s trigger. These exploratory tests cannot establish equivalence or absence in another library; keep the issue marked technically incomplete until the specific failing path is available.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-120796
- https://github.com/advisories/GHSA-cpw3-h88j-9f6x
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/120xxx/CVE-2026-120796.json
