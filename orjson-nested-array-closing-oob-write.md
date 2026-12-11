# orjson: out-of-bounds write from unchecked array-closing writes

- **Library:** [orjson](https://github.com/ijl/orjson) (Python, Rust extension)
- **IDs:** CVE-2026-120505 per CERT/CC (see the note on IDs below), CERT/CC VU#691395, JVNVU#94173034
- **Class:** CWE-122 Heap-based Buffer Overflow, CWE-787 Out-of-bounds Write
- **Affected:** 3.10.6 through 3.13.0, plus some 3.8.x builds (per the CVE record)
- **Fixed:** Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork
- **Severity:** No CVSS published. The reporter demonstrated potential remote code execution
- **Published:** 2026-12-08 (CERT/CC), revised 2026-12-10
- **Credit:** Alexis Challande (Trail of Bits) and OpenAI researchers

- **Ecosystem:** Python
- **Category:** JSON library

## Details

The compact serializer can write past the end of its heap buffer when it serializes
deeply nested arrays. Its capacity checks for the closing bytes use `debug_assert!`,
which is compiled out of release builds.

The CVE record lists 3.10.6 through 3.13.0 on all platforms, and these 3.8 builds:

- 3.8.4 to 3.8.9 on macOS and glibc Linux
- 3.8.4 to 3.8.6 on musl Linux
- 3.8.4 and 3.8.6 on Windows

## Note on IDs

CERT/CC's page gives this bug as CVE-2026-120505 and the NumPy bug as
CVE-2026-120506. But the published CVE-2026-120506 record describes this
nested-array bug, and CVE-2026-120505 returned 404 from the cve.org API on
2026-12-11. A Japanese write-up (issoh.co.jp) blames incomplete registration.

## Trigger

`orjson.dumps()` on deeply nested arrays built from attacker-influenced data.

## Impact

Heap corruption. That means a crash or denial of service, and possibly code
execution.

## Mitigation

CERT/CC suggests:

- Validate input passed to `dumps()`.
- Keep nesting under 200 levels.
- Run orjson sandboxed with minimal privileges.
- Move to another library or to [meteorjson](https://github.com/trailofbits/meteorjson).

The vendor didn't respond to CERT/CC, which first contacted them on 2026-10-19.

## Checking another library

**Probe:** Serialize nested arrays while varying the depth, leaf size and remaining capacity immediately before closing brackets. Test the optimized release path with debug assertions absent.

**Expected result:** Every closing delimiter reserves capacity through a runtime check. A depth cap and a debug-only assertion are not substitutes for correct write bounds.

## Sources

- https://kb.cert.org/vuls/id/691395
- https://cveawg.mitre.org/api/cve/CVE-2026-120506
- https://www.issoh.co.jp/md/tech/21185
- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
