# MongoDB C/C++ drivers (libbson JSON parser): Three vulnerabilities in the BSON/JSON parser

- **Library:** MongoDB C/C++ drivers (libbson JSON parser)
- **Ecosystem:** C
- **IDs:** CVE-2026-84963, CVE-2026-84965, CVE-2026-84970
- **Class:** Length truncation, stale-pointer write and out-of-bounds read
- **Affected:** C driver 1.10.0–<1.30.9 / 2.0.0–<2.5.2; C++ driver 3.2.0–<4.5.2
- **Fixed:** C driver 1.30.9 / 2.5.2; C++ driver 4.5.2
- **Severity:** CNA CVSS 3.1: 5.3 / 5.1 / 6.2 respectively
- **Published:** 2026-09-03
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The three records concern different conversions and different driver packages:

| ID | Mechanism and precondition | Affected / fixed |
| --- | --- | --- |
| CVE-2026-84963 | A very large JSON string length is narrowed incorrectly; the C driver can truncate or omit a field while reporting success. Check returned data as well as the error code. | C driver 1.10.0–<1.30.9 and 2.0.0–<2.5.2; fixed 1.30.9 / 2.5.2. |
| CVE-2026-84965 | On 32-bit size arithmetic, rounding an allocation can wrap, release a buffer and leave a copy writing through the old pointer. | Same C driver ranges and fixes; 32-bit size precondition. |
| CVE-2026-84970 | A large input length is narrowed at the C++ JSON interface, permitting a prefix parse, out-of-bounds read or crash. No running MongoDB server is needed. | C++ driver 3.2.0–<4.5.2; fixed 4.5.2. |

The records establish these mechanisms but do not supply minimal inputs. A C++ driver upgrade and a C/libbson upgrade are not interchangeable version numbers.

## Checking another library

**Probe:** Check JSON-to-BSON field lengths, 32-bit allocation rounding and C++ public input lengths separately, using checked/reduced-limit arithmetic tests and exact-sized buffers.

**Expected result:** No successful parse silently drops/truncates fields, no wrapped allocation leaves a stale writer, and no counted input becomes a prefix-only or over-reading parse. Confirm each driver’s own fix line; these are three independent regressions.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-84963
- https://nvd.nist.gov/vuln/detail/CVE-2026-84965
- https://nvd.nist.gov/vuln/detail/CVE-2026-84970
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/84xxx/CVE-2026-84963.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/84xxx/CVE-2026-84965.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/84xxx/CVE-2026-84970.json
