# jackson-databind: Quadratic XML Duration and XMLGregorianCalendar parsing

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

The affected types are `javax.xml.datatype.Duration` and `XMLGregorianCalendar`, not `java.time.Duration`. Their default deserializers pass string contents to `DatatypeFactory`, where long numeric components require quadratic BigInteger/BigDecimal conversion. `maxNumberLength` does not protect these string tokens. A duration shaped as `P`, many digits, then `Y` exercises this path.

## Checking another library

**Probe:** Bind increasingly long P…Y strings into javax.xml.datatype.Duration and long numeric date components into XMLGregorianCalendar. Compare string and numeric-token limits.

**Expected result:** Component digit lengths are checked before DatatypeFactory conversion. Confirm the exact target types; java.time.Duration is not the type identified by this record.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-68497
- https://github.com/advisories/GHSA-q4xh-88c3-wmh7
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/68xxx/CVE-2026-68497.json
