# orjson: heap buffer overflow when serializing mixed arrays

- **Library:** [orjson](https://github.com/ijl/orjson) (Python, Rust extension)
- **IDs:** CVE-2026-111186 (assigned by OpenAI's CNA), no GHSA
- **Class:** CWE-122 Heap-based Buffer Overflow
- **Affected:** 3.12.0 and 3.13.0
- **Fixed:** Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork
- **Severity:** No CVSS published. Code execution was demonstrated
- **Published:** 2026-12-10
- **Credit:** Trail of Bits and OpenAI

- **Ecosystem:** Python
- **Category:** JSON library

## Details

The default compact serializer reserves output capacity for a whole list or tuple
before writing its elements. Encoded strings can use up the space meant for the
numbers that come after them. Release builds then write those numbers with no
capacity check, past the end of the heap buffer.

Code locations cited in the CVE record:

- Array serialization in 3.12.0: `src/serialize/writer/container.rs#L150-L170`
- Float write in 3.13.0: `src/serialize/writer/num.rs#L76-L86`

## Trigger

`orjson.dumps()` on a crafted list of strings followed by numbers. The application
only has to serialize data an attacker can influence.

## Impact

A crash, a leak of an earlier request's data, or arbitrary code execution with a
suitable heap layout. Both Trail of Bits and OpenAI demonstrated code execution.

## Mitigation

Use `json.dumps()`, serialize with `orjson.OPT_INDENT_2` (which takes a different
code path), or switch to [meteorjson](https://github.com/trailofbits/meteorjson).

This may overlap with
[orjson-nested-array-closing-oob-write](orjson-nested-array-closing-oob-write.md):
both come from unchecked writes in the compact serializer in release builds. No
source confirms or rules out the overlap.

## Checking another library

**Probe:** Serialize lists/tuples containing strings followed by numbers while varying string escaping, length and buffer alignment in release builds with memory instrumentation.

**Expected result:** Each write checks actual remaining capacity after earlier strings consume it. Container-level pre-reservation is not a valid continuing bound for unchecked later numeric writes.

## Sources

- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- https://cveawg.mitre.org/api/cve/CVE-2026-111186
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/111xxx/CVE-2026-111186.json
