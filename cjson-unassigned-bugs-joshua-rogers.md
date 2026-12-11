# cJSON: Index of a 33-case memory-safety and correctness report

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** Mixed; individual CVEs indexed separately
- **Class:** Use after free, double free, integer overflow, data race, others
- **Affected:** ≤ 1.7.19
- **Fixed:** No fixed release established for the whole batch
- **Severity:** Not scored
- **Published:** 2026-07-25
- **Category:** JSON library

## Details

The numbered report includes overlapping CVE entries and API robustness issues. Follow each link for its prerequisites and reproducer.

| Case | Trigger or failure |
| --- | --- |
| [1](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-1-use-after-free) | Borrowed root freed |
| [2](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-2-use-after-free) | Patch aliases target |
| [3](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-3-use-after-free) | Merge aliases target |
| [4](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-4-use-after-free) | Replacement aliases parent |
| [5](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-5-null-pointer-dereference) | Detach from empty parent |
| [6](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-6-stack-exhaustion) | Self replacement creates cycle |
| [7](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-7-use-after-free) | NULL parse retains error pointer |
| [8](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-8-stack-exhaustion) | Duplicate exceeds stack |
| [9](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-9-stack-exhaustion) | Patch deepens tree |
| [10](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-10-denial-of-service) | Comparison grows exponentially |
| [11](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-11-null-pointer-dereference) | Patch NULL root |
| [12](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-12-null-pointer-dereference) | NULL string reference |
| [13](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-13-null-pointer-write) | Unchecked allocation failure |
| [14](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-14-data-loss-and-memory-leak) | Sort breaks append |
| [15](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-15-incorrect-pointer-decoding) | Escaped pointer misdecoded |
| [16](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-16-input-validation) | Invalid escape accepted |
| [17](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-17-integer-overflow) | Index arithmetic wraps |
| [18](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-18-input-validation) | Empty array index |
| [19](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-19-input-validation) | Invalid pointer selects root |
| [20](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-20-incorrect-object-member-matching) | Case-sensitive detach ignores case |
| [21](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-21-data-loss) | Merge comparator mismatch |
| [22](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-22-incorrect-diff-generation) | Nested diff loses case policy |
| [23](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-23-data-loss) | Failed mutation loses data |
| [24](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-24-structural-corruption-and-memory-leak) | Subtree replacement severs siblings |
| [25](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-25-data-corruption) | Minify misreads backslashes |
| [26](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-26-data-loss) | Printing loses precision |
| [27](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-27-input-validation) | Invalid Unicode becomes NUL |
| [28](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-28-type-and-value-corruption) | Overflow becomes null |
| [29](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-29-incorrect-comparison) | Duplicate keys compare unequally |
| [30](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-30-undefined-behaviour) | Unrelated pointers compared |
| [31](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-31-undefined-behaviour) | NaN cast to integer |
| [32](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-32-data-race) | Shared buffers race |
| [33](https://joshua.hu/cjson-json-parser-cve-vulnerabilities#bug-number-33-incorrect-error-reporting) | Incorrect error offset |

## Checking another library

**Probe:** Track coverage by numbered case. Adapt the linked reproducer to the target API and its ownership contract.

**Expected result:** Record behavior and application reachability separately. A correctness discrepancy alone does not demonstrate a security boundary violation.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://news.ycombinator.com/item?id=49061790
