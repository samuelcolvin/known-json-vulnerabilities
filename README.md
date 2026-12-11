# Security vulnerabilities in JSON libraries, 2026

Vulnerabilities in JSON parsing and serialization libraries that were published between
2026-01-01 and 2026-12-11. Each entry links to a page with the mechanism, prerequisites, checks for another library and sources.
Public bug reports and integration hazards are labelled where their security impact is conditional or disputed.

The list has **193 entries covering 177 distinct CVE identifiers**: 141 core-library
entries, 18 embedded-parser entries and 34 JSON-adjacent entries. Entries can group
multiple reports or overlap, so these are catalogue counts, not independent bug counts.

## Using this catalogue to audit another library

Each page has a **Checking another library** section. These are proposed checks,
not results from running the vulnerable libraries or evidence that another library is affected.

1. Establish reachability: record the API, version, build, architecture and options.
   Distinguish control of JSON bytes from control of expressions, schemas, object
   graphs or callbacks. A serializer bug may require a native object unavailable
   through ordinary JSON input.
2. Adapt the probe and assert its expected result. Check returned values, side
   effects and retained state as well as success or failure. For limits, exercise
   values below, at and above the boundary and split streaming input at each
   relevant token boundary. Include a normal control case.
3. Measure growth across input sizes and repeated calls. Use isolated processes
   with time and memory budgets for exhaustion tests. Native-memory checks need
   suitable sanitizers, release configurations and the relevant integer width;
   an assertion-enabled build can hide a release-only bug.
4. Cover the whole lifecycle: parsing, validation, conversion, patching, encoding,
   error cleanup and destruction. Parser depth limits do not protect trees built
   or deepened by another API.
5. Record the evidence and remaining gaps. A generic probe cannot establish that
   a poorly documented CVE is absent. Duplicate-key or numeric-policy differences
   need a concrete application security consequence; successful parsing alone
   does not establish correctness.

## Additions found in the 2026-12-11 review

The follow-up search added 13 entries (10 CVE identifiers):

- [ArduinoJson numeric conversion](arduinojson-negative-exponent-oob-read.md) and
  [kotlinx.serialization recursion](kotlinx-serialization-recursive-json-dos.md).
- json-c [large pointer-index allocation](json-c-pointer-large-index-allocation.md)
  and [recursive destruction](json-c-object-put-recursion.md).
- [jsonpath-plus evaluator escape](jsonpath-plus-safe-evaluator-escape.md).
- java-json-tools json-patch [merge recursion](json-patch-merge-patch-recursion.md),
  [copy amplification](json-patch-operation-copy-amplification.md) and
  [source-path authorization hazards](json-patch-copy-move-source-authorization.md).
- jackson-coreutils [decimal expansion](jackson-coreutils-bigdecimal-amplification.md)
  and [URL-fetch SSRF](jackson-coreutils-url-fetch-ssrf.md).
- Embedded JSON handling in [NanaZip](nanazip-asar-json-recursion.md),
  [power-grid-model](power-grid-model-json-nesting-amplification.md) and
  [hMailServer](hmailserver-json-duplicate-scan-quadratic.md).

## Top things to check in your JSON library

Thirty starting points, ordered by judgement rather than a measured universal ranking.
Use the newly added entries above and the full index for APIs outside this shortlist.
Priorities depend on:

- **Impact:** the worst outcome. Code execution or an auth bypass ranks above memory disclosure, which ranks above denial of service.
- **Reachability:** whether untrusted input reaches the bug with default settings, or only with an unusual option.
- **Reach:** how widely the library is used.
- **Exploitation:** whether it has been exploited in the wild.
- **Fix:** whether a fixed release exists. Unpatched issues may require disabling the affected path, adding an application limit, applying a verified patch or migrating.

Where several entries share one upgrade, they appear together.

