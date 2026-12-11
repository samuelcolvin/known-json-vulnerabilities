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

## Checking another library

**Probe:** Exercise forward/backward UTF-8 iteration on empty, one-byte, truncated and malformed buffers at allocation boundaries under UBSan/ASan.

**Expected result:** Bounds are established before forming or subtracting pointers, not merely before dereferencing them. Record which helper and direction each advisory covers.

## Sources

- https://github.com/advisories/GHSA-ggc9-rpv2-xgpm
- https://github.com/advisories/GHSA-gvwx-xj9r-3frq
