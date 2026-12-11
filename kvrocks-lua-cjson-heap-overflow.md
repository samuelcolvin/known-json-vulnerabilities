# Apache Kvrocks bundled Lua cjson: Heap overflow in bundled Lua cjson

- **Library:** Apache Kvrocks bundled Lua cjson
- **Ecosystem:** C
- **IDs:** CVE-2026-46752
- **Class:** Heap overflow
- **Affected:** 2.0.4 to 2.15.0
- **Fixed:** 2.16.0
- **Severity:** Critical, CVSS v4 10.0
- **Published:** 2026-06-25
- **Category:** JSON parser embedded in another project

## Details

The Lua `cjson` module bundled into Kvrocks' scripting support has a heap overflow reachable from Lua scripts.

## Checking another library

**Probe:** Identify the exact bundled Lua cjson revision and exercise its encoder through the scripting entry point under ASan using the upstream regression input.

**Expected result:** No output-buffer overwrite occurs. The reviewed vendor record lacks the precise sizing expression and payload; script access and any server authorization must be established before claiming remote reachability.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-46752
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/46xxx/CVE-2026-46752.json
