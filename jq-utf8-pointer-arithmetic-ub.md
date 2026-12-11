# jq / libjq: Pointer-arithmetic UB in UTF-8 next/backtrack

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** GHSA-ggc9-rpv2-xgpm, GHSA-gvwx-xj9r-3frq
- **Class:** Undefined behaviour
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Low
- **Published:** 2026-05-24
- **Category:** JSON library

## Details

The UTF-8 iteration helpers compute pointers outside the buffer when walking forward or backtracking over malformed input. Two advisories, no CVEs.

## Sources

- https://github.com/advisories/GHSA-ggc9-rpv2-xgpm
- https://github.com/advisories/GHSA-gvwx-xj9r-3frq
