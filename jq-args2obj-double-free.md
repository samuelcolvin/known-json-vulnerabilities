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

## Sources

- https://github.com/advisories/GHSA-gf4g-95wj-4q4r
