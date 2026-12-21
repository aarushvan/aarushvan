# Aarush Vankadari

First-year CS undergrad. I build systems and developer tools in Go, C++20 and Node.js, and write formal proofs in Lean 4.

[Website](https://aarush.tech) · [LinkedIn](https://www.linkedin.com/in/aarushvnk/) · [Tracecut Profiler](https://aarush.tech/tracecut/app.html) · [Packline Studio](https://aarush.tech/packline/app.html) · [Drawplate Workbench](https://aarush.tech/drawplate/workbench.html) · [Email](mailto:aarush.mitmpl2026@learner.manipal.edu)

## Featured Projects

| Project | Stack | Highlights | Live / CI |
| :--- | :--- | :--- | :--- |
| [tracecut](https://github.com/aarushvan/tracecut) | Node ESM, Canvas, SVG | Compares two profiles as a flamegraph, entirely in your browser.<br>Handles two 100,000-sample profiles in about 0.1 s. | [Overview](https://aarush.tech/tracecut/) · [Studio](https://aarush.tech/tracecut/app.html) · [![CI](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml) |
| [packline](https://github.com/aarushvan/packline) | Node ESM, SVG | Finds the smallest field order for C, Rust and Go structs.<br>Uses exact dynamic programming, not a sort heuristic. | [Overview](https://aarush.tech/packline/) · [Studio](https://aarush.tech/packline/app.html) · [![CI](https://github.com/aarushvan/packline/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/packline/actions/workflows/ci.yml) |
| [math-conjectures](https://github.com/aarushvan/math-conjectures) | Lean 4, Python, C/C++ | 15 standalone Lean 4 modules with no `sorry` and no Mathlib.<br>Includes an $n=5$ counterexample for MathOverflow #507835. | [![Verify](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml/badge.svg)](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml) |
| [drawplate](https://github.com/aarushvan/drawplate) | Node ESM, WebGL2, C++20 | One browser workbench and CLI for five tools: cleave, tapeline, slewbox, subpass and cadastre. | [Workbench](https://aarush.tech/drawplate/workbench.html) · [![CI](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml) |
| [cadastre](https://github.com/aarushvan/cadastre) | Go, MCP | Offline code search with call-graph tracing and an MCP server.<br>Standard library only. | [![CI](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml) |

## Open Source

[![Merged pull requests](https://img.shields.io/github/issues-search?query=is%3Apr%20is%3Amerged%20author%3Aaarushvan%20-user%3Aaarushvan&label=merged%20pull%20requests&color=2ea44f)](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aaarushvan+-user%3Aaarushvan&type=pullrequests)

The bigger ones:

- **[apache/arrow-go #1869](https://github.com/apache/arrow-go/pull/1869) and [#1870](https://github.com/apache/arrow-go/pull/1870)**: removed about 66,000 lines of duplicate assembly for comparisons and transposes
- **[prometheus/client_python #1285](https://github.com/prometheus/client_python/pull/1285)**: creating 10,000 counters went from 1,547 ms to 18 ms
- **[apache/arrow-go #1892](https://github.com/apache/arrow-go/pull/1892)**: `array.Diff` on matching boolean arrays is about 665 times faster (6.56 ms to 9.86 µs)
- **[apache/arrow-go #1840](https://github.com/apache/arrow-go/pull/1840)**: `array.Diff` is about 30 times faster for floats and 45 times for string views
- **[apache/arrow-go #1841](https://github.com/apache/arrow-go/pull/1841) and [#1846](https://github.com/apache/arrow-go/pull/1846)**: replaced generated numeric builders and Parquet column writers with generics, about 6,800 fewer lines
- **[apache/arrow-go #1832](https://github.com/apache/arrow-go/pull/1832) and [#1844](https://github.com/apache/arrow-go/pull/1844)**: fixed `is_in` silently returning wrong matches for booleans and sliced decimals
- **[fluent/fluent-bit #12884](https://github.com/fluent/fluent-bit/pull/12884)**: stalled TLS writes time out instead of retrying forever

## Technical Notes

- [How tracecut compares two profiles](notes/tracecut-engine.md): parsing three formats, merging stacks and diffing them in a Web Worker
- [How packline finds the smallest struct](notes/packline-layout.md): layout rules per language and the exact dynamic program

## Stack

`Go` · `C / C++20` · `Lean 4` · `JavaScript / Node.js` · `Python` · `WebGL2 / GLSL` · `Web AudioWorklet` · `SQLite` · `MCP`
