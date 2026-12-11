# jackson-coreutils: Untrusted URLs reach JsonLoader.fromURL

- **Library:** jackson-coreutils
- **Ecosystem:** Java
- **IDs:** CVE-2026-86321
- **Class:** URL-loader SSRF / integration hazard
- **Affected:** 2.0 (confirmed by CNA)
- **Fixed:** No fixed release established
- **Severity:** Medium, CVSS 3.1 5.3 / v4 6.9 (CNA)
- **Published:** 2026-07-28 (public issue); CVE 2026-09-07
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`JsonLoader.fromURL` opens the supplied URL without an application-specific destination policy. Passing attacker-controlled URLs can expose internal or local resources to the loader. This requires using the URL-loading helper; normal JSON text parsing does not fetch a URL. The library’s ability to open URLs is not itself evidence that a consumer exposes an SSRF path.

## Checking another library

Use a local test HTTP server and fake resolver/provider to trace destination selection, redirects and non-HTTP schemes. An untrusted URL must not bypass the application’s allowed destinations after resolution or redirect. Bound response bytes and time as well. Keep the authorization policy at the integration boundary and test the actual loader configuration.

## Sources

- https://access.redhat.com/security/cve/cve-2026-86321
- https://github.com/java-json-tools/jackson-coreutils/issues/64
