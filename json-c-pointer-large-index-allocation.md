# json-c: A short JSON Pointer drives a huge array allocation

- **Library:** json-c
- **Ecosystem:** C
- **IDs:** Upstream issue #916; no CVE established
- **Class:** Sparse-index allocation amplification / DoS
- **Affected:** 0.18.99 reported; complete affected range not established
- **Fixed:** 0.19 changelog lists a fix; reporter also questions 0.19, so verify the exact revision
- **Severity:** Not scored
- **Published:** 2026-01-25
- **Category:** JSON library

## Details

`json_pointer_set` converts an array-index segment into a numeric index and can expand storage in proportion to that index. A tiny target array and a large index can request enormous memory. The report and release notes are evidence of the issue, but do not resolve the reporter’s statement about 0.19; avoid claiming the entire release is proven safe from this text alone.

## Checking another library

Apply pointers with small, boundary and large indices to an empty array using an allocation-counting or allocation-failing harness. Check both accepted index size and the allocation attempted before failure. Expect rejection or a documented sparse representation within a resource budget, with target state and ownership intact after failure.

## Sources

- https://github.com/json-c/json-c/issues/916
- https://github.com/json-c/json-c/blob/master/ChangeLog
