# jq / libjq: Use-after-free / double free in jq_compile_args (args2obj)

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** GHSA-gf4g-95wj-4q4r
- **Class:** Double free
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Low
- **Published:** 2026-03-09
- **Category:** JSON library

## Details

`args2obj` in `jq_compile_args` can free a value twice. Reported by Scott Seal (Trail of Bits). No CVE.

## Checking another library

**Probe:** Exercise jq_compile_args with rejected or malformed argument structures and repeated compile failures under ASan; trace ownership when args2obj transfers values.

**Expected result:** Each argument is released exactly once on failure and success. This is an embedding/compiler API issue, not evidence that ordinary JSON input alone reaches it; obtain the repository advisory for its exact reproducer.

## Sources

- https://github.com/advisories/GHSA-gf4g-95wj-4q4r
