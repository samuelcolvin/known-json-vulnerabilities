# Security vulnerabilities in JSON libraries, 2026

Vulnerabilities in JSON parsing and serialization libraries that were published between
2026-01-01 and 2026-12-11. There is one line per issue, and each links to a page with details and sources.

The list has 180 entries covering 167 CVEs. A few entries group bugs
that were disclosed together and have no individual details, such as the cJSON bugs
without CVEs. The core libraries with the most entries are jq / libjq (19), jackson-databind (18), Cpanel::JSON::XS (17), Oj (11), jackson-core (8), cJSON (7), JSON::XS (7), orjson (6).

## Top things to check in your JSON library

The 30 issues most worth checking first, ranked by judgement. Each one weighs:

- **Impact:** the worst outcome. Code execution or an auth bypass ranks above memory disclosure, which ranks above denial of service.
- **Reachability:** whether untrusted input reaches the bug with default settings, or only with an unusual option.
- **Reach:** how widely the library is used.
- **Exploitation:** whether it has been exploited in the wild.
- **Fix:** whether a fixed release exists. Unpatched issues rank higher because the only fix is to migrate.

Where several entries share one upgrade, they appear together.

01. **fastjson 1.2.68–1.2.83: gadget-free pre-auth RCE** ([CVE-2026-16723](fastjson-checkautotype-spring-boot-rce.md)). Exploited in the wild, and works with default settings in Spring Boot fat jars. Upgrade to 1.2.84 or move to fastjson2 / Jackson.
02. **orjson ≤ 3.13.0: key substitution through the `loads()` key cache** ([CVE-2026-111182](orjson-key-cache-hash-collision.md)). Default `loads()`, about 8M downloads a day. A crafted key can overwrite `admin`-style fields across requests, even inside signed payloads. No upstream fix. Move to stdlib `json`, `pydantic_core` or `meteorjson`.
03. **orjson 3.12–3.13: heap overflow in default `dumps()`** ([CVE-2026-111186](orjson-dumps-mixed-array-heap-overflow.md)). Code execution was demonstrated, and serializing attacker-influenced lists is enough to trigger it. No upstream fix.
04. **orjson 3.10.6–3.13.0: OOB write serializing nested arrays** ([CVE-2026-120505](orjson-nested-array-closing-oob-write.md)). The bounds checks are `debug_assert!` only, so they are absent from release wheels. No upstream fix.
05. **jackson-databind: PolymorphicTypeValidator bypass leading to RCE** ([CVE-2026-110879](jackson-databind-ptv-generic-type-incomplete-fix.md), incomplete fix of [CVE-2026-54512](jackson-databind-ptv-generic-type-bypass.md), plus [CVE-2026-54513](jackson-databind-subtype-array-bypass.md) and [CVE-2026-83557](jackson-databind-comparable-unsafe-base-type.md)). CVSS 9.8, but only reachable with polymorphic typing enabled (`activateDefaultTyping` or `@JsonTypeInfo` with class names). Upgrade to 2.18.12 / 2.21.8 / 2.22.4 / 3.1.8 / 3.2.4.
06. **JSONata: code execution from crafted expressions** ([CVE-2026-77413/77414/77415](jsonata-expression-code-execution.md)). CVSS v4 9.3, critical wherever users can write expressions, as in integration and low-code tools. Upgrade to 1.8.9 / 2.2.1.
07. **jsonpath (npm): code injection via static-eval** ([CVE-2026-1615](jsonpath-static-eval-code-injection.md)). CVSS 9.8 when the path comes from a user. Upgrade to 1.3.0.
08. **Go `encoding/json`: error-value amplification** ([CVE-2026-97050](go-encoding-json-legacy-error-amplification.md)). The standard library, so every Go service that decodes JSON is affected. CPU and memory DoS. Upgrade Go to 1.26.12 / 1.27.5.
09. **serde_json: depth-limit bypass leading to stack overflow** ([RUSTSEC-2026-0650](serde-json-rawvalue-depth-bypass.md)). Affects parsing into `serde_json::Value`, which nearly every Rust JSON service does somewhere. Upgrade to 1.0.157, which also fixes [RUSTSEC-2026-0649](serde-json-rawvalue-from-map-injection.md).
10. **jackson-core: async parser ignores number-length limits** ([CVE-2026-18401](jackson-core-async-max-number-length.md), [CVE-2026-68494](jackson-core-async-chunked-digits.md)). The non-blocking parser sits under Spring WebFlux request bodies, and long numbers make it run out of memory or parse quadratically. Upgrade to 2.18.8 / 2.21.4 / 3.1.4 or later.
11. **System.Text.Json / .NET runtime DoS** ([CVE-2026-128145](dotnet-system-text-json-dos-dec-a.md), [CVE-2026-136570](dotnet-system-text-json-dos-dec-b.md)). CVSS 7.5 and in every .NET app, though few details are public. Upgrade to 10.0.16 / 11.0.1.
12. **devalue: prototype pollution and DoS in `parse`** ([CVE-2026-30226](devalue-parse-prototype-pollution.md), [CVE-2026-42570](devalue-sparse-array-dos.md), [CVE-2026-92708](devalue-arraybuffer-backing-leak.md)). Used by SvelteKit to move data between client and server. Upgrade to 5.9.3 or later.
13. **flatted: `__proto__` prototype pollution** ([CVE-2026-33228](flatted-proto-prototype-pollution.md)). CVSS 9.8 if you `parse` untrusted flatted data. Upgrade to 3.4.2.
14. **ujson: memory leak on out-of-range integers** ([CVE-2026-32874](ujson-out-of-range-integer-leak.md)). Default `loads()`, so repeated requests exhaust memory remotely. Upgrade to 5.13.0 or later, which also covers the other 2026 ujson fixes.
15. **jackson-core 3.0: nesting-depth bypass** ([CVE-2026-29062](jackson-core-nesting-depth-bypass.md)) and **jackson-databind: quadratic `Duration` parsing** ([CVE-2026-68497](jackson-databind-duration-quadratic-parse.md)). Default-config DoS through common types. Upgrade to the latest patch release of your Jackson line.
16. **json-smart: strict-mode bypass with a 0x1A byte** ([CVE-2026-113602](json-smart-strict-mode-0x1a-bypass.md)). A parser differential in a validating parser, which matters wherever one parser validates JSON and another consumes it. No fix listed.
17. **jackson-databind: `@JsonIgnore` / `@JsonView` bypasses** ([CVE-2026-54515](jackson-databind-case-insensitive-ignore-bypass.md), [CVE-2026-54516](jackson-databind-jsonignore-renamed-setter.md), [CVE-2026-59888](jackson-databind-record-jsonignore-naming-strategy.md) and others). Mass assignment of fields that were meant to be read-only. Upgrade Jackson.
18. **cJSON ≤ 1.7.19: unpatched memory-safety bugs** ([CVE-2026-87933](cjson-merge-patch-use-after-free.md), [CVE-2026-16554](cjson-print-string-ptr-integer-overflow.md), [30 more without CVEs](cjson-unassigned-bugs-joshua-rogers.md)). Embedded in countless C projects and firmware, and upstream is inactive. The worst bugs are in cJSON_Utils (Patch / Merge Patch) and on 32-bit platforms.
19. **JSON::XS: heap OOB write and use-after-free in incremental parsing and FREEZE** ([CVE-2026-129114](json-xs-2026-129114.md), [CVE-2026-129115](json-xs-2026-129115.md), [CVE-2026-129113](json-xs-2026-129113.md)). Scored 9.1–9.8, but `incr_parse` or `allow_tags` is needed. Upgrade to 4.05.
20. **Cpanel::JSON::XS: OOB write, use-after-free and type confusion** ([CVE-2026-110680](cpanel-json-xs-2026-110680.md), [CVE-2026-110686](cpanel-json-xs-2026-110686.md), [CVE-2026-9334](cpanel-json-xs-dupkeys-type-confusion.md) and the 4.80 batch). Upgrade to 4.80.
21. **Oj (Ruby): use-after-free and heap overflow** ([CVE-2026-54897](oj-2026-54897.md), [CVE-2026-54903](oj-2026-54903.md) and nine others). Popular in Rails apps, but most bugs need a specific mode or option. Upgrade to 3.17.3.
22. **org.json: unbounded numeric string DoS** ([CVE-2026-59171](org-json-tokener-numeric-string-dos.md)). Default `JSONTokener`, and widely used. Upgrade to 20260719.
23. **RapidJSON: unpatched OOB reads and `Writer` overflow** ([CVE-2026-137415](rapidjson-writer-writestring-integer-overflow.md), [CVE-2026-124586](rapidjson-diyfp-cached-power-oob-read.md), [CVE-2026-116620](rapidjson-regex-stringstream-oob-read.md)). Public PoCs and no release since 1.1.0. Build from master or switch.
24. **orjson < 3.11.6: unbounded recursion in `dumps()`** ([CVE-2025-67221](orjson-dumps-unbounded-recursion.md)). Fixed, but older pinned versions are still common.
25. **simdjson: OOB reads** ([CVE-2026-88358](simdjson-parse-unpadded-oob-read.md) in `parse_unpadded()`, [CVE-2026-8295](simdjson-string-builder-integer-overflow.md) on 32-bit builds). Narrow API paths. Upgrade to 4.6.4 or later.
26. **Ruby `json` gem: format-string injection, OOB write and UAF** ([CVE-2026-33210](ruby-json-duplicate-key-format-string.md), [CVE-2026-141523](ruby-json-control-characters-oob-write.md), [CVE-2026-71847](ruby-json-resumable-parser-uaf.md)). All behind non-default options, but the gem ships with Ruby. Upgrade the gem.
27. **jq ≤ 1.8.1: heap overflows and recursion** ([CVE-2026-32316](jq-string-append-integer-overflow.md), [CVE-2026-49839](jq-rawfile-heap-oob-write.md), [CVE-2026-40164](jq-fixed-murmurhash-seed.md) and others). Relevant when jq or libjq processes untrusted input in pipelines. Upgrade to 1.8.2.
28. **Eclipse Parsson: no document-size cap** ([CVE-2026-9563](parsson-document-size-dos.md)). The default JSON-P implementation in Jakarta EE servers. Upgrade to 1.1.8.
29. **Jawn (used by circe): nesting and chunking DoS** ([CVE-2026-59990](jawn-nesting-depth-heap-exhaustion.md), [CVE-2026-61814](jawn-async-parser-quadratic.md)). Upgrade to 1.7.0.
30. **Elixir `JSON`: unbounded integer literals** ([CVE-2026-115274](elixir-json-unbounded-integer.md)). In the standard library since 1.18. Upgrade Elixir.

