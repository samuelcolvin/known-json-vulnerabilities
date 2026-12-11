# json-c: Freeing a constructed tree can exhaust the stack

- **Library:** json-c
- **Ecosystem:** C
- **IDs:** Upstream issue #923; no CVE established
- **Class:** Destructor recursion / stack exhaustion
- **Affected:** 0.13.1 reproduced; complete affected range not established
- **Fixed:** 0.19 changelog lists iterative json_object_put; other recursive operations need separate review
- **Severity:** Not scored
- **Published:** 2026-04-19
- **Category:** JSON library

## Details

`json_object_put` recursively releases a nested tree. Programmatically constructing the tree bypasses the tokenizer’s normal nesting cap, so releasing it can overflow the stack. The maintainer scoped the change to destruction; the report’s broader concerns about printing should not be represented as fixed by that change.

## Checking another library

Build a chain of arrays using object-construction APIs, then drop the root under a constrained stack. Test both successful completion and cleanup after an injected error. Expect bounded-stack destruction regardless of parse-time limits. Review serialization and comparison separately rather than treating a destructor fix as coverage for all tree operations.

## Sources

- https://github.com/json-c/json-c/issues/923
- https://github.com/json-c/json-c/blob/master/ChangeLog
