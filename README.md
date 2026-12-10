# Aarush Vankadari

First-year CS undergrad building local-first, zero-dependency developer tools in Go, C++20, and Node.js, alongside zero-dependency Lean 4 formal proofs in combinatorics and number theory.

[LinkedIn](https://www.linkedin.com/in/aarushvnk/) · [Tracecut Profiler](https://aarushvan.github.io/tracecut/app.html) · [Packline Studio](https://aarushvan.github.io/packline/app.html) · [Drawplate Workbench](https://aarushvan.github.io/drawplate/workbench.html) · [Email](mailto:aarush.mitmpl2026@learner.manipal.edu)

## Featured Projects

| Project | Stack | Highlights | Live / CI |
| :--- | :--- | :--- | :--- |
| [tracecut](https://github.com/aarushvan/tracecut) | Node ESM, Canvas, SVG | Local-first differential flamegraph profiler (Web Worker engine, Callers/Callees sandwich inspector, 2M+ samples/sec across folded stacks, V8 `.cpuprofile`, Chrome Trace JSON) + CI budget CLI | [Overview](https://aarushvan.github.io/tracecut/) · [Studio](https://aarushvan.github.io/tracecut/app.html) · [![CI](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/tracecut/actions/workflows/ci.yml) |
| [packline](https://github.com/aarushvan/packline) | Node ESM, SVG | Exact DP struct layout & 64-byte cache-line optimizer for C, Rust, and Go across `x86_64`, `arm64`, and `wasm32` + local studio & padding budget CLI | [Overview](https://aarushvan.github.io/packline/) · [Studio](https://aarushvan.github.io/packline/app.html) · [![CI](https://github.com/aarushvan/packline/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/packline/actions/workflows/ci.yml) |
| [math-conjectures](https://github.com/aarushvan/math-conjectures) | Lean 4, Python, C/C++ | **15 standalone Lean 4.36.0 modules across 12 tracks** (zero `sorry`, zero Mathlib), Stanley MO #475478 width $\le 3$ & width-4 recurrences, Berlow $\{132, 213\}$ verified through $n=13$, and Phan MO #507835 $n=5$ counterexample | [![Verify](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml/badge.svg)](https://github.com/aarushvan/math-conjectures/actions/workflows/verify.yml) |
| [cleave](https://github.com/aarushvan/cleave) | Go | Structural AST move-aware diff & three-way merge CLI with token hashing and Jaccard/LCS matching (zero external deps) | [![CI](https://github.com/aarushvan/cleave/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/cleave/actions/workflows/ci.yml) |
| [cadastre](https://github.com/aarushvan/cadastre) | Go, MCP | Offline source indexer with lexical/hybrid search, call-graph tracing, and stdio MCP server (stdlib Go) | [![CI](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/cadastre/actions/workflows/ci.yml) |
| [tapeline](https://github.com/aarushvan/tapeline) | Go | Single-binary HTTP record/replay proxy with streaming capture, deterministic YAML cassettes, and schema drift diff | [![CI](https://github.com/aarushvan/tapeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/tapeline/actions/workflows/ci.yml) |
| [slewbox](https://github.com/aarushvan/slewbox) | C++20, AudioWorklet | 48 kHz WAV synthesizer CLI & zero-build Web AudioWorklet synth across 4 engines (saw, granular, fm, sub) | [Synth](https://aarushvan.github.io/slewbox/) · [![CI](https://github.com/aarushvan/slewbox/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aarushvan/slewbox/actions/workflows/ci.yml) |
| [subpass](https://github.com/aarushvan/subpass) | Node, WebGL2, GLSL/WGSL | Local shader studio, SSE hot-reload dev server, static GLSL/WGSL analyzer, and 3-pass FBO profiler | [Studio](https://aarushvan.github.io/subpass/) · [![CI](https://github.com/aarushvan/subpass/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/subpass/actions/workflows/ci.yml) |
| [drawplate](https://github.com/aarushvan/drawplate) | Node ESM, WebGL2, C++20 | Five offline developer tools unified in one browser workbench and zero-dependency Node CLI | [Workbench](https://aarushvan.github.io/drawplate/workbench.html) · [![CI](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml/badge.svg)](https://github.com/aarushvan/drawplate/actions/workflows/ci.yml) |

## Open Source

- **CNCF / Systems (Open PRs):**
  - [fluent/fluent-bit#12883](https://github.com/fluent/fluent-bit/pull/12883), [#12886](https://github.com/fluent/fluent-bit/pull/12886), [#12891](https://github.com/fluent/fluent-bit/pull/12891), [#12898](https://github.com/fluent/fluent-bit/pull/12898), [#12907](https://github.com/fluent/fluent-bit/pull/12907) — C core fixes for JSON double round-tripping, HTTP/2 idle timeout logging, filesystem-backed `in_emitter` buffering, multiline output processor locking, and rejected-chunk `up` slot release
  - [WasmEdge/WasmEdge#5699](https://github.com/WasmEdge/WasmEdge/pull/5699) — C++17 WASI socket option output buffer validation
- **Merged:**
  - [fluent/fluent-bit#12884](https://github.com/fluent/fluent-bit/pull/12884) — C core fix for TLS write timeout bounding
  - [open-goat/pequalnp-proofs#24847](https://github.com/open-goat/pequalnp-proofs/pull/24847) — Lean 4 proof contribution (`L-meta-8468`)

## Stack

`Go` · `C / C++20` · `Lean 4` · `JavaScript / Node.js` · `Python` · `WebGL2 / GLSL` · `Web AudioWorklet` · `SQLite` · `MCP`

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=aarushvan&show_icons=true&hide_rank=true&theme=github_dark&hide_border=true&bg_color=0d1117" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=aarushvan&show_icons=true&hide_rank=true&theme=default&hide_border=true" />
    <img alt="Aarush's GitHub stats" src="https://github-readme-stats.vercel.app/api?username=aarushvan&show_icons=true&hide_rank=true&theme=github_dark&hide_border=true&bg_color=0d1117" height="150" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=aarushvan&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=aarushvan&layout=compact&theme=default&hide_border=true" />
    <img alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aarushvan&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117" height="150" />
  </picture>
</p>