Recurring themes:

- missing nesting-depth or length limits (stack exhaustion, quadratic parsing)
- parser differentials (duplicate keys, NUL truncation, hash-collision key
  substitution)
- unchecked writes in hand-tuned serializers whose bounds checks were `debug_assert!`
  only

## Scope and method

- **Included:** libraries whose main job is parsing or emitting JSON, in any language,
  including language standard libraries (Go `encoding/json`, Elixir `JSON`) and
  `System.Text.Json`.
- **Listed separately:**
  - JSON parsers embedded in larger projects, such as bundled cJSON copies and
    firmware.
  - JSON-adjacent libraries: JSONPath, JSONata, JSON Schema, JSON supersets like
    devalue and flatted, and binary JSON formats.
- **Excluded:** applications that merely accept JSON input, plus JWT/JOSE libraries,
  YAML parsers and HTTP clients.
- **Dates:** the earliest publication date found (GHSA, NVD, oss-security or vendor
  advisory). A few CVEs with 2025 numbers are included because they were
  published in 2026.

Sources searched:

- the [Trail of Bits orjson disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
  and [CERT/CC VU#691395](https://kb.cert.org/vuls/id/691395)
- the NVD API, the GitHub Advisory Database, OSV, RustSec and the Go vulnerability
  database
- the [oss-security](https://www.openwall.com/lists/oss-security/) mailing list
- Hacker News through [hn.algolia.com](https://hn.algolia.com/), plus security blogs
  and vendor advisories

## Caveats

- Many 2026 CVE numbers have six digits (for example CVE-2026-111182). They are
  reproduced as the sources print them.
- **orjson ID mismatch.** CERT/CC maps CVE-2026-120505 to the nested-array overflow and
  CVE-2026-120506 to the NumPy overflow. But the published CVE-2026-120506 record
  describes the nested-array bug, and CVE-2026-120505 was not yet published on
  2026-12-11.
- Severity scores are CVSS 3.1 unless marked v4. Where GHSA and NVD disagree, both are
  given. Oj in particular has large discrepancies.
- **Gaps.** Some long NVD result pages were truncated during collection, so a few
  obscure entries may be missing.
- **No 2026 advisories were found for:** yyjson, nlohmann/json, json-c, jansson, Gson,
  fastjson2 (apart from the bypass above), Newtonsoft.Json, simd-json, sonic-rs,
  goccy/go-json, json-iterator, gjson, JSON::PP, PHP `ext/json`, CPython `json` and
  jiter.
- Entries backed only by an aggregator or a single blog say so on their pages, for
  example fastjson2 and Ruby json CVE-2026-71847.

### Hacker News

Only the orjson disclosure drew real discussion:
[217 points](https://news.ycombinator.com/item?id=50837317). The fastjson RCE and the
cJSON report each got a few points.

## JSON libraries

137 entries, newest first. Each line gives the published date, library, IDs, issue, class, severity and fixed version.

- **2026-12-11** System.Text.Json / .NET runtime (.NET), CVE-2026-136570: [.NET denial of service](dotnet-system-text-json-dos-dec-b.md). DoS; High, CVSS 7.5; fixed: 10.0.16, 11.0.1.
- **2026-12-10** orjson (Python), CVE-2026-111189: [Use-after-free read decoding a released memoryview](orjson-loads-released-memoryview-uaf.md). Use after free (CWE-416); No CVSS; fixed: Not fixed upstream (meteorjson fork).
- **2026-12-10** orjson (Python), CVE-2026-111182: [Key substitution through hash collisions in the loads() key cache](orjson-key-cache-hash-collision.md). Weak hash / parser differential (CWE-328, CWE-1025); Critical per Trail of Bits, no CVSS; fixed: Not fixed upstream (meteorjson fork).
- **2026-12-10** orjson (Python), CVE-2026-111186: [Heap buffer overflow serializing mixed arrays](orjson-dumps-mixed-array-heap-overflow.md). Heap overflow (CWE-122); Critical per Trail of Bits, code execution demonstrated; fixed: Not fixed upstream (meteorjson fork).
- **2026-12-10** System.Text.Json / .NET runtime (.NET), CVE-2026-128145: [.NET denial of service (also System.Formats.Cbor)](dotnet-system-text-json-dos-dec-a.md). DoS; High, CVSS 7.5; fixed: 10.0.16, 11.0.1.
- **2026-12-08** serde_json (Rust), RUSTSEC-2026-0659: [Non-UTF-8 error string when deserializing `HashMap<bool, _>`](serde-json-bool-key-non-utf8-error.md). Undefined behaviour (invalid str); No CVSS; fixed: 1.0.156 per OSV (verify).
- **2026-12-08** orjson (Python), CVE-2026-120506: [Heap overflow from under-reserving NumPy float64 arrays](orjson-numpy-f64-under-reservation.md). Heap overflow / OOB write; No CVSS; fixed: Not fixed upstream (meteorjson fork).
- **2026-12-08** orjson (Python), CVE-2026-120505: [Out-of-bounds write from unchecked array-closing writes](orjson-nested-array-closing-oob-write.md). Heap overflow / OOB write (CWE-122, CWE-787); No CVSS, RCE potential; fixed: Not fixed upstream (meteorjson fork).
- **2026-12-08** encoding/json (Go stdlib) (Go), CVE-2026-97050: [Legacy error semantics let input create huge numbers of error values](go-encoding-json-legacy-error-amplification.md). Resource exhaustion / DoS; Not stated; fixed: Go 1.26.12, 1.27.5.
- **2026-12-07** serde_json (Rust), RUSTSEC-2026-0649: [RawValue deserialized from a Map skips validation](serde-json-rawvalue-from-map-injection.md). Missing validation / JSON injection; No CVSS; fixed: 1.0.157.
- **2026-12-07** serde_json (Rust), RUSTSEC-2026-0650: [RawValue private key bypasses the nesting-depth limit](serde-json-rawvalue-depth-bypass.md). Stack overflow / DoS; No CVSS; fixed: 1.0.157.
- **2026-12-01** json (Ruby gem) (Ruby), CVE-2026-141523: [OOB write with allow_control_characters: true](ruby-json-control-characters-oob-write.md). OOB write; Medium, CVSS 6.5; fixed: 2.18.2, 2.19.3.
- **2026-12-01** jackson-core (Java), CVE-2026-110729: [Async parser hex-number length check missed at chunk boundary](jackson-core-async-hex-chunk-boundary.md). Resource exhaustion / DoS; Low, CVSS 3.7; fixed: 3.2.4.
- **2026-11-26** RapidJSON (C++), CVE-2026-137415: [Integer overflow in Writer::WriteString](rapidjson-writer-writestring-integer-overflow.md). Integer overflow; High, CVSS 7.3 (v4 6.9), public PoC; fixed: No fix.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129115: [Freed stack memory read when FREEZE grows the Perl stack (encode_rv)](json-xs-2026-129115.md). Use after free; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129114: [1-byte heap OOB write in incr_parse on a 1-byte chunk](json-xs-2026-129114.md). Heap OOB write; Critical, CVSS 9.8; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129113: [incr_skip corrupts the buffer length after a top-level number](json-xs-2026-129113.md). Integer underflow / crash; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124541: [Rejected long string leaked (decode_str)](json-xs-2026-124541.md). Memory leak / DoS; High, CVSS 7.5; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124540: [Nested tagged values under allow_tags not limited by max_depth](json-xs-2026-124540.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124539: [Decoded key leaked when an object is missing a colon (decode_hv)](json-xs-2026-124539.md). Memory leak / DoS; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124536: [incr_parse buffers past max_size after a NUL byte](json-xs-2026-124536.md). Memory exhaustion; High, CVSS 7.5; fixed: 4.05.
- **2026-11-10** System.Text.Json / .NET runtime (.NET), CVE-2026-120796: [.NET denial of service](dotnet-system-text-json-dos-11-rc.md). DoS; Medium, CVSS 4.6 (advisory text 5.3); fixed: 11.0.0.
- **2026-11-09** org.json (JSON-java) (Java), CVE-2026-59171: [Unbounded numeric string DoS in JSONTokener](org-json-tokener-numeric-string-dos.md). Resource exhaustion / DoS; Medium, CVSS 5.9; fixed: 20260719.
- **2026-11-09** RapidJSON (C++), CVE-2026-124586: [OOB read in GetCachedPowerByIndex (diyfp.h)](rapidjson-diyfp-cached-power-oob-read.md). OOB read; High, CVSS 7.3, public PoC; fixed: No fix.
- **2026-10-30** JSON (Elixir stdlib) (Elixir), CVE-2026-115274: [Unbounded integer literal length](elixir-json-unbounded-integer.md). Algorithmic complexity / DoS; Medium, CVSS v4 6.9; fixed: 1.18.6, 1.19.7, 1.20.5.
- **2026-10-27** RapidJSON (C++), CVE-2026-116620: [OOB read in GenericStringStream::Take in the regex parser](rapidjson-regex-stringstream-oob-read.md). OOB read; High, CVSS 7.3 (v4 5.5), public PoC; fixed: No fix.
- **2026-10-26** flatcc (C), CVE-2026-116733: [JSON number parser over-read](flatcc-json-number-over-read.md). OOB read; Low, CVSS 3.7 (v4 6.3); fixed: Not stated.
- **2026-10-22** stream-json (JavaScript), CVE-2026-114129: [FlexAssembler is O(depth²)](stream-json-flexassembler-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 6.2; fixed: 3.7.0.
- **2026-10-22** Vaadin android-json (org.json fork) (Java), CVE-2026-110974: [Unbounded recursion leads to StackOverflowError](vaadin-android-json-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS v4 6.3; fixed: None; move to org.json >= 20231013.
- **2026-10-20** json-smart (Java), CVE-2026-113602: [Strict-mode trailing-data check bypassed with a 0x1A byte](json-smart-strict-mode-0x1a-bypass.md). Parser differential; Medium, CVSS 5.3 (v4 6.9); fixed: None listed.
- **2026-10-20** jackson-databind (Java), CVE-2026-110879: [Incomplete fix for CVE-2026-54512 enables RCE](jackson-databind-ptv-generic-type-incomplete-fix.md). Deserialization of untrusted data / RCE; Critical, CVSS 9.8; fixed: 2.18.12, 2.21.8, 2.22.4, 3.1.8, 3.2.4.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110688: [Quadratic UTF-8 revalidation in incr_parse](cpanel-json-xs-2026-110688.md). Algorithmic complexity / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110687: [Canonical key misordering](cpanel-json-xs-2026-110687.md). Incorrect output; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110686: [Use-after-free of filter callbacks](cpanel-json-xs-2026-110686.md). Use after free; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110685: [Memory leak](cpanel-json-xs-2026-110685.md). Memory leak / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110684: [Memory leak](cpanel-json-xs-2026-110684.md). Memory leak / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110682: [Input chunking changes the decoded value of top-level numbers](cpanel-json-xs-2026-110682.md). Parser differential; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110681: [ithread clone uses the parent interpreter's scalars](cpanel-json-xs-2026-110681.md). Use after free; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110680: [OOB write in encode_hv when a tied hash grows during canonical encoding](cpanel-json-xs-2026-110680.md). OOB write; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110678: [incr_parse buffers past max_size](cpanel-json-xs-2026-110678.md). Memory exhaustion; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110677: [Memory leak](cpanel-json-xs-2026-110677.md). Memory leak / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110676: [Memory exhaustion from bignum exponents](cpanel-json-xs-2026-110676.md). Resource exhaustion / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110675: [Malformed UTF-8 accepted in bare keys](cpanel-json-xs-2026-110675.md). Improper input validation; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110674: [Missed duplicate non-ASCII bare keys lead to type confusion](cpanel-json-xs-2026-110674.md). Type confusion; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110673: [Nested tagged values under allow_tags exhaust the stack](cpanel-json-xs-2026-110673.md). Uncontrolled recursion / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110672: [Memory leak](cpanel-json-xs-2026-110672.md). Memory leak / DoS; CVSS 6.5-9.1 across the batch; fixed: 4.80.
- **2026-10-16** jackson-core (Java), CVE-2026-68498: [Name-length limit not enforced in `ReaderBasedJsonParser._parseName2`](jackson-core-reader-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-05** stream-json (JavaScript), CVE-2026-104183: [Assembler prototype pollution](stream-json-assembler-prototype-pollution.md). Prototype pollution; Medium, CVSS 5.1; fixed: 3.6.0.
- **2026-10-01** stream-json (JavaScript), CVE-2026-104182: [JSONC comment rescan is quadratic](stream-json-jsonc-comment-rescan.md). Algorithmic complexity (CWE-407); Medium, CVSS 6.2; fixed: 3.6.0.
- **2026-10-01** jackson-core (Java), CVE-2026-89407: [Quadratic regex in NumberInput.PATTERN_FLOAT](jackson-core-float-pattern-regex.md). ReDoS; High, CVSS 7.5; fixed: 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.2.
- **2026-09-28** jackson-databind (Java), CVE-2026-19032: [No scheme allowlist for Path FileSystemProvider](jackson-databind-path-scheme-allowlist.md). SSRF / unsafe resource access; Medium, CVSS 5.3; fixed: See advisory.
- **2026-09-28** jackson-databind (Java), CVE-2026-83557: [Comparable missing from unsafe base types in the default validator](jackson-databind-comparable-unsafe-base-type.md). Deserialization of untrusted data; Medium, CVSS 5.6; fixed: See advisory.
- **2026-09-24** simdjson (C++), CVE-2026-88358: [1-byte heap over-read in parse_unpadded() on truncated documents](simdjson-parse-unpadded-oob-read.md). OOB read (CWE-125); Medium, CVSS 6.5; fixed: Commit 20b28712 (no release stated).
- **2026-09-23** jackson-core (Java), CVE-2026-89425: [Unbounded error-token length in UTF8DataInputJsonParser](jackson-core-error-token-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.3.
- **2026-09-23** Jawn (Scala), CVE-2026-59990: [No nesting-depth limit leads to heap exhaustion](jawn-nesting-depth-heap-exhaustion.md). Resource exhaustion (CWE-770); High, CVSS 7.5; fixed: 1.7.0.
- **2026-09-23** Jawn (Scala), CVE-2026-61814: [AsyncParser rescans incomplete tokens on every chunk](jawn-async-parser-quadratic.md). Algorithmic complexity (CWE-407); High, CVSS 7.5; fixed: 1.7.0.
- **2026-09-22** jackson-databind (Java), CVE-2026-91776: [Unbounded cache growth from unknown type ids](jackson-databind-unknown-type-id-cache.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: See advisory.
- **2026-09-22** jackson-databind (Java), CVE-2026-91777: [Quadratic forward-reference completion](jackson-databind-forward-reference-quadratic.md). Algorithmic complexity / DoS; High, CVSS 7.5; fixed: See advisory.
- **2026-09-10** cJSON (C), CVE-2026-87933: [Use-after-free in cJSONUtils_MergePatch()](cjson-merge-patch-use-after-free.md). Use after free; High, CVSS 7.3; fixed: No upstream release.
- **2026-09-06** ujson (Python), CVE-2026-145573: [Reference leak in Object_beginTypeContext with a recursive default= handler](ujson-recursive-default-leak.md). Reference leak / DoS; Low, CVSS 3.7; fixed: 6.0.0.
- **2026-09-03** stream-json (JavaScript), CVE-2026-71429: [Filter is O(depth²)](stream-json-filter-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 6.2; fixed: 3.5.0.
- **2026-08-31** struct2json (C), CVE-2026-82803: [NULL pointer dereference](struct2json-null-dereference.md). NULL dereference; Medium, CVSS v4 5.5; fixed: Not stated.
- **2026-08-21** jackson-databind (Java), CVE-2026-77310: [Incomplete fix of CVE-2026-54514 for InetAddress](jackson-databind-inetaddress-dns-incomplete-fix.md). SSRF / information disclosure; Medium, CVSS 5.3; fixed: See advisory.
- **2026-08-21** jackson-databind (Java), CVE-2026-68497: [Unbounded number parsing in Duration/XMLGregorianCalendar](jackson-databind-duration-quadratic-parse.md). Algorithmic complexity / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-08-11** cJSON (C), CVE-2026-29036: [JSON Pointer ~0/~1 escape mishandling in decode_pointer_inplace()](cjson-json-pointer-escape-mishandling.md). Improper decoding / wrong-target write; High, CVSS 7.5 (v4 8.7); fixed: No upstream release.
- **2026-07-31** json (Ruby gem) (Ruby), CVE-2026-71847: [Use-after-free in JSON::ResumableParser#partial_value](ruby-json-resumable-parser-uaf.md). Use after free; Low; fixed: 2.21.2.
- **2026-07-29** cJSON (C), CVE-2026-67215: [Stack exhaustion applying untrusted RFC 6902 JSON Patch](cjson-json-patch-uncontrolled-recursion.md). Uncontrolled recursion (CWE-674); High, CVSS 7.5 (v4 8.7); fixed: No upstream release.
- **2026-07-29** cJSON (C), CVE-2026-67216: [Exponential running time in cJSON_Compare()](cjson-compare-exponential-time.md). Algorithmic complexity / DoS; High, CVSS 7.5 (v4 8.2); fixed: No upstream release.
- **2026-07-29** cJSON (C), CVE-2026-67217: [JSON Patch operations are not atomic](cjson-apply-patch-not-atomic.md). Incorrect behaviour order (CWE-696); Medium, CVSS 5.3 (v4 6.9); fixed: No upstream release.
- **2026-07-27** fastjson2 (Java), none: [AutoType allowlist bypass through FNV-1a hash collisions](fastjson2-autotype-hash-collision-bypass.md). Weak hash / deserialization; Not scored; fixed: 2.0.63 (and hardening in fastjson 1.2.84).
- **2026-07-27** cJSON (C), CVE-2026-16554: [Integer overflow in print_string_ptr() on 32-bit platforms](cjson-print-string-ptr-integer-overflow.md). Integer overflow / heap overflow; High, CVSS 7.8 (CERT.PL v4 5.1); fixed: No upstream release.
- **2026-07-25** cJSON (C), none: [30 further memory-safety and correctness bugs without CVEs](cjson-unassigned-bugs-joshua-rogers.md). Use after free, double free, integer overflow, data race, others; Not scored; fixed: No upstream release.
- **2026-07-21** jackson-databind (Java), CVE-2026-59889: [@JsonView bypass with @JsonUnwrapped containers](jackson-databind-jsonview-unwrapped-container.md). Access control bypass; Medium, CVSS 6.5; fixed: See advisory.
- **2026-07-21** jackson-databind (Java), GHSA-mhm7-754m-9p8w: [@JsonView bypass with external type id](jackson-databind-jsonview-external-type-id.md). Access control bypass; Medium, CVSS 6.5; fixed: See advisory.
- **2026-07-21** jackson-core (Java), CVE-2026-68494: [Incomplete fix for CVE-2026-18401 with chunked digits](jackson-core-async-chunked-digits.md). Resource exhaustion / DoS; High, CVSS v4 8.7; fixed: 2.18.8, 2.21.4, 3.1.4.
- **2026-07-21** fastjson (Java), CVE-2026-16723: [Gadget-free pre-auth RCE via checkAutoType resource probing](fastjson-checkautotype-spring-boot-rce.md). Deserialization / RCE; Critical, CVSS 9.0, exploited in the wild; fixed: 1.2.84.
- **2026-07-10** jackson-databind (Java), CVE-2026-59888: [@JsonIgnore on a Record bypassed with a PropertyNamingStrategy](jackson-databind-record-jsonignore-naming-strategy.md). Access control bypass / mass assignment; Medium, CVSS 6.5; fixed: See advisory.
- **2026-07-06** Mojo::JSON (Mojolicious) (Perl), CVE-2026-14803: [No depth limit in the pure-Perl decoder](mojo-json-no-depth-limit.md). Uncontrolled recursion / DoS; Medium, CVSS 6.5; fixed: 9.47.
- **2026-07-02** Eclipse Parsson (Jakarta JSON-P) (Java), CVE-2026-9563: [No default cap on characters per document](parsson-document-size-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 1.1.8.
- **2026-06-25** jq / libjq (C), CVE-2026-54679: [jvp_string_append overflow on 32-bit](jq-string-append-32bit-overflow.md). Integer overflow; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-25** jq / libjq (C), CVE-2026-49839: [--rawfile heap out-of-bounds write](jq-rawfile-heap-oob-write.md). Heap OOB write; High, CVSS 7.1; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-25** jq / libjq (C), CVE-2026-47770: [Deep array == stack exhaustion](jq-deep-array-equality-stack-exhaustion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-23** jackson-databind (Java), CVE-2026-54513: [allowIfSubTypeIsArray allowlist bypass](jackson-databind-subtype-array-bypass.md). Deserialization of untrusted data; High, CVSS 8.1; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54518: [@JsonView bypass with unwrapped creator parameters](jackson-databind-jsonview-unwrapped-creator.md). Access control bypass; Medium, CVSS 6.5; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54517: [@JsonView bypass with setterless creator properties](jackson-databind-jsonview-setterless-creator.md). Access control bypass; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-50193: [Deep JsonNode toString() StackOverflowError](jackson-databind-jsonnode-tostring-stack-overflow.md). Stack overflow / DoS; High, CVSS 7.5; fixed: 2.14.0.
- **2026-06-23** jackson-databind (Java), CVE-2026-54516: [@JsonIgnore bypass via renamed setters](jackson-databind-jsonignore-renamed-setter.md). Access control bypass / mass assignment; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54514: [InetSocketAddress eager DNS lookup](jackson-databind-inetsocketaddress-dns.md). SSRF / information disclosure; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54515: [Case-insensitive matching bypasses @JsonIgnoreProperties](jackson-databind-case-insensitive-ignore-bypass.md). Access control bypass / mass assignment; Medium, CVSS 5.3; fixed: 2.18.9, 2.21.5, 3.1.4 (per HeroDevs).
- **2026-06-19** ujson (Python), CVE-2026-54911: [Malformed UTF-8 silently rewritten with reject_bytes=False](ujson-reject-bytes-utf8-rewrite.md). Improper input validation / OOB read; Medium, CVSS 6.5; fixed: 5.13.0.
- **2026-06-19** Oj (Ruby), CVE-2026-54903: [Integer overflow on strings over 2 GB](oj-2026-54903.md). Integer overflow / heap corruption; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54902: [SAJ cached long-key use-after-free](oj-2026-54902.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54901: [array_class/hash_class not GC-marked](oj-2026-54901.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54900: [Negative-size memcpy with a 65,535-byte key and create_id](oj-2026-54900.md). Memory corruption; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54899: [Symbol-key cache toggle use-after-free](oj-2026-54899.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54898: [SAJ callback input mutation use-after-free](oj-2026-54898.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54897: [Oj::Doc use-after-free via reentrant close](oj-2026-54897.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54896: [Heap overflow dumping Exceptions with a large indent](oj-2026-54896.md). Heap overflow; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54592: [Oj::Doc#each_child recursion stack overflow](oj-2026-54592.md). Uncontrolled recursion / DoS; High, CVSS 7.5; GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54502: [Oj.dump stack overflow with a large :indent](oj-2026-54502.md). Stack buffer overflow; CVSS v4 6.3-8.7; GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54500: [Uninitialized and OOB stack read for long keys in :object mode](oj-2026-54500.md). OOB read; Medium, CVSS 5.3; GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-16** jackson-databind (Java), CVE-2026-54512: [PolymorphicTypeValidator bypass via generic type parameters](jackson-databind-ptv-generic-type-bypass.md). Deserialization of untrusted data (CWE-502); High, CVSS 8.1; fixed: 2.18.8, 2.21.4, 3.1.4.
- **2026-06-11** json (Ruby gem) (Ruby), CVE-2026-54696: [Generator heap overflow streaming to an IO](ruby-json-generator-io-heap-overflow.md). Heap overflow; Low, CVSS 3.7; fixed: 2.19.9.
- **2026-06-03** Cpanel::JSON::XS (Perl), CVE-2026-9334: [Type confusion in decode_hv with dupkeys_as_arrayref](cpanel-json-xs-dupkeys-type-confusion.md). Type confusion (CWE-843); High, CVSS 7.3; fixed: 4.41.
- **2026-06-03** Cpanel::JSON::XS (Perl), CVE-2026-9516: [UTF-8 BOM plus a throwing filter callback causes an invalid free](cpanel-json-xs-bom-filter-invalid-free.md). Invalid free / DoS; High, CVSS 7.5; fixed: 4.41.
- **2026-05-24** jq / libjq (C), GHSA-ggc9-rpv2-xgpm: [Pointer-arithmetic UB in UTF-8 next/backtrack](jq-utf8-pointer-arithmetic-ub.md). Undefined behaviour; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-14** simdjson (C++), CVE-2026-8295: [Integer overflow in string_builder::escape_and_append() on 32-bit builds](simdjson-string-builder-integer-overflow.md). Integer overflow (CWE-190) / OOB read; Medium, CVSS v4 6.9; fixed: 4.6.4.
- **2026-05-12** ujson (Python), CVE-2026-44660: [dump() leaks the serialized string when write() raises](ujson-dump-write-error-leak.md). Reference leak / DoS; High, CVSS 7.5 (v4 8.7); fixed: 5.12.1.
- **2026-05-11** jq / libjq (C), CVE-2026-41257: [Signed overflow in stack_reallocate](jq-stack-reallocate-signed-overflow.md). Integer overflow; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43896: [Recursive object merge stack overflow](jq-object-merge-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-44777: [Mutual-include module loader recursion](jq-mutual-include-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43895: [NUL bytes in import paths](jq-import-path-nul.md). Improper input handling; Medium, CVSS 4.4; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-41256: [-f program file truncated at NUL](jq-from-file-nul-truncation.md). Improper input handling; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43894: [decNumber D2U() overflow leads to a stack write](jq-decnumber-d2u-overflow.md). Stack buffer overflow; Medium, CVSS 5.5 (GHSA 6.2); fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-40612: [Unbounded recursion in jv_contains](jq-contains-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-08** lwjson (C), CVE-2026-29975: [Escaped backslash miscount hangs the stream parser](lwjson-escaped-backslash-hang.md). Infinite loop / DoS; High, CVSS 7.5; fixed: None listed.
- **2026-04-26** jq / libjq (C), GHSA-hj52-j2c9-r8r4: [Signed overflow in parser tokenadd](jq-tokenadd-signed-overflow.md). Integer overflow; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-22** facil.io / iodine (C (Ruby gem)), CVE-2026-41146: [Infinite loop in fio_json_parse](facil-io-json-parse-infinite-loop.md). Infinite loop / DoS; High, CVSS v4 8.7; fixed: Commit 5128747.
- **2026-04-14** jq / libjq (C), CVE-2026-33948: [Input truncated at an embedded NUL](jq-nul-truncated-input-differential.md). Parser differential; Medium, CVSS 5.3; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-14** jq / libjq (C), CVE-2026-40164: [Hardcoded MurmurHash3 seed allows hash flooding](jq-fixed-murmurhash-seed.md). Hash collision DoS; High, CVSS 7.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-32316: [Integer overflow in string concat/replace](jq-string-append-integer-overflow.md). Integer overflow / heap overflow; High, CVSS 7.5 (GHSA 8.2); fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-39956: [Missing type checks in `_strindices`](jq-strindices-type-confusion.md). Type confusion / memory disclosure; Medium, CVSS 6.1; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-33947: [Unbounded recursion in setpath/getpath/delpaths](jq-setpath-unbounded-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-39979: [OOB read in jv_parse_sized() error formatting](jq-parse-sized-error-oob-read.md). OOB read; Medium, CVSS 6.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-04** jackson-core (Java), GHSA-2m67-wjpj-xhg9: [Document-length constraint bypass](jackson-core-document-length-bypass.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 3.1.1.
- **2026-03-19** flatted (JavaScript), CVE-2026-33228: [__proto__ index leads to prototype pollution](flatted-proto-prototype-pollution.md). Prototype pollution; Critical, CVSS 9.8 (v4 8.9); fixed: 3.4.2.
- **2026-03-18** ujson (Python), CVE-2026-32875: [Integer overflow in indent buffer sizing](ujson-indent-integer-overflow.md). Integer overflow / buffer overflow; High, CVSS 7.5; fixed: 5.12.0.
- **2026-03-18** json (Ruby gem) (Ruby), CVE-2026-33210: [Format-string injection with allow_duplicate_key: false](ruby-json-duplicate-key-format-string.md). Format string (CWE-134); High, CVSS v4 8.3; fixed: 2.15.2.1, 2.17.1.2, 2.18.3, 2.19.2.
- **2026-03-18** buger/jsonparser (Go), CVE-2026-32285: [Denial of service on crafted input](buger-jsonparser-dos.md). DoS; High, CVSS 7.5; fixed: 1.1.2.
- **2026-03-17** ujson (Python), CVE-2026-32874: [Memory leak parsing integers outside the 64-bit range](ujson-out-of-range-integer-leak.md). Memory leak / DoS; High, CVSS 7.5; fixed: 5.12.0.
- **2026-03-12** flatted (JavaScript), CVE-2026-32141: [Recursive revive DoS](flatted-recursive-revive-dos.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 3.4.0.
- **2026-03-09** jq / libjq (C), GHSA-gf4g-95wj-4q4r: [Use-after-free / double free in jq_compile_args (args2obj)](jq-args2obj-double-free.md). Double free; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-03-04** jackson-core (Java), CVE-2026-29062: [Nesting-depth limit bypass in UTF8DataInputJsonParser/ReaderBasedJsonParser](jackson-core-nesting-depth-bypass.md). Stack overflow / DoS; High, CVSS 7.5 (v4 8.7); fixed: 3.1.0.
- **2026-02-28** jackson-core (Java), CVE-2026-18401: [Async parser ignores maxNumberLength](jackson-core-async-max-number-length.md). Resource exhaustion / DoS; Medium, CVSS v4 6.9; fixed: 2.18.6, 2.21.1, 3.1.0.
- **2026-02-21** zumba/json-serializer (PHP), CVE-2026-27206: [Object injection via @type](zumba-json-serializer-object-injection.md). Deserialization of untrusted data / possible RCE; High, CVSS 8.1; fixed: 3.2.3.
- **2026-01-22** orjson (Python), CVE-2025-67221: [No recursion limit in dumps() on deeply nested input](orjson-dumps-unbounded-recursion.md). Uncontrolled recursion / DoS (CWE-770); High, CVSS v4 7.7; fixed: 3.11.6.
- **2026-01-09** fastjson (Java), CVE-2025-70974: [AutoType inclusion of functionality from an untrusted control sphere](fastjson-autotype-legacy-rce.md). Deserialization / RCE; Critical, CVSS 10.0; fixed: 1.2.48.

## JSON parsers embedded in other projects

15 entries, newest first. Each line gives the published date, library, IDs, issue, class, severity and fixed version.

- **2026-12-10** D-Link firmware json_loads (C (firmware)), CVE-2026-148951: [Unbounded recursion in json_loads](dlink-firmware-json-loads-recursion.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: Not stated.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-147264: [NULL dereference on key collision](misp-simdjson-plus-key-collision-null-deref.md). NULL dereference; High, CVSS v4 8.7; fixed: MISP 2.5.54.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-146998: [Encoder buffer overflow on certain doubles](misp-simdjson-plus-encoder-overflow.md). Buffer overflow; Critical, CVSS v4 10.0; fixed: MISP 2.5.54.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-147170: [Heap table overflow from oversized objects in compressed bodies](misp-simdjson-plus-compressed-object-overflow.md). Heap overflow; Critical, CVSS v4 9.4; fixed: MISP 2.5.54.
- **2026-11-05** vault-java-driver JSON parser (Java), CVE-2026-112072: [No nesting limit in the bundled JSON parser](vault-java-driver-json-nesting.md). Uncontrolled recursion / DoS; Medium, CVSS 6.5; fixed: 7.0.0.
- **2026-10-21** Apache bRPC (RapidJSON-based) (C++), CVE-2026-87849: [OOB read in the Discovery response parser](brpc-discovery-rapidjson-oob-read.md). OOB read; Medium, CVSS 4.3; fixed: 1.18.0.
- **2026-10-13** libwebsockets LEJP (C), CVE-2026-95115: [Buffer overflow in the LEJP JSON parser](libwebsockets-lejp-buffer-overflow.md). Buffer overflow; High, CVSS 7.5; fixed: Not stated.
- **2026-10-06** RabbitMQ Java client JSONReader (Java), CVE-2026-106121: [Hang or heap exhaustion on truncated input](rabbitmq-java-client-jsonreader-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.37.0.
- **2026-09-14** Gravity (gravity_json.c) (C), CVE-2026-90714: [Memory corruption in the bundled JSON parser](gravity-json-memory-corruption.md). Memory corruption; Medium, CVSS 6.3; fixed: 0.9.8.
- **2026-08-07** HAPI FHIR core JSON parser (Java), CVE-2026-62295: [No nesting limit in the JSON parser](hapi-fhir-json-nesting-dos.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 6.9.11.
- **2026-08-05** Apache Lucy (C), CVE-2026-61486: [Stack buffer overflow in the JSON parser's error reporter](apache-lucy-json-error-stack-overflow.md). Stack buffer overflow; Not stated; fixed: None (project retired).
- **2026-07-24** Vim JSON decoder (C), GHSA-69ch-22ch-r887: [Use-after-free in json_decode_item() during channel reads](vim-json-decode-use-after-free.md). Use after free / OOB read; Not scored (CVE requested); fixed: 9.2.0844.
- **2026-07-20** SurrealDB JSON/value parser (Rust), CVE-2026-63760: [Recursion limit not enforced](surrealdb-parser-recursion-limit.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 3.1.0.
- **2026-06-25** Apache Kvrocks bundled Lua cjson (C), CVE-2026-46752: [Heap overflow in bundled Lua cjson](kvrocks-lua-cjson-heap-overflow.md). Heap overflow; Critical, CVSS v4 10.0; fixed: 2.16.0.
- **2026-01-27** RethinkDB bundled cJSON (C), CVE-2026-24810: [Buffer overflow in bundled src/cjson](rethinkdb-bundled-cjson-overflow.md). Buffer overflow; Critical, CVSS v4 10.0; fixed: Not stated.

## JSON-adjacent libraries

28 entries, newest first. Each line gives the published date, library, IDs, issue, class, severity and fixed version.

- **2026-11-25** bson-ruby (Ruby), CVE-2026-135226: [Type confusion in Extended JSON parsing](bson-ruby-extended-json-type-confusion.md). Type confusion; High, CVSS 7.5 (v4 8.7); fixed: 5.2.1.
- **2026-11-23** qri-io/jsonschema (Go), GO-2026-6941: [additionalProperties/unevaluatedProperties bypass](qri-io-jsonschema-additional-properties-bypass.md). Validation bypass; Not scored; fixed: Not stated.
- **2026-10-23** serialize-javascript (JavaScript), CVE-2026-115897: [Cross-site scripting](serialize-javascript-xss-2.md). Cross-site scripting; Low; fixed: 7.1.3.
- **2026-10-01** jackson-dataformat-smile (Java), CVE-2026-68496: [Smile parser does not enforce maxNameLength](jackson-dataformat-smile-max-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-01** jackson-dataformat-cbor (Java), CVE-2026-68495: [CBOR parser does not enforce maxNameLength](jackson-dataformat-cbor-max-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-01** devalue (JavaScript), GHSA-hx4r-w6wj-j8fg: [Six GHSA-only advisories fixed in 5.9.3](devalue-october-batch.md). Various; Not collected; fixed: 5.9.3.
- **2026-09-30** serialize-javascript (JavaScript), CVE-2026-97711: [XSS via </script>](serialize-javascript-script-tag-xss.md). Cross-site scripting; Low; fixed: Not stated.
- **2026-09-18** devalue (JavaScript), CVE-2026-92708: [stringify/uneval leak the whole backing ArrayBuffer](devalue-arraybuffer-backing-leak.md). Information disclosure; High, CVSS 7.5; fixed: 5.9.3.
- **2026-09-16** devalue (JavaScript), CVE-2026-81176: [Out-of-bounds index, quadratic parse](devalue-oob-index-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 5.3; fixed: 5.9.2.
- **2026-09-08** jackson-coreutils (Java), CVE-2026-86513: [Unbounded allocation in the JSON Pointer parser](jackson-coreutils-json-pointer-allocation.md). Resource exhaustion / DoS; Medium, CVSS 5.3; fixed: No fix.
- **2026-09-08** MongoDB Server $jsonSchema (C++), CVE-2026-82054: [JSON Pointer memory amplification in $jsonSchema](mongodb-jsonschema-pointer-amplification.md). Resource exhaustion / DoS; Medium, CVSS 6.5; fixed: 7.0.41, 8.0.30, 8.3.9.
- **2026-09-03** MongoDB C/C++ drivers (libbson JSON parser) (C), CVE-2026-84963, CVE-2026-84965, CVE-2026-84970: [Three vulnerabilities in the BSON/JSON parser](mongo-c-driver-bson-json-parser.md). Not collected; Not collected; fixed: Not collected.
- **2026-08-21** JSONata (JavaScript), CVE-2026-77413, CVE-2026-77414, CVE-2026-77415: [Arbitrary code execution via crafted expressions (3 CVEs)](jsonata-expression-code-execution.md). Code injection / RCE; Critical, CVSS v4 9.3; fixed: 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory).
- **2026-07-09** json-schema-ref-parser (JavaScript), CVE-2026-15195: [Prototype pollution in Refs.set/Pointer.set](json-schema-ref-parser-prototype-pollution.md). Prototype pollution; Medium, CVSS 6.3; fixed: 15.3.6.
- **2026-07-02** JSONata (JavaScript), CVE-2026-52746: [$toMillis resource exhaustion](jsonata-tomillis-resource-exhaustion.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory).
- **2026-06-15** JSONata (JavaScript), CVE-2026-12208: [Prototype pollution](jsonata-prototype-pollution.md). Prototype pollution; Medium, CVSS 5.3; fixed: 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory).
- **2026-05-14** devalue (JavaScript), CVE-2026-42570: [Sparse-array DoS](devalue-sparse-array-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.8.1.
- **2026-03-27** serialize-javascript (JavaScript), CVE-2026-34043: [CPU denial of service](serialize-javascript-cpu-dos.md). Algorithmic complexity / DoS; Medium, CVSS 5.9; fixed: 7.0.5.
- **2026-03-12** devalue (JavaScript), GHSA-mwv9-gp5h-frr4: [__proto__ own properties](devalue-proto-own-properties.md). Prototype pollution; Low; fixed: 5.6.4.
- **2026-03-11** devalue (JavaScript), CVE-2026-30226: [Prototype pollution in parse/unflatten](devalue-parse-prototype-pollution.md). Prototype pollution; Medium, CVSS v4 6.3 (NVD 7.5); fixed: 5.6.4.
- **2026-02-28** serialize-javascript (JavaScript), GHSA-5c6j-r48x-rmvq: [RCE via RegExp.flags / Date.toISOString](serialize-javascript-regexp-flags-rce.md). Code injection; High, CVSS 8.1; fixed: 7.0.3.
- **2026-02-19** devalue (JavaScript), GHSA-33hq-fvwr-56pm: [Sparse-array amplification; uneval prototype pollution](devalue-sparse-array-and-uneval-pollution.md). DoS / prototype pollution; Low; fixed: > 5.6.2.
- **2026-02-11** ajv (JavaScript), CVE-2025-69873: [ReDoS with $data](ajv-data-redos.md). ReDoS; Medium, CVSS v4 5.5; fixed: 6.14.0, 8.18.0.
- **2026-02-09** jsonpath (npm, dchester) (JavaScript), CVE-2026-1615: [Code injection via static-eval](jsonpath-static-eval-code-injection.md). Code injection / RCE; Critical, CVSS 9.8; fixed: 1.3.0.
- **2026-01-28** jsonpath (npm, dchester) (JavaScript), CVE-2025-61140: [Prototype pollution](jsonpath-prototype-pollution.md). Prototype pollution; Medium, CVSS v4 6.6 (NVD 9.8); fixed: 1.2.0.
- **2026-01-15** devalue (JavaScript), CVE-2026-22774: [Memory DoS in parse](devalue-parse-memory-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.6.2.
- **2026-01-15** devalue (JavaScript), CVE-2026-22775: [ArrayBuffer hydration DoS](devalue-arraybuffer-hydration-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.6.2.
- **2026** Various (upb, gjson, ruby/json) (Various), none: [Duplicate-key parser differentials reported as issues](parser-differentials-without-cve.md). Parser differential; Not scored; fixed: See details.
