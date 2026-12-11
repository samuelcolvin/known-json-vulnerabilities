# Mojo::JSON (Mojolicious): No depth limit in the pure-Perl decoder

- **Library:** Mojo::JSON (Mojolicious)
- **Ecosystem:** Perl
- **IDs:** CVE-2026-14803
- **Class:** Uncontrolled recursion / DoS
- **Affected:** < 9.47
- **Fixed:** 9.47
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-06
- **Category:** JSON library

## Details

The pure-Perl decoder recursively handles arrays and objects without a depth cap, exhausting memory on deeply nested input. This backend is selected when Cpanel::JSON::XS is absent or `MOJO_NO_JSON_XS=1`. The XS backend is not affected by this particular record.

## Checking another library

**Probe:** Force the pure-Perl backend with MOJO_NO_JSON_XS=1 and compare it with the XS backend on increasing array/object nesting and early EOF.

**Expected result:** The selected backend bounds recursion and retained memory before resource exhaustion. Backend presence and environment selection are part of the test configuration.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-14803
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/14xxx/CVE-2026-14803.json
