# Aarush Vankadari

First-year CS student. I make open-source libraries faster and fix the cases where they quietly return wrong answers, mostly in [Apache Arrow's Go library](https://github.com/apache/arrow-go). I also build developer tools in Go, C++20 and JavaScript, and write proofs in Lean 4.

[Website](https://aarush.tech) · [LinkedIn](https://www.linkedin.com/in/aarushvnk/) · [Email](mailto:aarush.mitmpl2026@learner.manipal.edu)

## Open source

[![arrow-go merged](https://img.shields.io/github/issues-search?query=repo%3Aapache%2Farrow-go%20is%3Apr%20is%3Amerged%20author%3Aaarushvan&label=apache%2Farrow-go%20merged&color=2ea44f)](https://github.com/apache/arrow-go/pulls?q=is%3Apr+is%3Amerged+author%3Aaarushvan)
[![All merged pull requests](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20author%3Aaarushvan%20-user%3Aaarushvan&label=all%20merged&color=2ea44f)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aaarushvan+-user%3Aaarushvan&type=pullrequests)

Merged work in Apache Arrow, Prometheus, Fluent Bit, OpenTelemetry and ORAS.

**Faster**

| Change | Before | After |
| :--- | ---: | ---: |
| Create 10,000 Prometheus counters in Python ([client_python #1285](https://github.com/prometheus/client_python/pull/1285)) | 1,547 ms | 18 ms |
| Diff two equal boolean arrays ([arrow-go #1892](https://github.com/apache/arrow-go/pull/1892)) | 6.56 ms | 9.86 µs |
| Find a field by name among 1,024 ([arrow-go #1891](https://github.com/apache/arrow-go/pull/1891)) | 22 µs | 37 ns |
| Diff two float64 arrays ([arrow-go #1840](https://github.com/apache/arrow-go/pull/1840)) | 9.95 ms | 0.34 ms |
| Sort 65,536 integers split across 16 chunks ([arrow-go #1882](https://github.com/apache/arrow-go/pull/1882)) | 9.09 ms | 0.34 ms |
| Seek through 1,600 Parquet row groups ([arrow-go #1883](https://github.com/apache/arrow-go/pull/1883)) | 122 ms | 4.7 ms |

**Correct**

- `sign` returned 1 or -1 for NaN on amd64 ([arrow-go #1908](https://github.com/apache/arrow-go/pull/1908))
- `is_in` matched the wrong rows for booleans and sliced decimals ([arrow-go #1832](https://github.com/apache/arrow-go/pull/1832), [#1844](https://github.com/apache/arrow-go/pull/1844))
- Stalled TLS writes retried forever instead of timing out ([fluent-bit #12884](https://github.com/fluent/fluent-bit/pull/12884))

**Smaller**

- About 156,000 fewer lines of assembly in arrow-go, by sharing kernels that did the same work ([#1869](https://github.com/apache/arrow-go/pull/1869), [#1870](https://github.com/apache/arrow-go/pull/1870), [#1908](https://github.com/apache/arrow-go/pull/1908))
- About 6,800 fewer lines of Go, by replacing generated code with generics ([#1841](https://github.com/apache/arrow-go/pull/1841), [#1846](https://github.com/apache/arrow-go/pull/1846))

## Projects

- **[Aorta](https://github.com/aarushvan/Aorta)** is a native code editor written in Blood, with no Electron or JavaScript runtime, 1-click VS Code import and a 13.4 MiB binary on Windows. [Website](https://aarush.tech/Aorta/) · [Releases](https://github.com/aarushvan/Aorta/releases/latest)
- **[tracecut](https://github.com/aarushvan/tracecut)** compares two performance profiles as one flamegraph, entirely in the browser. [Try it](https://aarush.tech/tracecut/app.html) · [How it works](notes/tracecut-engine.md)
- **[packline](https://github.com/aarushvan/packline)** finds the smallest field order for C, Rust and Go structs with an exact search. [Try it](https://aarush.tech/packline/app.html) · [How it works](notes/packline-layout.md)
- **[cadastre](https://github.com/aarushvan/cadastre)** is offline code search with call-graph tracing and an MCP server, in Go with only the standard library.
- **[math-conjectures](https://github.com/aarushvan/math-conjectures)** has proofs and counterexamples for conjectures from arXiv, OEIS and MathOverflow, many checked in Lean 4.
