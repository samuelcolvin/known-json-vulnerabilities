# serde_json: Non-UTF-8 error string when deserializing `HashMap<bool, _>`

- **Library:** serde_json
- **Ecosystem:** Rust
- **IDs:** RUSTSEC-2026-0659
- **Class:** Undefined behaviour (invalid str)
- **Affected:** 1.0.105 to < 1.0.156
- **Fixed:** 1.0.156 (RustSec)
- **Severity:** No CVSS
- **Published:** 2026-12-08
- **Category:** JSON library

## Details

Direct JSON-text decoding into a map with boolean keys can create an invalid UTF-8 error string when a key begins with a non-ASCII character. Constructing such a Rust string is undefined behavior. Parsing into `Value` first and converting from that is not the affected route. RustSec confirms 1.0.156 fixes this issue; the other December issues having a different fix version is not a contradiction.

## Checking another library

**Probe:** Decode {"éx":1} directly into a bool-keyed map and inspect the returned error bytes; compare parsing into Value first.

**Expected result:** Error strings remain valid UTF-8 and no unchecked string conversion violates Rust invariants. The two-stage Value route is a control, not the vulnerable input path.

## Sources

- https://rustsec.org/advisories/RUSTSEC-2026-0659.html
