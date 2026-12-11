# Vaadin android-json (org.json fork): Unbounded recursion leads to StackOverflowError

- **Library:** Vaadin android-json (org.json fork)
- **Ecosystem:** Java
- **IDs:** CVE-2026-110974
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 0.0.20131108.vaadin1
- **Fixed:** None; move to org.json >= 20231013
- **Severity:** Medium, CVSS v4 6.3
- **Published:** 2026-10-22
- **Category:** JSON library

## Details

The parser recurses once per nesting level with no limit. Vaadin will not release a fix.

## Checking another library

**Probe:** Parse increasingly nested arrays/objects through both constructors and compare StackOverflowError with normal syntax errors under the service’s actual stack size.

**Expected result:** A parser-owned depth limit returns a controlled error before the thread stack is exhausted. Catching Exception does not catch Java Error subclasses.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-110974
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110974.json
