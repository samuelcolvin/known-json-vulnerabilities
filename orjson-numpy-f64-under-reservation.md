# orjson: heap overflow from under-reserving NumPy float64 arrays

- **Library:** [orjson](https://github.com/ijl/orjson) (Python, Rust extension)
- **IDs:** CVE-2026-120506 per CERT/CC (see the note on IDs below), CERT/CC VU#691395
- **Class:** Heap-based buffer overflow / out-of-bounds write
- **Affected:** 3.12.0 and 3.13.0 (per CERT/CC, as reported by issoh.co.jp)
- **Fixed:** Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork
- **Severity:** No CVSS published
- **Published:** 2026-12-08 (CERT/CC)
- **Credit:** Alexis Challande (Trail of Bits) and OpenAI researchers

- **Ecosystem:** Python
- **Category:** JSON library

## Details

`NumpyF64Array::write` reserves `size_of::<f64>()`, eight bytes, for each element.
A float64 written as JSON text can take up to 24 bytes, and the write itself has no
capacity check. A long enough array of long floats overruns the buffer.

The bug can only be reached with `OPT_SERIALIZE_NUMPY`.

## Note on IDs

CERT/CC gives this bug as CVE-2026-120506. But the published CVE-2026-120506 record
describes the nested-array bug
([orjson-nested-array-closing-oob-write](orjson-nested-array-closing-oob-write.md)),
and CVE-2026-120505 wasn't published as of 2026-12-11.

## Trigger

`orjson.dumps(arr, option=orjson.OPT_SERIALIZE_NUMPY)` where `arr` is a float64
array whose values need more than eight bytes each as JSON text.

## Impact

Heap corruption: a crash or denial of service, and possibly code execution.

## Mitigation

Don't use `OPT_SERIALIZE_NUMPY` on untrusted arrays. Validate array sizes and
values first, or switch to [meteorjson](https://github.com/trailofbits/meteorjson).

## Checking another library

**Probe:** Enable NumPy serialization and use contiguous float64 arrays with values whose JSON text is much longer than eight bytes; vary array length and shape.

**Expected result:** Reservation accounts for textual width, commas and delimiters with checked arithmetic, and every numeric write has capacity. Binary element size is not its encoded size.

## Sources

- https://kb.cert.org/vuls/id/691395
- https://www.issoh.co.jp/md/tech/21185
- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/120xxx/CVE-2026-120506.json
