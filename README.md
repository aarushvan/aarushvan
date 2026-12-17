# Aarush Vankadari

First-year CS undergrad. I build systems and developer tools in Go, C++20 and Node.js, and write formal proofs in Lean 4.

[LinkedIn](https://www.linkedin.com/in/aarushvnk/) · [Tracecut Profiler](https://aarushvan.github.io/tracecut/app.html) · [Packline Studio](https://aarushvan.github.io/packline/app.html) · [Drawplate Workbench](https://aarushvan.github.io/drawplate/workbench.html) · [Email](mailto:aarush.mitmpl2026@learner.manipal.edu)

## Featured Projects

| Project | Stack | Highlights | Live / CI |
| :--- | :--- | :--- | :--- |
| [tracecut](https://github.com/aarushvan/tracecut) | Node ESM, Canvas, SVG | Compares two profiles as a flamegraph, entirely in your browser.<br>Handles two 100,000-sample profiles in about 0.1 s. | [Overview](https://aarushvan.github.io/tracecut/) · [Studio](https://aarushvan.github.io/tracecut/app.html) · [![CI](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml) |
| [packline](https://github.com/aarushvan/packline) | Node ESM, SVG | Finds the smallest field order for C, Rust and Go structs.<br>Uses exact dynamic programming, not a sort heuristic. | [Overview](https://aarushvan.github.io/packline/) · [Studio](https://aarushvan.github.io/packline/app.html) · [![CI](https://github.com/aarushvan/packline/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/packline/actions/workflows/ci.yml) |
| [math-conjectures](https://github.com/aarushvan/math-conjectures) | Lean 4, Python, C/C++ | 15 standalone Lean 4 modules with no `sorry` and no Mathlib.<br>Includes an $n=5$ counterexample for MathOverflow #507835. | [![Verify](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml/badge.svg)](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml) |
| [drawplate](https://github.com/aarushvan/drawplate) | Node ESM, WebGL2, C++20 | One browser workbench and CLI for five tools: cleave, tapeline, slewbox, subpass and cadastre. | [Workbench](https://aarushvan.github.io/drawplate/workbench.html) · [![CI](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml) |
| [cadastre](https://github.com/aarushvan/cadastre) | Go, MCP | Offline code search with call-graph tracing and an MCP server.<br>Standard library only. | [![CI](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml) |

## Open Source

Merged pull requests:

- **[apache/arrow-go](https://github.com/apache/arrow-go)**
  - [#1821](https://github.com/apache/arrow-go/pull/1821): fixed approximate comparison of float16 arrays, which treated two identical infinities as different because `Inf - Inf` is `NaN`
  - [#1822](https://github.com/apache/arrow-go/pull/1822): added decimal32 and decimal64 column support to the CSV reader and writer
  - [#1824](https://github.com/apache/arrow-go/pull/1824): fixed integer to decimal scalar casts that ignored the scale, turning 5 into 0.05, and made them follow the same rules as array casts
  - [#1831](https://github.com/apache/arrow-go/pull/1831): fixed `RangeOfValuesUsed` counting values past the end of sliced lists and maps
  - [#1832](https://github.com/apache/arrow-go/pull/1832): fixed `is_in` returning wrong matches for sliced decimal and fixed size binary arrays
  - [#1833](https://github.com/apache/arrow-go/pull/1833): reused shared data buffers when concatenating slices of string view and binary view arrays
  - [#1834](https://github.com/apache/arrow-go/pull/1834): added JSON decoding for bool8 and timestamp_with_offset builders
  - [#1835](https://github.com/apache/arrow-go/pull/1835): made formatting decimal32 and decimal64 values as text about 14 times faster
  - [#1836](https://github.com/apache/arrow-go/pull/1836): preserved the `KeysSorted` flag when writing and reading Parquet maps with a stored Arrow schema
  - [#1840](https://github.com/apache/arrow-go/pull/1840): sped up `array.Diff` by comparing float, decimal, interval and view values directly
  - [#1844](https://github.com/apache/arrow-go/pull/1844): fixed `is_in` for boolean arrays by reading individual bits from the bitmap
  - [#1845](https://github.com/apache/arrow-go/pull/1845): sped up JSON encoding for integer and float arrays by writing values directly to the output buffer
- **[prometheus/client_python](https://github.com/prometheus/client_python)**
  - [#1285](https://github.com/prometheus/client_python/pull/1285): stopped each metric registration from copying the whole registry, cutting the time to create 10,000 counters from 1,547 ms to 18 ms
  - [#1291](https://github.com/prometheus/client_python/pull/1291): kept counter and info suffixes intact when OpenMetrics names are escaped
  - [#1292](https://github.com/prometheus/client_python/pull/1292): cleared the old exemplar when a counter is reset
- **[prometheus/client_golang](https://github.com/prometheus/client_golang)**
  - [#2304](https://github.com/prometheus/client_golang/pull/2304): stopped the API client from mixing rules of an earlier response into a reused result
- **[prometheus/client_rust](https://github.com/prometheus/client_rust)**
  - [#402](https://github.com/prometheus/client_rust/pull/402): fixed metrics of unknown type in three encoders, where scrapers could read their value as 0 or reject the output
- **[oras-project/oras-go](https://github.com/oras-project/oras-go)**
  - [#1894](https://github.com/oras-project/oras-go/pull/1894): made copies tag the destination even when a `PreCopy` hook skips the root
- **[fluent/fluent-bit](https://github.com/fluent/fluent-bit)**
  - [#12884](https://github.com/fluent/fluent-bit/pull/12884): made stalled TLS writes time out instead of retrying forever
- **[open-telemetry/opentelemetry-go-compile-instrumentation](https://github.com/open-telemetry/opentelemetry-go-compile-instrumentation)**
  - [#2042](https://github.com/open-telemetry/opentelemetry-go-compile-instrumentation/pull/2042): made recovered panics in instrumentation hooks print a stack trace

Also merged: [11 C++ fixes in AnyPS5](https://github.com/boykopovar/AnyPS5/pulls?q=is%3Apr+author%3Aaarushvan+is%3Amerged) for bounds checks, resource leaks and error handling, and [a Lean 4 proof](https://github.com/open-goat/pequalnp-proofs/pull/24847) in pequalnp-proofs.

## Technical Notes

- [How tracecut compares two profiles](notes/tracecut-engine.md): parsing three formats, merging stacks and diffing them in a Web Worker
- [How packline finds the smallest struct](notes/packline-layout.md): layout rules per language and the exact dynamic program

## Stack

`Go` · `C / C++20` · `Lean 4` · `JavaScript / Node.js` · `Python` · `WebGL2 / GLSL` · `Web AudioWorklet` · `SQLite` · `MCP`
