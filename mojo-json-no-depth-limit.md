# Mojo::JSON (Mojolicious): No depth limit in the pure-Perl decoder

- **Library:** Mojo::JSON (Mojolicious)
- **Ecosystem:** Perl
- **IDs:** CVE-2026-14803
- **Class:** Uncontrolled recursion / DoS
- **Affected:** < 9.47
- **Fixed:** 9.47
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-06
- **Category:** JSON library

## Details

Mojo::JSON's decoder recurses once per nesting level with no limit.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-14803
