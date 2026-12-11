# jackson-databind: Unbounded number parsing in Duration/XMLGregorianCalendar

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-68497, GHSA-q4xh-88c3-wmh7
- **Class:** Algorithmic complexity / DoS
- **Affected:** 2.14.0-2.18.9, 2.19-2.21.5, 2.22-2.22.1, 3.x before 3.1.6/3.2.2
- **Fixed:** 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-08-21
- **Category:** JSON library

## Details

Binding a string to `Duration` or `XMLGregorianCalendar` hands it to the JDK `DatatypeFactory`, which parses digits in O(n²). Jackson's number-length limit does not apply because the digits are in a string token. A roughly 1 MB payload took about 11 seconds.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-68497
- https://github.com/advisories/GHSA-q4xh-88c3-wmh7