01. **fastjson 1.2.68–1.2.83: gadget-free pre-auth RCE** ([CVE-2026-16723](fastjson-checkautotype-spring-boot-rce.md)). Exploited in the wild, and works with default settings in Spring Boot fat jars. Upgrade to 1.2.84 or move to fastjson2 / Jackson.
02. **orjson 2.0.10–3.13.0: key substitution through the `loads()` key cache** ([CVE-2026-111182](orjson-key-cache-hash-collision.md)). A collision can substitute a different cached key across requests. Checking a signature over the original bytes does not ensure that decoded keys retain their meaning. No upstream fix established; see the entry for alternatives.
03. **orjson 3.12.0 and 3.13.0: heap overflow in default `dumps()`** ([CVE-2026-111186](orjson-dumps-mixed-array-heap-overflow.md)). Code execution was demonstrated when serializing crafted mixed arrays. No upstream fix established.
04. **orjson 3.10.6–3.13.0: OOB write serializing nested arrays** ([CVE-2026-120505](orjson-nested-array-closing-oob-write.md)). The bounds checks are `debug_assert!` only, so they are absent from release wheels. No upstream fix.
05. **jackson-databind: polymorphic type-validation bypasses** ([CVE-2026-110879](jackson-databind-ptv-generic-type-incomplete-fix.md), incomplete fix of [CVE-2026-54512](jackson-databind-ptv-generic-type-bypass.md), and [CVE-2026-54513](jackson-databind-subtype-array-bypass.md)). RCE depends on class-name polymorphism and available classes. The later generic-type fix is in 2.18.12 / 2.21.8 / 2.22.4 / 3.1.8 / 3.2.4. The separate [Comparable default-validator issue](jackson-databind-comparable-unsafe-base-type.md) demonstrates unauthorized object construction, not RCE by itself.
06. **JSONata: code execution from crafted expressions** ([CVE-2026-77413/77414/77415](jsonata-expression-code-execution.md)). CVSS v4 9.3, critical wherever users can write expressions, as in integration and low-code tools. Upgrade to 1.8.9 / 2.2.1.
07. **JSONPath evaluators: execution from untrusted expressions.** npm [jsonpath / static-eval](jsonpath-static-eval-code-injection.md) is fixed in 1.3.0; [jsonpath-plus nested-filter escape](jsonpath-plus-safe-evaluator-escape.md) in 11.0.1. These require attacker influence over the expression, not just the queried JSON.
08. **Go `encoding/json`: error-value amplification** ([CVE-2026-97050](go-encoding-json-legacy-error-amplification.md)). Legacy error semantics allocate excessive error values on malicious decoding failures. Check the typed destination and error mode; the v2 mode with legacy semantics disabled is distinct. Upgrade Go to 1.26.12 / 1.27.5.
09. **serde_json: private RawValue representation bypasses the depth limit** ([RUSTSEC-2026-0650](serde-json-rawvalue-depth-bypass.md)). Check parsing into `Value` with the relevant feature configuration. Upgrade to 1.0.157, which also fixes [raw-value injection](serde-json-rawvalue-from-map-injection.md).
10. **jackson-core: async parser ignores number-length limits** ([CVE-2026-18401](jackson-core-async-max-number-length.md), [CVE-2026-68494](jackson-core-async-chunked-digits.md)). The non-blocking parser sits under Spring WebFlux request bodies, and long numbers make it run out of memory or parse quadratically. Upgrade to 2.18.8 / 2.21.4 / 3.1.4 or later.
11. **System.Text.Json / .NET runtime DoS:** [validation CPU exhaustion](dotnet-system-text-json-dos-dec-a.md) and [unbounded property-name caching](dotnet-system-text-json-dos-dec-b.md). These have different mechanisms and incomplete public trigger details. Upgrade affected runtime/package lines to 10.0.16 / 11.0.1; rebuild self-contained applications.
12. **devalue: parser pollution, sparse-array DoS and backing-buffer disclosure** ([CVE-2026-30226](devalue-parse-prototype-pollution.md), [CVE-2026-42570](devalue-sparse-array-dos.md), [CVE-2026-92708](devalue-arraybuffer-backing-leak.md)). The disclosure occurs during serialization of a view into a larger backing buffer. Upgrade to 5.9.3 for the listed batch; test each API separately.
13. **flatted: prototype exposure through `__proto__` references** ([CVE-2026-33228](flatted-proto-prototype-pollution.md)). Parsing can expose `Array.prototype` for modification by a later operation. Upgrade to 3.4.2; distinguish returned references from actual global modification.
14. **ujson: leaks on failing decode and encode paths.** The [out-of-range integer leak](ujson-out-of-range-integer-leak.md) is fixed in 5.12.0, but the [recursive default-handler leak](ujson-recursive-default-leak.md) requires 6.0.0. Repeated failures matter even when each call raises an error.
15. **Jackson: depth and numeric-conversion limits.** Check the [jackson-core 3.0 nesting bypass](jackson-core-nesting-depth-bypass.md) and [quadratic XML Duration parsing](jackson-databind-duration-quadratic-parse.md). The latter targets `javax.xml.datatype.Duration`, not `java.time.Duration`. Use the branch-specific fixes listed on each page.
16. **json-smart: strict-mode bypass with a 0x1A byte** ([CVE-2026-113602](json-smart-strict-mode-0x1a-bypass.md)). A parser differential in a validating parser, which matters wherever one parser validates JSON and another consumes it. No fix listed.
17. **jackson-databind: ignored-field and view restrictions bypassed** ([contextual case-insensitive handling](jackson-databind-case-insensitive-ignore-bypass.md), [renamed getter / ignored setter](jackson-databind-jsonignore-renamed-setter.md), [record naming strategy](jackson-databind-record-jsonignore-naming-strategy.md) and other entries). Test the exact annotations, creator path and property mutability; upgrade using each entry’s affected branch.
18. **cJSON: memory safety, patch semantics and correctness.** See [merge-patch lifetime errors](cjson-merge-patch-use-after-free.md), [printing integer overflow](cjson-print-string-ptr-integer-overflow.md) and the [33-case report index](cjson-unassigned-bugs-joshua-rogers.md). The batch overlaps individual CVEs and includes caller-dependent robustness issues; do not count it as 33 additional remote exploits.
19. **JSON::XS: heap OOB write and use-after-free in incremental parsing and FREEZE** ([CVE-2026-129114](json-xs-2026-129114.md), [CVE-2026-129115](json-xs-2026-129115.md), [CVE-2026-129113](json-xs-2026-129113.md)). Scored 9.1–9.8, but `incr_parse` or `allow_tags` is needed. Upgrade to 4.05.
20. **Cpanel::JSON::XS: OOB write, use-after-free and type confusion** ([CVE-2026-110680](cpanel-json-xs-2026-110680.md), [CVE-2026-110686](cpanel-json-xs-2026-110686.md), [CVE-2026-9334](cpanel-json-xs-dupkeys-type-confusion.md) and the 4.80 batch). Upgrade to 4.80.
21. **Oj (Ruby): use-after-free and heap overflow** ([CVE-2026-54897](oj-2026-54897.md), [CVE-2026-54903](oj-2026-54903.md) and nine others). Popular in Rails apps, but most bugs need a specific mode or option. Upgrade to 3.17.3.
22. **org.json: unbounded numeric string DoS** ([CVE-2026-59171](org-json-tokener-numeric-string-dos.md)). Default `JSONTokener`, and widely used. Upgrade to 20260719.
23. **RapidJSON: `Writer` overflow and OOB reads** ([CVE-2026-137415](rapidjson-writer-writestring-integer-overflow.md), [CVE-2026-124586](rapidjson-diyfp-cached-power-oob-read.md), [CVE-2026-116620](rapidjson-regex-stringstream-oob-read.md)). A writer fix commit is linked, but its released version and fixes for the other two are not established here. Verify the actual vendored revision.
24. **orjson < 3.11.6: unbounded recursion in `dumps()`** ([CVE-2025-67221](orjson-dumps-unbounded-recursion.md)). Fixed, but older pinned versions are still common.
25. **simdjson: narrow API and architecture paths.** The [`parse_unpadded()` over-read](simdjson-parse-unpadded-oob-read.md) has a linked fix commit without an established release; the [32-bit builder overflow](simdjson-string-builder-integer-overflow.md) is fixed in 4.6.4. Do not infer that one version claim covers both.
26. **Ruby `json` gem: format-string injection, OOB write and UAF** ([duplicate-key formatting](ruby-json-duplicate-key-format-string.md), [control-character parsing](ruby-json-control-characters-oob-write.md), [resumable-parser lifetime](ruby-json-resumable-parser-uaf.md)). Each requires its specific option or API. Use the fixed gem versions on the individual pages.
27. **jq ≤ 1.8.1: heap overflows and recursion** ([CVE-2026-32316](jq-string-append-integer-overflow.md), [CVE-2026-49839](jq-rawfile-heap-oob-write.md), [CVE-2026-40164](jq-fixed-murmurhash-seed.md) and others). Relevant when jq or libjq processes untrusted input in pipelines. Upgrade to 1.8.2.
28. **Eclipse Parsson: no document-size cap** ([CVE-2026-9563](parsson-document-size-dos.md)). The default JSON-P implementation in Jakarta EE servers. Upgrade to 1.1.8.
29. **Jawn (used by circe): nesting and chunking DoS** ([CVE-2026-59990](jawn-nesting-depth-heap-exhaustion.md), [CVE-2026-61814](jawn-async-parser-quadratic.md)). Upgrade to 1.7.0.
30. **Elixir `JSON`: unbounded integer literals** ([CVE-2026-115274](elixir-json-unbounded-integer.md)). Fixed in 1.18.6 / 1.19.7 / 1.20.5.

Recurring themes:

- limits bypassed by chunking, alternate APIs, nested conversion or later tree mutation
- quadratic/exponential work, short-input amplification and unbounded caches
- cleanup leaks, aliasing and callbacks invalidating borrowed pointers
- parser/generator differences in duplicate keys, encodings and numeric values
- prototype exposure versus actual prototype mutation, and evaluation of untrusted expressions
- unchecked capacity arithmetic and writes hidden by debug-only assertions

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
  YAML parsers and general HTTP clients. JSON-specific URL loaders and patch
  authorization hazards are retained as explicitly labelled integration cases.
- **Dates:** the earliest publication date located, which may be a public issue
  or fix before the CVE. Where only the advisory date is established, the page
  retains that date. A 2026 CVE publication does not bring a known pre-2026
  disclosure into scope; CVE identifier years alone do not determine inclusion.

The original collection and follow-up review used:

- the [Trail of Bits orjson disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
  and [CERT/CC VU#691395](https://kb.cert.org/vuls/id/691395)
- the NVD API, the GitHub Advisory Database, OSV, RustSec and the Go vulnerability
  database
- the [oss-security](https://www.openwall.com/lists/oss-security/) mailing list
- Hacker News through [hn.algolia.com](https://hn.algolia.com/), plus security blogs
  and vendor advisories

The 2026-12-11 follow-up read all 180 original entries, compared available CVE
records with their descriptions, searched for omissions across major JSON libraries
and followed selected vendor issues, fixes and release notes. It added a proposed
probe and expected behavior to every entry, corrected mechanisms and version claims,
and expanded grouped reports. This was a documentation review; no vulnerable-library
reproducers were executed.

## Caveats

- Many 2026 CVE numbers have six digits (for example CVE-2026-111182). They are
  reproduced as the sources print them.
- **orjson ID mismatch.** CERT/CC maps CVE-2026-120505 to the nested-array overflow and
  CVE-2026-120506 to the NumPy overflow. But the published CVE-2026-120506 record
  describes the nested-array bug, and CVE-2026-120505 was not yet published on
  2026-12-11.
- Severity scores are CVSS 3.1 unless marked v4. Where GHSA and NVD disagree, both are
  given. Oj in particular has large discrepancies.
- **Search coverage is not completeness.** Targeted searches found the additions
  above; they do not establish that other libraries have no vulnerabilities.
- **Incomplete technical evidence:** some records, including
  [.NET preview DoS](dotnet-system-text-json-dos-11-rc.md) and
  [kotlinx.serialization](kotlinx-serialization-recursive-json-dos.md), do not
  identify a sufficiently precise failing path. Their checks are exploratory,
  not confirmed equivalent regressions. The cJSON batch links to each numbered
  source case rather than reproducing all harnesses here.
- **Rejected or misleading identifiers:** do not treat rejected
  [CVE-2026-9146](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/9xxx/CVE-2026-9146.json)
  or [CVE-2026-63726](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/63xxx/CVE-2026-63726.json)
  as active json-c advisories. The reviewed json-c changelog mentions
  [CVE-2026-11322](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/11xxx/CVE-2026-11322.json),
  whose current record concerns another product; the new json-c entries use
  their actual issue links instead.
- A reported fixed version applies to that entry and release branch, not every
  issue in the library. Where a patch exists without an established release,
  verify the commit in the deployed or vendored code.

## JSON libraries

141 entries, newest known date first. Each line gives the library, identifiers, issue, class, severity and fix.

- **2026-12-11** System.Text.Json / .NET runtime (.NET), CVE-2026-136570, GHSA-mr7c-36pq-2g89: [Unbounded property-name cache exhausts memory](dotnet-system-text-json-dos-dec-b.md). Unbounded cache / memory exhaustion; High, CVSS 7.5; fixed: 10.0.16, 11.0.1.
- **2026-12-10** orjson (Python), CVE-2026-111189: [use-after-free read when decoding a released memoryview](orjson-loads-released-memoryview-uaf.md). CWE-416 Use After Free; No CVSS published; fixed: Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork.
- **2026-12-10** orjson (Python), CVE-2026-111182: [key substitution through hash collisions in the `loads()` key cache](orjson-key-cache-hash-collision.md). CWE-328 Use of Weak Hash, CWE-1025 Comparison Using Wrong Factors; No CVSS published. Trail of Bits calls the orjson findings "critical"; fixed: Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork.
- **2026-12-10** orjson (Python), CVE-2026-111186: [heap buffer overflow when serializing mixed arrays](orjson-dumps-mixed-array-heap-overflow.md). CWE-122 Heap-based Buffer Overflow; No CVSS published. Code execution was demonstrated; fixed: Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork.
- **2026-12-10** System.Text.Json / .NET runtime (.NET), CVE-2026-128145, GHSA-jhxf-6qff-p2jg: [Excessive validation CPU (also System.Formats.Cbor)](dotnet-system-text-json-dos-dec-a.md). Algorithmic complexity / CPU exhaustion; High, CVSS 7.5; fixed: 10.0.16, 11.0.1.
- **2026-12-08** serde_json (Rust), RUSTSEC-2026-0659: [Non-UTF-8 error string when deserializing `HashMap<bool, _>`](serde-json-bool-key-non-utf8-error.md). Undefined behaviour (invalid str); No CVSS; fixed: 1.0.156 (RustSec).
- **2026-12-08 (CERT/CC)** orjson (Python), CVE-2026-120506: [heap overflow from under-reserving NumPy float64 arrays](orjson-numpy-f64-under-reservation.md). Heap-based buffer overflow / out-of-bounds write; No CVSS published; fixed: Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork.
- **2026-12-08 (CERT/CC), revised 2026-12-10** orjson (Python), CVE-2026-120505: [out-of-bounds write from unchecked array-closing writes](orjson-nested-array-closing-oob-write.md). CWE-122 Heap-based Buffer Overflow, CWE-787 Out-of-bounds Write; No CVSS published. The reporter demonstrated potential remote code execution; fixed: Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork.
- **2026-12-08** encoding/json (Go stdlib) (Go), CVE-2026-97050, GO-2026-7038: [Legacy error semantics let input create huge numbers of error values](go-encoding-json-legacy-error-amplification.md). Resource exhaustion / DoS; Not stated; fixed: Go 1.26.12, 1.27.5.
- **2026-12-07** serde_json (Rust), RUSTSEC-2026-0649: [RawValue deserialized from a Map skips validation](serde-json-rawvalue-from-map-injection.md). Missing validation / JSON injection; No CVSS; fixed: 1.0.157.
- **2026-12-07** serde_json (Rust), RUSTSEC-2026-0650: [RawValue private key bypasses the nesting-depth limit](serde-json-rawvalue-depth-bypass.md). Stack overflow / DoS; No CVSS; fixed: 1.0.157.
- **2026-12-01** json (Ruby gem) (Ruby), CVE-2026-141523, GHSA-cjpr-jw2g-fw99: [OOB write with allow_control_characters: true](ruby-json-control-characters-oob-write.md). OOB write; Medium, CVSS 6.5; fixed: 2.18.2, 2.19.3.
- **2026-12-01** jackson-core (Java), CVE-2026-110729: [Async parser hex-number length check missed at chunk boundary](jackson-core-async-hex-chunk-boundary.md). Resource exhaustion / DoS; Low, CVSS 3.7; fixed: 3.2.4.
- **2026-11-26** RapidJSON (C++), CVE-2026-137415: [Integer overflow in Writer::WriteString](rapidjson-writer-writestring-integer-overflow.md). Integer overflow; High, CVSS 7.3 (v4 6.9), public PoC; fixed: Commit 297637bc0a0f00dc504dbc1a47ebdaa577f8ae19; released version not established.
- **2026-11-23** kotlinx.serialization (Kotlin), CVE-2026-135271: [Recursive JSON decoding DoS](kotlinx-serialization-recursive-json-dos.md). Uncontrolled recursion / DoS; Low, CVSS 3.1 3.7; fixed: 1.12.0.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129115: [Freed stack memory read when FREEZE grows the Perl stack (encode_rv)](json-xs-2026-129115.md). Use after free; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129114: [1-byte heap OOB write in incr_parse on a 1-byte chunk](json-xs-2026-129114.md). Heap OOB write; Critical, CVSS 9.8; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-129113: [incr_skip corrupts the buffer length after a top-level number](json-xs-2026-129113.md). Integer underflow / crash; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124541: [Leak of an allocated long string after a later parse error](json-xs-2026-124541.md). Memory leak / DoS; High, CVSS 7.5; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124540: [Nested tagged values under allow_tags not limited by max_depth](json-xs-2026-124540.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124539: [Decoded key leaked when an object is missing a colon (decode_hv)](json-xs-2026-124539.md). Memory leak / DoS; Critical, CVSS 9.1; fixed: 4.05.
- **2026-11-14** JSON::XS (Perl), CVE-2026-124536: [incr_parse buffers past max_size after a NUL byte](json-xs-2026-124536.md). Memory exhaustion; High, CVSS 7.5; fixed: 4.05.
- **2026-11-10** System.Text.Json / .NET runtime (.NET), CVE-2026-120796, GHSA-cpw3-h88j-9f6x: [.NET denial of service](dotnet-system-text-json-dos-11-rc.md). DoS; Medium, CVSS 4.6 (advisory text 5.3); fixed: 11.0.0.
- **2026-11-09** RapidJSON (C++), CVE-2026-124586: [OOB read in GetCachedPowerByIndex (diyfp.h)](rapidjson-diyfp-cached-power-oob-read.md). OOB read; High, CVSS 7.3, public PoC; fixed: No fix.
- **2026-11-09** org.json (JSON-java) (Java), CVE-2026-59171, GHSA-ghc9-756g-vrcv: [Unbounded numeric string DoS in JSONTokener](org-json-tokener-numeric-string-dos.md). Resource exhaustion / DoS; Medium, CVSS 5.9; fixed: 20260719.
- **2026-10-30** JSON (Elixir stdlib) (Elixir), CVE-2026-115274: [Unbounded integer literal length](elixir-json-unbounded-integer.md). Algorithmic complexity / DoS; Medium, CVSS v4 6.9; fixed: 1.18.6, 1.19.7, 1.20.5.
- **2026-10-27** RapidJSON (C++), CVE-2026-116620: [OOB read in GenericStringStream::Take in the regex parser](rapidjson-regex-stringstream-oob-read.md). OOB read; High, CVSS 7.3 (v4 5.5), public PoC; fixed: No fix.
- **2026-10-26** flatcc (C), CVE-2026-116733: [JSON number parser over-read](flatcc-json-number-over-read.md). OOB read; Low, CVSS 3.7 (v4 6.3); fixed: Not stated.
- **2026-10-22** Vaadin android-json (org.json fork) (Java), CVE-2026-110974: [Unbounded recursion leads to StackOverflowError](vaadin-android-json-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS v4 6.3; fixed: None; move to org.json >= 20231013.
- **2026-10-22** stream-json (JavaScript), CVE-2026-114129, GHSA-jj87-hc4r-jwfw: [FlexAssembler is O(depth²)](stream-json-flexassembler-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 6.2; fixed: 3.7.0.
- **2026-10-20** json-smart (Java), CVE-2026-113602, GHSA-77mf-7xf5-w9wc: [Strict-mode trailing-data check bypassed with a 0x1A byte](json-smart-strict-mode-0x1a-bypass.md). Parser differential; Medium, CVSS 5.3 (v4 6.9); fixed: None listed.
- **2026-10-20** jackson-databind (Java), CVE-2026-110879, GHSA-m8xf-2cr7-77ph: [Incomplete fix for CVE-2026-54512 enables RCE](jackson-databind-ptv-generic-type-incomplete-fix.md). Deserialization of untrusted data / RCE; Critical, CVSS 9.8; fixed: 2.18.12, 2.21.8, 2.22.4, 3.1.8, 3.2.4.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110688: [Incremental values repeatedly validate the buffer suffix](cpanel-json-xs-2026-110688.md). Algorithmic complexity / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110687: [Canonical comparison and output disagree on encoding](cpanel-json-xs-2026-110687.md). Incorrect output; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110686: [Self-removing filter leaves dangling callbacks](cpanel-json-xs-2026-110686.md). Use after free; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110685: [Throwing THAW leaks decoded tagged arguments](cpanel-json-xs-2026-110685.md). Memory leak / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110684: [Stringification retains objects and temporary strings](cpanel-json-xs-2026-110684.md). Memory leak / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110682: [Chunk boundaries change top-level scalar framing](cpanel-json-xs-2026-110682.md). Parser differential; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110681: [Thread cloning retains another interpreter’s scalars](cpanel-json-xs-2026-110681.md). Use after free; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110680: [Hash growth overruns canonical key storage](cpanel-json-xs-2026-110680.md). OOB write; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110678: [Incremental buffering exceeds max_size](cpanel-json-xs-2026-110678.md). Memory exhaustion; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110677: [Duplicate-value accumulator leak](cpanel-json-xs-2026-110677.md). Memory leak / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110676: [Bignum serialization expands compact exponents](cpanel-json-xs-2026-110676.md). Resource exhaustion / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110675: [Bare keys bypass UTF-8 validation](cpanel-json-xs-2026-110675.md). Improper input validation; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110674: [Duplicate non-ASCII bare keys cause type confusion](cpanel-json-xs-2026-110674.md). Type confusion; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110673: [Tagged-value nesting bypasses max_depth](cpanel-json-xs-2026-110673.md). Uncontrolled recursion / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-19** Cpanel::JSON::XS (Perl), CVE-2026-110672: [Decoded-key leak on rejected objects](cpanel-json-xs-2026-110672.md). Memory leak / DoS; Not individually scored in the reviewed record; fixed: 4.80.
- **2026-10-16** jackson-core (Java), CVE-2026-68498: [Name-length limit not enforced in `ReaderBasedJsonParser._parseName2`](jackson-core-reader-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-05** stream-json (JavaScript), CVE-2026-104183, GHSA-mjw6-4jj6-33hc: [Assembler prototype pollution](stream-json-assembler-prototype-pollution.md). Parsed-object prototype replacement; Medium, CVSS 5.1; fixed: 3.6.0.
- **2026-10-01** stream-json (JavaScript), CVE-2026-104182, GHSA-hqr4-qq8f-hg3x: [JSONC comment rescan is quadratic](stream-json-jsonc-comment-rescan.md). Algorithmic complexity (CWE-407); Medium, CVSS 6.2; fixed: 3.6.0.
- **2026-10-01** jackson-core (Java), CVE-2026-89407, GHSA-p6pp-m3f8-5c89: [Quadratic regex in NumberInput.PATTERN_FLOAT](jackson-core-float-pattern-regex.md). ReDoS; High, CVSS 7.5; fixed: 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.2.
- **2026-09-28** jackson-databind (Java), CVE-2026-19032, GHSA-wjgm-6hv5-3cvf: [No scheme allowlist for Path FileSystemProvider](jackson-databind-path-scheme-allowlist.md). SSRF / unsafe resource access; Medium, CVSS 5.3; fixed: See advisory.
- **2026-09-28** jackson-databind (Java), CVE-2026-83557, GHSA-gx83-3vf8-gh7j: [Comparable missing from unsafe base types in the default validator](jackson-databind-comparable-unsafe-base-type.md). Deserialization of untrusted data; Medium, CVSS 5.6; fixed: See advisory.
- **2026-09-24** simdjson (C++), CVE-2026-88358: [1-byte heap over-read in parse_unpadded() on truncated documents](simdjson-parse-unpadded-oob-read.md). OOB read (CWE-125); Medium, CVSS 6.5; fixed: Commit 20b28712 (no release stated).
- **2026-09-23** Jawn (Scala), CVE-2026-59990, GHSA-cc4v-rvgp-2pf3: [No nesting-depth limit leads to heap exhaustion](jawn-nesting-depth-heap-exhaustion.md). Resource exhaustion (CWE-770); High, CVSS 7.5; fixed: 1.7.0.
- **2026-09-23** Jawn (Scala), CVE-2026-61814, GHSA-w4cm-gvhj-cgw6: [AsyncParser rescans incomplete tokens on every chunk](jawn-async-parser-quadratic.md). Algorithmic complexity (CWE-407); High, CVSS 7.5; fixed: 1.7.0.
- **2026-09-23** jackson-core (Java), CVE-2026-89425, GHSA-7hhh-6rmp-j9qf: [Unbounded error-token length in UTF8DataInputJsonParser](jackson-core-error-token-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.3.
- **2026-09-22** jackson-databind (Java), CVE-2026-91776, GHSA-wv8q-qhhj-9h54: [Unbounded cache growth from unknown type ids](jackson-databind-unknown-type-id-cache.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: See advisory.
- **2026-09-22** jackson-databind (Java), CVE-2026-91777, GHSA-cxp5-3px4-pw24: [Quadratic forward-reference completion](jackson-databind-forward-reference-quadratic.md). Algorithmic complexity / DoS; High, CVSS 7.5; fixed: See advisory.
- **2026-09-10** cJSON (C), CVE-2026-87933: [Use-after-free in cJSONUtils_MergePatch()](cjson-merge-patch-use-after-free.md). Use after free; High, CVSS 7.3; fixed: No upstream release.
- **2026-09-06** ujson (Python), CVE-2026-145573, GHSA-2rgv-xv42-4wpf, GHSA-8g3h-c45c-7pg3: [Reference leak in Object_beginTypeContext with a recursive default= handler](ujson-recursive-default-leak.md). Reference leak / DoS; Low, CVSS 3.7; fixed: 6.0.0.
- **2026-09-03** stream-json (JavaScript), CVE-2026-71429, GHSA-528h-pc64-c93x: [Filter is O(depth²)](stream-json-filter-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 6.2; fixed: 3.5.0.
- **2026-08-31** struct2json (C), CVE-2026-82803: [NULL pointer dereference](struct2json-null-dereference.md). NULL dereference; Medium, CVSS v4 5.5; fixed: Not stated.
- **2026-08-21** jackson-databind (Java), CVE-2026-77310, GHSA-vvgp-rfg2-7rr6: [Incomplete fix of CVE-2026-54514 for InetAddress](jackson-databind-inetaddress-dns-incomplete-fix.md). SSRF / information disclosure; Medium, CVSS 5.3; fixed: See advisory.
- **2026-08-21** jackson-databind (Java), CVE-2026-68497, GHSA-q4xh-88c3-wmh7: [Quadratic XML Duration and XMLGregorianCalendar parsing](jackson-databind-duration-quadratic-parse.md). Algorithmic complexity / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-08-11** cJSON (C), CVE-2026-29036: [JSON Pointer ~0/~1 escape mishandling in decode_pointer_inplace()](cjson-json-pointer-escape-mishandling.md). Improper decoding / wrong-target write; High, CVSS 7.5 (v4 8.7); fixed: No upstream release.
- **2026-07-31** json (Ruby gem) (Ruby), CVE-2026-71847, GHSA-9hj4-r449-hfvc: [Use-after-free in JSON::ResumableParser#partial_value](ruby-json-resumable-parser-uaf.md). Use after free; Low; fixed: 2.21.2.
- **2026-07-29** cJSON (C), CVE-2026-67215: [Stack exhaustion applying untrusted RFC 6902 JSON Patch](cjson-json-patch-uncontrolled-recursion.md). Uncontrolled recursion (CWE-674); High, CVSS 7.5 (v4 8.7); fixed: No upstream release.
- **2026-07-29** cJSON (C), CVE-2026-67216: [Exponential running time in cJSON_Compare()](cjson-compare-exponential-time.md). Algorithmic complexity / DoS; High, CVSS 7.5 (v4 8.2); fixed: No upstream release.
- **2026-07-29** cJSON (C), CVE-2026-67217: [JSON Patch operations are not atomic](cjson-apply-patch-not-atomic.md). Incorrect behaviour order (CWE-696); Medium, CVSS 5.3 (v4 6.9); fixed: No upstream release.
- **2026-07-27** fastjson2 (Java), None assigned: [AutoType allowlist bypass through FNV-1a hash collisions](fastjson2-autotype-hash-collision-bypass.md). Weak hash / deserialization; Not scored; fixed: 2.0.63 (and hardening in fastjson 1.2.84).
- **2026-07-27** cJSON (C), CVE-2026-16554: [Integer overflow in print_string_ptr() on 32-bit platforms](cjson-print-string-ptr-integer-overflow.md). Integer overflow / heap overflow; High, CVSS 7.8 (CERT.PL v4 5.1); fixed: No upstream release.
- **2026-07-25** cJSON (C), Mixed; individual CVEs indexed separately: [Index of a 33-case memory-safety and correctness report](cjson-unassigned-bugs-joshua-rogers.md). Use after free, double free, integer overflow, data race, others; Not scored; fixed: No fixed release established for the whole batch.
- **2026-07-21** jackson-databind (Java), CVE-2026-59889, GHSA-5gvw-p9qm-jgwh: [@JsonView bypass with @JsonUnwrapped containers](jackson-databind-jsonview-unwrapped-container.md). Access control bypass; Medium, CVSS 6.5; fixed: See advisory.
- **2026-07-21** jackson-databind (Java), GHSA-mhm7-754m-9p8w: [@JsonView bypass with external type id](jackson-databind-jsonview-external-type-id.md). Access control bypass; Medium, CVSS 6.5; fixed: 2.18.9, 2.21.5; 3.x path fixed in 3.1.4.
- **2026-07-21** jackson-core (Java), CVE-2026-68494, GHSA-r7wm-3cxj-wff9: [Incomplete fix for CVE-2026-18401 with chunked digits](jackson-core-async-chunked-digits.md). Resource exhaustion / DoS; High, CVSS v4 8.7; fixed: 2.18.8, 2.21.4, 3.1.4.
- **2026-07-21** fastjson (Java), CVE-2026-16723, GHSA-crf3-v9rr-v7hj: [Gadget-free pre-auth RCE via checkAutoType resource probing](fastjson-checkautotype-spring-boot-rce.md). Deserialization / RCE; Critical, CVSS 9.0, exploited in the wild; fixed: 1.2.84.
- **2026-07-10** jackson-databind (Java), CVE-2026-59888, GHSA-3pjw-73gf-8qr5: [@JsonIgnore on a Record bypassed with a PropertyNamingStrategy](jackson-databind-record-jsonignore-naming-strategy.md). Access control bypass / mass assignment; Medium, CVSS 6.5; fixed: See advisory.
- **2026-07-06** Mojo::JSON (Mojolicious) (Perl), CVE-2026-14803: [No depth limit in the pure-Perl decoder](mojo-json-no-depth-limit.md). Uncontrolled recursion / DoS; Medium, CVSS 6.5; fixed: 9.47.
- **2026-07-02** Eclipse Parsson (Jakarta JSON-P) (Java), CVE-2026-9563: [No default cap on characters per document](parsson-document-size-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 1.1.8.
- **2026-06-25** jq / libjq (C), CVE-2026-54679, GHSA-29gj-222p-j7vx: [jvp_string_append overflow on 32-bit](jq-string-append-32bit-overflow.md). Integer overflow; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-25** jq / libjq (C), CVE-2026-49839, GHSA-cfh2-vwfq-qfmm: [--rawfile heap out-of-bounds write](jq-rawfile-heap-oob-write.md). Heap OOB write; High, CVSS 7.1; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-25** jq / libjq (C), CVE-2026-47770, GHSA-3pgx-frr7-3jxp: [Deep array == stack exhaustion](jq-deep-array-equality-stack-exhaustion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-06-23** jackson-databind (Java), CVE-2026-54513, GHSA-rmj7-2vxq-3g9f: [allowIfSubTypeIsArray allowlist bypass](jackson-databind-subtype-array-bypass.md). Deserialization of untrusted data; High, CVSS 8.1; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54518, GHSA-rcqc-6cw3-h962: [@JsonView bypass with unwrapped creator parameters](jackson-databind-jsonview-unwrapped-creator.md). Access control bypass; Medium, CVSS 6.5; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54517, GHSA-5hh8-q8hv-fr38: [View bypass for setterless containers during property-based creation](jackson-databind-jsonview-setterless-creator.md). Access control bypass; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-50193, GHSA-3wrr-7qpf-2prh: [Deep JsonNode toString() StackOverflowError](jackson-databind-jsonnode-tostring-stack-overflow.md). Stack overflow / DoS; High, CVSS 7.5; fixed: 2.14.0.
- **2026-06-23** jackson-databind (Java), CVE-2026-54516, GHSA-9fxm-vc8v-hj55: [Ignored setter bypass through a renamed getter and inferred field](jackson-databind-jsonignore-renamed-setter.md). Access control bypass / mass assignment; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54514, GHSA-hgj6-7826-r7m5: [InetSocketAddress eager DNS lookup](jackson-databind-inetsocketaddress-dns.md). SSRF / information disclosure; Medium, CVSS 5.3; fixed: See advisory.
- **2026-06-23** jackson-databind (Java), CVE-2026-54515, GHSA-5jmj-h7xm-6q6v: [Case-insensitive matching bypasses @JsonIgnoreProperties](jackson-databind-case-insensitive-ignore-bypass.md). Access control bypass / mass assignment; Medium, CVSS 5.3; fixed: 2.18.9, 2.21.5, 3.1.4 (per HeroDevs).
- **2026-06-19** ujson (Python), CVE-2026-54911, GHSA-3j69-69wj-xqx2: [Malformed UTF-8 silently rewritten with reject_bytes=False](ujson-reject-bytes-utf8-rewrite.md). Improper input validation / OOB read; Medium, CVSS 6.5; fixed: 5.13.0.
- **2026-06-19** Oj (Ruby), CVE-2026-54903, GHSA-475m-ph3x-64gp: [Integer overflow on strings over 2 GB](oj-2026-54903.md). Integer overflow / heap corruption; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54902, GHSA-m578-w5vf-rfcm: [SAJ cached long-key use-after-free](oj-2026-54902.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54901, GHSA-vwm4-62gf-x745: [array_class/hash_class not GC-marked](oj-2026-54901.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54900, GHSA-9cv6-qcjw-4grx: [Negative-size memcpy with a 65,535-byte key and create_id](oj-2026-54900.md). Memory corruption; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54899, GHSA-2cw7-v8ff-p88r: [Symbol-key cache toggle use-after-free](oj-2026-54899.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54898, GHSA-q2gm-54r6-8fwm: [SAJ callback input mutation use-after-free](oj-2026-54898.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54897, GHSA-9ppp-w3g4-fh4q: [Oj::Doc use-after-free via reentrant close](oj-2026-54897.md). Use after free; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54896, GHSA-35w3-pjm6-wj95: [Heap overflow dumping Exceptions with a large indent](oj-2026-54896.md). Heap overflow; High (GHSA); GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54592, GHSA-3m6q-jj5j-38c9: [Recursive each_child callbacks overwrite fixed path buffers](oj-2026-54592.md). Stack buffer overflow / DoS; High, CVSS 7.5; GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-19** Oj (Ruby), CVE-2026-54502, GHSA-3v45-f3vh-wg7m: [Oj.dump stack overflow with a large :indent](oj-2026-54502.md). Stack buffer overflow; CVSS v4 6.3-8.7; GHSA and NVD scores disagree; fixed: 3.17.2 (individual CVE record); 3.17.3 covers the full batch.
- **2026-06-19** Oj (Ruby), CVE-2026-54500, GHSA-fm7p-mprw-wjm9: [Uninitialized and OOB stack read for long keys in :object mode](oj-2026-54500.md). OOB read; Medium, CVSS 5.3; GHSA and NVD scores disagree; fixed: 3.17.3.
- **2026-06-16** jackson-databind (Java), CVE-2026-54512, GHSA-j3rv-43j4-c7qm: [PolymorphicTypeValidator bypass via generic type parameters](jackson-databind-ptv-generic-type-bypass.md). Deserialization of untrusted data (CWE-502); High, CVSS 8.1; fixed: 2.18.8, 2.21.4, 3.1.4.
- **2026-06-11** json (Ruby gem) (Ruby), CVE-2026-54696, GHSA-x2f5-4prf-w687: [Generator heap overflow streaming to an IO](ruby-json-generator-io-heap-overflow.md). Heap overflow; Low, CVSS 3.7; fixed: 2.19.9.
- **2026-06-03** Cpanel::JSON::XS (Perl), CVE-2026-9334: [Type confusion in decode_hv with dupkeys_as_arrayref](cpanel-json-xs-dupkeys-type-confusion.md). Type confusion (CWE-843); High, CVSS 7.3; fixed: 4.41.
- **2026-06-03** Cpanel::JSON::XS (Perl), CVE-2026-9516: [UTF-8 BOM plus a throwing filter callback causes an invalid free](cpanel-json-xs-bom-filter-invalid-free.md). Invalid free / DoS; High, CVSS 7.5; fixed: 4.41.
- **2026-05-24** jq / libjq (C), GHSA-ggc9-rpv2-xgpm, GHSA-gvwx-xj9r-3frq: [Pointer-arithmetic UB in UTF-8 next/backtrack](jq-utf8-pointer-arithmetic-ub.md). Undefined behaviour; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-14** simdjson (C++), CVE-2026-8295: [Integer overflow in string_builder::escape_and_append() on 32-bit builds](simdjson-string-builder-integer-overflow.md). Integer overflow (CWE-190) / OOB read; Medium, CVSS v4 6.9; fixed: 4.6.4.
- **2026-05-12** ujson (Python), CVE-2026-44660, GHSA-c38f-wx89-p2xg: [dump() leaks the serialized string when write() raises](ujson-dump-write-error-leak.md). Reference leak / DoS; High, CVSS 7.5 (v4 8.7); fixed: 5.12.1.
- **2026-05-11** jq / libjq (C), CVE-2026-41257, GHSA-4jm8-m363-4539: [Signed overflow in stack_reallocate](jq-stack-reallocate-signed-overflow.md). Integer overflow; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43896, GHSA-mg96-6h3q-g846: [Recursive object merge stack overflow](jq-object-merge-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-44777, GHSA-rmpv-jgvr-wpr9: [Mutual-include module loader recursion](jq-mutual-include-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43895, GHSA-7q7g-mrq3-phxr: [NUL bytes in import paths](jq-import-path-nul.md). Improper input handling; Medium, CVSS 4.4; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-41256, GHSA-vf2h-chrj-q3fg: [-f program file truncated at NUL](jq-from-file-nul-truncation.md). Improper input handling; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-43894, GHSA-5v7p-2r57-2g4g: [decNumber D2U() overflow leads to a stack write](jq-decnumber-d2u-overflow.md). Stack buffer overflow; Medium, CVSS 5.5 (GHSA 6.2); fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-11** jq / libjq (C), CVE-2026-40612, GHSA-r7m6-x9c7-h69j: [Unbounded recursion in jv_contains](jq-contains-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-05-08** lwjson (C), CVE-2026-29975: [Escaped backslash miscount hangs the stream parser](lwjson-escaped-backslash-hang.md). Infinite loop / DoS; High, CVSS 7.5; fixed: None listed.
- **2026-04-26** jq / libjq (C), GHSA-hj52-j2c9-r8r4: [Signed overflow in parser tokenadd](jq-tokenadd-signed-overflow.md). Integer overflow; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-22** facil.io / iodine (C (Ruby gem)), CVE-2026-41146: [Infinite loop in fio_json_parse](facil-io-json-parse-infinite-loop.md). Infinite loop / DoS; High, CVSS v4 8.7; fixed: Commit 5128747.
- **2026-04-19** json-c (C), Upstream issue #923; no CVE established: [Freeing a constructed tree can exhaust the stack](json-c-object-put-recursion.md). Destructor recursion / stack exhaustion; Not scored; fixed: 0.19 changelog lists iterative json_object_put; other recursive operations need separate review.
- **2026-04-14** jq / libjq (C), CVE-2026-33948, GHSA-32cx-cvvh-2wj9: [Input truncated at an embedded NUL](jq-nul-truncated-input-differential.md). Parser differential; Medium, CVSS 5.3; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-14** jq / libjq (C), CVE-2026-40164, GHSA-wwj8-gxm6-jc29: [Hardcoded MurmurHash3 seed allows hash flooding](jq-fixed-murmurhash-seed.md). Hash collision DoS; High, CVSS 7.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-32316, GHSA-q3h9-m34w-h76f: [Integer overflow in string concat/replace](jq-string-append-integer-overflow.md). Integer overflow / heap overflow; High, CVSS 7.5 (GHSA 8.2); fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-39956, GHSA-6gc3-3g9p-xx28: [Missing type checks in `_strindices`](jq-strindices-type-confusion.md). Type confusion / memory disclosure; Medium, CVSS 6.1; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-33947, GHSA-xwrw-4f8h-rjvg: [Unbounded recursion in setpath/getpath/delpaths](jq-setpath-unbounded-recursion.md). Uncontrolled recursion / DoS; Medium, CVSS 5.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-13** jq / libjq (C), CVE-2026-39979, GHSA-2hhh-px8h-355p: [OOB read in jv_parse_sized() error formatting](jq-parse-sized-error-oob-read.md). OOB read; Medium, CVSS 6.5; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-04-04** jackson-core (Java), GHSA-2m67-wjpj-xhg9: [Document-length constraint bypass](jackson-core-document-length-bypass.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 3.1.1.
- **2026-03-19** flatted (JavaScript), CVE-2026-33228, GHSA-rf6f-7fwh-wjgh: [__proto__ index leads to prototype pollution](flatted-proto-prototype-pollution.md). Prototype-reference exposure / downstream prototype pollution; Critical, CVSS 9.8 (v4 8.9); fixed: 3.4.2.
- **2026-03-18** ujson (Python), CVE-2026-32875, GHSA-c8rr-9gxc-jprv: [Integer overflow in indent buffer sizing](ujson-indent-integer-overflow.md). Integer overflow / buffer overflow; High, CVSS 7.5; fixed: 5.12.0.
- **2026-03-18** json (Ruby gem) (Ruby), CVE-2026-33210, GHSA-3m6g-2423-7cp3: [Format-string injection with allow_duplicate_key: false](ruby-json-duplicate-key-format-string.md). Format string (CWE-134); High, CVSS v4 8.3; fixed: 2.15.2.1, 2.17.1.2, 2.18.3, 2.19.2.
- **2026-03-18** buger/jsonparser (Go), CVE-2026-32285, GHSA-6g7g-w4f8-9c9x: [Denial of service on crafted input](buger-jsonparser-dos.md). DoS; High, CVSS 7.5; fixed: 1.1.2.
- **2026-03-17** ujson (Python), CVE-2026-32874, GHSA-wgvc-ghv9-3pmm: [Memory leak parsing integers outside the 64-bit range](ujson-out-of-range-integer-leak.md). Memory leak / DoS; High, CVSS 7.5; fixed: 5.12.0.
- **2026-03-12** flatted (JavaScript), CVE-2026-32141, GHSA-25h7-pfq9-p65f: [Recursive revive DoS](flatted-recursive-revive-dos.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 3.4.0.
- **2026-03-09** jq / libjq (C), GHSA-gf4g-95wj-4q4r: [Use-after-free / double free in jq_compile_args (args2obj)](jq-args2obj-double-free.md). Double free; Low; fixed: 1.8.2 (per GHSA/NVD data).
- **2026-03-04** jackson-core (Java), CVE-2026-29062, GHSA-6v53-7c9g-w56r: [Nesting-depth limit bypass in UTF8DataInputJsonParser/ReaderBasedJsonParser](jackson-core-nesting-depth-bypass.md). Stack overflow / DoS; High, CVSS 7.5 (v4 8.7); fixed: 3.1.0.
- **2026-03-01 (public issue); vendor notice 2026-03-02** ArduinoJson (C++), Upstream issue #2220; no CVE identified: [Large negative exponents overrun the powers-of-ten table](arduinojson-negative-exponent-oob-read.md). Out-of-bounds read / numeric conversion; Not scored; fixed: 5.13.6, 6.21.6, 7.2.2, 7.3.2, 7.4.3.
- **2026-02-28** jackson-core (Java), CVE-2026-18401, GHSA-72hv-8253-57qq: [Async parser ignores maxNumberLength](jackson-core-async-max-number-length.md). Resource exhaustion / DoS; Medium, CVSS v4 6.9; fixed: 2.18.6, 2.21.1, 3.1.0.
- **2026-02-21** zumba/json-serializer (PHP), CVE-2026-27206: [Object injection via @type](zumba-json-serializer-object-injection.md). Deserialization of untrusted data / possible RCE; High, CVSS 8.1; fixed: 3.2.3.
- **2026-01-25** json-c (C), Upstream issue #916; no CVE established: [A short JSON Pointer drives a huge array allocation](json-c-pointer-large-index-allocation.md). Sparse-index allocation amplification / DoS; Not scored; fixed: 0.19 changelog lists a fix; reporter also questions 0.19, so verify the exact revision.
- **2026-01-22** orjson (Python), CVE-2025-67221, GHSA-hx9q-6w63-j58v: [No recursion limit in dumps() on deeply nested input](orjson-dumps-unbounded-recursion.md). Uncontrolled recursion / DoS (CWE-770); High, CVSS v4 7.7; fixed: 3.11.6.
- **2026-01-09** fastjson (Java), CVE-2025-70974, GHSA-jm7w-5684-pvh8: [AutoType inclusion of functionality from an untrusted control sphere](fastjson-autotype-legacy-rce.md). Deserialization / RCE; Critical, CVSS 10.0; fixed: 1.2.48.

## JSON parsers embedded in other projects

18 entries, newest known date first. Each line gives the library, identifiers, issue, class, severity and fix.

- **2026-12-10** D-Link firmware json_loads (C (firmware)), CVE-2026-148951: [Unbounded recursion in json_loads](dlink-firmware-json-loads-recursion.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: Not stated.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-147264: [NULL dereference on key collision](misp-simdjson-plus-key-collision-null-deref.md). NULL dereference; High, CVSS v4 8.7; fixed: MISP 2.5.54.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-146998: [Encoder buffer overflow on certain doubles](misp-simdjson-plus-encoder-overflow.md). Buffer overflow; Critical, CVSS v4 10.0; fixed: MISP 2.5.54.
- **2026-12-08** simdjson_plus PHP extension (MISP) (PHP / C), CVE-2026-147170: [Heap table overflow from oversized objects in compressed bodies](misp-simdjson-plus-compressed-object-overflow.md). Heap overflow; Critical, CVSS v4 9.4; fixed: MISP 2.5.54.
- **2026-11-05** vault-java-driver JSON parser (Java), CVE-2026-112072: [No nesting limit in the bundled JSON parser](vault-java-driver-json-nesting.md). Uncontrolled recursion / DoS; Medium, CVSS 6.5; fixed: 7.0.0.
- **2026-10-21** Apache bRPC (RapidJSON-based) (C++), CVE-2026-87849: [OOB read in the Discovery response parser](brpc-discovery-rapidjson-oob-read.md). OOB read; Medium, CVSS 4.3; fixed: 1.18.0.
- **2026-10-13** libwebsockets LEJP (C), CVE-2026-95115: [Buffer overflow in the LEJP JSON parser](libwebsockets-lejp-buffer-overflow.md). Buffer overflow; High, CVSS 7.5; fixed: Not stated.
- **2026-10-08** hMailServer JSON reader (C++), CVE-2026-107574: [Duplicate detection scans every earlier object member](hmailserver-json-duplicate-scan-quadratic.md). Algorithmic complexity / DoS; See CVE record; fixed: 6.3.6.
- **2026-10-06** RabbitMQ Java client JSONReader (Java), CVE-2026-106121: [Hang or heap exhaustion on truncated input](rabbitmq-java-client-jsonreader-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.37.0.
- **2026-09-14** Gravity (gravity_json.c) (C), CVE-2026-90714: [Memory corruption in the bundled JSON parser](gravity-json-memory-corruption.md). Memory corruption; Medium, CVSS 6.3; fixed: 0.9.8.
- **2026-08-07** HAPI FHIR core JSON parser (Java), CVE-2026-62295: [No nesting limit in the JSON parser](hapi-fhir-json-nesting-dos.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 6.9.11.
- **2026-08-05** Apache Lucy (C), CVE-2026-61486: [Stack buffer overflow in the JSON parser's error reporter](apache-lucy-json-error-stack-overflow.md). Stack buffer overflow; Not stated; fixed: lucysearch 0.8.0; no new Apache release.
- **2026-07-24** Vim JSON decoder (C), GHSA-69ch-22ch-r887: [Use-after-free in json_decode_item() during channel reads](vim-json-decode-use-after-free.md). Use after free / OOB read; Medium (vendor); no CVSS stated; fixed: 9.2.0844.
- **2026-07-21 (repository advisory)** Power Grid Model JSON reader (C++ / Python), CVE-2026-76912, GHSA-jch4-ggwc-h4q5: [SAX visitor allocates buffers at every nesting level](power-grid-model-json-nesting-amplification.md). Nesting-driven heap amplification / DoS; Moderate (vendor); fixed: 1.13.111.
- **2026-07-20** SurrealDB JSON/value parser (Rust), CVE-2026-63760: [Recursion limit not enforced](surrealdb-parser-recursion-limit.md). Uncontrolled recursion / DoS; High, CVSS 7.5; fixed: 3.1.0.
- **2026-06-25** Apache Kvrocks bundled Lua cjson (C), CVE-2026-46752: [Heap overflow in bundled Lua cjson](kvrocks-lua-cjson-heap-overflow.md). Heap overflow; Critical, CVSS v4 10.0; fixed: 2.16.0.
- **2026-05-12** NanaZip ASAR JSON reader (C++), CVE-2026-42355, GHSA-4gxf-p4q6-gfrf: [ASAR JSON header nesting exhausts the stack](nanazip-asar-json-recursion.md). Uncontrolled recursion / DoS; See vendor advisory; fixed: 6.0.1698.0.
- **2026-01-27** RethinkDB bundled cJSON (C), CVE-2026-24810: [Buffer overflow in bundled src/cjson](rethinkdb-bundled-cjson-overflow.md). Buffer overflow; Critical, CVSS v4 10.0; fixed: Not stated.

## JSON-adjacent libraries

34 entries, newest known date first. Each line gives the library, identifiers, issue, class, severity and fix.

- **2026-11-25** bson-ruby (Ruby), CVE-2026-135226: [Type confusion in Extended JSON parsing](bson-ruby-extended-json-type-confusion.md). Type confusion; High, CVSS 7.5 (v4 8.7); fixed: 5.2.1.
- **2026-11-23** qri-io/jsonschema (Go), GO-2026-6941: [additionalProperties/unevaluatedProperties bypass](qri-io-jsonschema-additional-properties-bypass.md). Validation bypass; Not scored; fixed: No known fixed version.
- **2026-10-23** serialize-javascript (JavaScript), CVE-2026-115897, GHSA-m5m4-p8h7-m29v: [Cross-site scripting](serialize-javascript-xss-2.md). Cross-site scripting; Low; fixed: 7.1.3.
- **2026-10-01** jackson-dataformat-smile (Java), CVE-2026-68496: [Smile parser does not enforce maxNameLength](jackson-dataformat-smile-max-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-01** jackson-dataformat-cbor (Java), CVE-2026-68495: [CBOR parser does not enforce maxNameLength](jackson-dataformat-cbor-max-name-length.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2.
- **2026-10-01** devalue (JavaScript), GHSA-hx4r-w6wj-j8fg, GHSA-mcm9-63f2-9j32, GHSA-wf3x-273g-mvxv, GHSA-r9w8-h9r3-54w4, GHSA-x5rw-q4pp-hg5g, GHSA-4q55-j62x-fr9h: [Six GHSA-only advisories fixed in 5.9.3](devalue-october-batch.md). CPU/memory amplification, unhandled rejection, own-property hardening; Low-impact or constrained cases; see individual advisories; fixed: 5.9.3.
- **2026-09-30** serialize-javascript (JavaScript), CVE-2026-97711, GHSA-gfhx-hw2g-v5hg: [XSS via </script>](serialize-javascript-script-tag-xss.md). Cross-site scripting; Low; fixed: 7.1.2.
- **2026-09-25 (public fix); CVE 2026-12-09** jsonpath-plus (JavaScript), CVE-2026-135499: [Nested filters escape the safe evaluator](jsonpath-plus-safe-evaluator-escape.md). Evaluator sandbox escape / code execution; Critical, CVSS 3.1 9.8 / v4 9.3; fixed: 11.0.1.
- **2026-09-18** devalue (JavaScript), CVE-2026-92708, GHSA-j22f-vq7h-c4qm: [stringify/uneval leak the whole backing ArrayBuffer](devalue-arraybuffer-backing-leak.md). Information disclosure; High, CVSS 7.5; fixed: 5.9.3.
- **2026-09-16** devalue (JavaScript), CVE-2026-81176, GHSA-9rgm-9g3h-6x36: [Out-of-bounds index, quadratic parse](devalue-oob-index-quadratic.md). Algorithmic complexity / DoS; Medium, CVSS 5.3; fixed: 5.9.2.
- **2026-09-08** MongoDB Server $jsonSchema (C++), CVE-2026-82054: [JSON Pointer memory amplification in $jsonSchema](mongodb-jsonschema-pointer-amplification.md). Resource exhaustion / DoS; Medium, CVSS 6.5; fixed: 7.0.41, 8.0.30, 8.3.9.
- **2026-09-08** jackson-coreutils (Java), CVE-2026-86513: [Unbounded allocation in the JSON Pointer parser](jackson-coreutils-json-pointer-allocation.md). Resource exhaustion / DoS; Medium, CVSS 5.3; fixed: No fix.
- **2026-09-03** MongoDB C/C++ drivers (libbson JSON parser) (C), CVE-2026-84963, CVE-2026-84965, CVE-2026-84970: [Three vulnerabilities in the BSON/JSON parser](mongo-c-driver-bson-json-parser.md). Length truncation, stale-pointer write and out-of-bounds read; CNA CVSS 3.1: 5.3 / 5.1 / 6.2 respectively; fixed: C driver 1.30.9 / 2.5.2; C++ driver 4.5.2.
- **2026-08-21** JSONata (JavaScript), CVE-2026-77413, GHSA-8gq3-vp5j-2grp, CVE-2026-77414, GHSA-2943-5xfg-gq5f, CVE-2026-77415, GHSA-66mm-25pp-rfff: [Arbitrary code execution via crafted expressions (3 CVEs)](jsonata-expression-code-execution.md). Code injection / RCE; Critical, CVSS v4 9.3; fixed: 1.8.8 / 2.2.1 cover all three; $toMillis separately requires 1.8.9 on 1.x.
- **2026-07-29 (public issue); CVE 2026-09-07** java-json-tools json-patch (Java), CVE-2026-86319: [Repeated patch operations repeatedly copy the document](json-patch-operation-copy-amplification.md). Algorithmic complexity / DoS; Medium, CVSS 3.1 5.3 / v4 6.9 (CNA); fixed: No fixed release established.
- **2026-07-29 (public issue); CVE 2026-09-07** java-json-tools json-patch (Java), CVE-2026-86318: [Merge Patch conversion recurses without a depth guard](json-patch-merge-patch-recursion.md). Uncontrolled recursion / stack exhaustion; Medium, CVSS 3.1 5.3 / v4 6.9 (CNA); fixed: No fixed release established.
- **2026-07-29 (public issue); CVE 2026-09-08** java-json-tools json-patch (Java), CVE-2026-86512: [Copy and move require authorization of the source path](json-patch-copy-move-source-authorization.md). Application field-authorization hazard; Medium, CVSS 3.1 6.3 / v4 5.3 (CNA); fixed: No fixed release established; enforce application policy.
- **2026-07-28 (public issue); CVE 2026-09-07** jackson-coreutils (Java), CVE-2026-86321: [Untrusted URLs reach JsonLoader.fromURL](jackson-coreutils-url-fetch-ssrf.md). URL-loader SSRF / integration hazard; Medium, CVSS 3.1 5.3 / v4 6.9 (CNA); fixed: No fixed release established.
- **2026-07-28 (public issue); CVE 2026-09-08** jackson-coreutils (Java), CVE-2026-86511: [Plain-decimal output expands short exponent notation](jackson-coreutils-bigdecimal-amplification.md). Output memory amplification / DoS; Medium, CVSS 3.1 5.3 / v4 6.9 (CNA); fixed: No fixed release established.
- **2026-07-09** json-schema-ref-parser (JavaScript), CVE-2026-15195: [Prototype pollution in Refs.set/Pointer.set](json-schema-ref-parser-prototype-pollution.md). Prototype pollution; Medium, CVSS 6.3; fixed: 15.3.6.
- **2026-07-02** JSONata (JavaScript), CVE-2026-52746, GHSA-86vw-mfpg-wwv9: [$toMillis resource exhaustion](jsonata-tomillis-resource-exhaustion.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 1.8.9, 2.2.0.
- **2026-06-15** JSONata (JavaScript), CVE-2026-12208, GHSA-663r-x48j-fg8p: [Prototype pollution](jsonata-prototype-pollution.md). Prototype pollution; Medium, CVSS 5.3; fixed: 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory).
- **2026-05-14** devalue (JavaScript), CVE-2026-42570, GHSA-77vg-94rm-hx3p: [Sparse-array DoS](devalue-sparse-array-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.8.1.
- **2026-03-27** serialize-javascript (JavaScript), CVE-2026-34043, GHSA-qj8w-gfj5-8c6v: [CPU denial of service](serialize-javascript-cpu-dos.md). Algorithmic complexity / DoS; Medium, CVSS 5.9; fixed: 7.0.5.
- **2026-03-12** devalue (JavaScript), GHSA-mwv9-gp5h-frr4: [__proto__ own properties](devalue-proto-own-properties.md). Own-property hardening / downstream prototype injection; Low; fixed: 5.6.4.
- **2026-03-11** devalue (JavaScript), CVE-2026-30226, GHSA-cfw5-2vxh-hr84: [Prototype pollution in parse/unflatten](devalue-parse-prototype-pollution.md). Prototype pollution; Medium, CVSS v4 6.3 (NVD 7.5); fixed: 5.6.4.
- **2026-02-28** serialize-javascript (JavaScript), GHSA-5c6j-r48x-rmvq: [RCE via RegExp.flags / Date.toISOString](serialize-javascript-regexp-flags-rce.md). Code injection; High, CVSS 8.1; fixed: 7.0.3.
- **2026-02-19** devalue (JavaScript), GHSA-33hq-fvwr-56pm, GHSA-8qm3-746x-r74r: [Sparse-array amplification; uneval prototype pollution](devalue-sparse-array-and-uneval-pollution.md). DoS / prototype pollution; Low; fixed: 5.6.3.
- **2026-02-11** ajv (JavaScript), CVE-2025-69873, GHSA-2g4f-4pwh-qvx6: [ReDoS with $data](ajv-data-redos.md). ReDoS; Medium, CVSS v4 5.5; fixed: 6.14.0, 8.18.0.
- **2026-02-09** jsonpath (npm, dchester) (JavaScript), CVE-2026-1615, GHSA-87r5-mp6g-5w5j: [Code injection via static-eval](jsonpath-static-eval-code-injection.md). Code injection / RCE; Critical, CVSS 9.8; fixed: 1.3.0.
- **2026-01-28** jsonpath (npm, dchester) (JavaScript), CVE-2025-61140, GHSA-6c59-mwgh-r2x6: [Prototype pollution](jsonpath-prototype-pollution.md). Prototype pollution; Medium, CVSS v4 6.6 (NVD 9.8); fixed: 1.2.0.
- **2026-01-15** devalue (JavaScript), CVE-2026-22774, GHSA-vw5p-8cq8-m7mv: [Memory DoS in parse](devalue-parse-memory-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.6.2.
- **2026-01-15** devalue (JavaScript), CVE-2026-22775, GHSA-g2pg-6438-jwpf: [ArrayBuffer hydration DoS](devalue-arraybuffer-hydration-dos.md). Resource exhaustion / DoS; High, CVSS 7.5; fixed: 5.6.2.
- **2026** Various (upb, gjson, ruby/json) (Various), None assigned: [Duplicate-key parser differentials reported as issues](parser-differentials-without-cve.md). Parser differential; Not scored; fixed: See details.

## License

Copyright Samuel Colvin. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).

The licence covers the original writing in this repository. Quoted material, such as excerpts and proof-of-concept snippets from the linked advisories, blog posts and CVE records, remains under its sources' terms.
