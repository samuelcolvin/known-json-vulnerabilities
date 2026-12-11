# lwjson: Escaped backslash miscount hangs the stream parser

- **Library:** lwjson
- **Ecosystem:** C
- **IDs:** CVE-2026-29975
- **Class:** Infinite loop / DoS
- **Affected:** 1.8.1
- **Fixed:** None listed
- **Severity:** High, CVSS 7.5
- **Published:** 2026-05-08
- **Category:** JSON library

## Details

The streaming parser miscounts escaped backslashes inside strings and never leaves the string state.

## Checking another library

**Probe:** Feed strings whose closing quote follows even and odd runs of backslashes, splitting the runs and quote across input chunks; signal EOF.

**Expected result:** Escape state follows backslash parity and persists correctly across chunks. Completed strings terminate; incomplete strings produce a bounded “need input” or EOF error without spinning.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-29975
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/29xxx/CVE-2026-29975.json
