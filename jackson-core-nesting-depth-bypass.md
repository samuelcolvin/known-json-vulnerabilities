# jackson-core: Nesting-depth limit bypass in UTF8DataInputJsonParser/ReaderBasedJsonParser

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-29062, GHSA-6v53-7c9g-w56r
- **Class:** Stack overflow / DoS
- **Affected:** 3.0.0 to < 3.1.0
- **Fixed:** 3.1.0
- **Severity:** High, CVSS 7.5 (v4 8.7)
- **Published:** 2026-03-04
- **Category:** JSON library

## Details

Two parser implementations skip the `maxNestingDepth` check, so deeply nested input causes `StackOverflowError` in downstream databinding.

## Checking another library

**Probe:** Use a low maxNestingDepth and send the same nested document through DataInput, Reader, byte-stream and async parsers, then databind the result.

**Expected result:** All paths enforce the configured depth before downstream recursion. Compare exception type and maximum observed depth at the exact limit and one level beyond it.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-29062
- https://github.com/advisories/GHSA-6v53-7c9g-w56r
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/29xxx/CVE-2026-29062.json
