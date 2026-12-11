# orjson: use-after-free read when decoding a released memoryview

- **Library:** [orjson](https://github.com/ijl/orjson) (Python, Rust extension)
- **IDs:** CVE-2026-111189 (assigned by OpenAI's CNA), no GHSA
- **Class:** CWE-416 Use After Free
- **Affected:** 3.5.0 through 3.13.0
- **Fixed:** Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork
- **Severity:** No CVSS published
- **Published:** 2026-12-10
- **Credit:** Trail of Bits and OpenAI

- **Ecosystem:** Python
- **Category:** JSON library

## Details

`orjson.loads()` reads the buffer address and length straight from a C-contiguous
`memoryview`. It doesn't check whether the view has been released. CPython's
`memory_getbuf()` in `Objects/memoryobject.c` does make that check, so going through
the buffer protocol would have caught it.

Code locations cited in the CVE record:

- 3.5.0: `src/deserialize/deserializer.rs#L34-L47`
- 3.13.0: `src/ffi/pymemoryview.rs#L73-L94`

## Trigger

The application passes a `memoryview` to `loads()` after the view was released and
its backing storage freed. That's an application bug, but orjson turns it into a
memory-safety problem where CPython would raise `ValueError`.

## Impact

A crash, or disclosure of another request's data if the allocator has reused the
freed memory.

## Mitigation

Pass `bytes` instead of `memoryview`, or switch to stdlib `json` or
[meteorjson](https://github.com/trailofbits/meteorjson).

## Checking another library

**Probe:** Pass a released contiguous memoryview through the input API after releasing its backing storage; also test live and non-contiguous views as controls.

**Expected result:** Validate the view through the buffer protocol or equivalent lifetime checks before reading its pointer. Reject a released view without dereferencing freed storage.

## Sources

- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- https://cveawg.mitre.org/api/cve/CVE-2026-111189
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/111xxx/CVE-2026-111189.json
