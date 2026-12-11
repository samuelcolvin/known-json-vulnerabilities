# java-json-tools json-patch: Copy and move require authorization of the source path

- **Library:** java-json-tools json-patch
- **Ecosystem:** Java
- **IDs:** CVE-2026-86512
- **Class:** Application field-authorization hazard
- **Affected:** Through 1.13 (CNA)
- **Fixed:** No fixed release established; enforce application policy
- **Severity:** Medium, CVSS 3.1 6.3 / v4 5.3 (CNA)
- **Published:** 2026-07-29 (public issue); CVE 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

An application that restricts writable destinations but accepts arbitrary `from` paths can copy a hidden field into a visible one. The reported behavior implements JSON Patch semantics; a general-purpose patch library cannot infer application read permissions. Treat this as an integration hazard with a CVE, not proof that every conforming implementation has broken access control. Empty-path root replacement is a related policy case.

## Checking another library

Use a fixture with public and restricted fields. Attempt a copy from a restricted source to an allowed destination, then a move and a root replacement. The application policy must check source read access, destination write access and move-source deletion rights on resolved paths before applying the patch. Expect rejection with no committed mutation or disclosure.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/86xxx/CVE-2026-86512.json
- https://github.com/java-json-tools/json-patch/issues/170
- https://github.com/java-json-tools/json-patch/issues/169
