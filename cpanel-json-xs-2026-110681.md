# Cpanel::JSON::XS: Thread cloning retains another interpreter’s scalars

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110681
- **Class:** Use after free
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

Cloning a parser into an ithread copies raw pointers to its callbacks and incremental buffer instead of cloning their ownership. The child can use or release scalars belonging to the parent, including after the parent has freed them. Reaching this requires a parser created before thread creation and used in the child.

## Checking another library

**Probe:** Create a parser with callbacks and buffered input before spawning a thread; use it in the child while releasing the parent’s references.

**Expected result:** Callbacks and buffers have interpreter-correct ownership. Thread cloning must not borrow pointers that either interpreter may free.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110681
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110681.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/c53eefbaa59c344abd4c71762118da04280987e8.patch
