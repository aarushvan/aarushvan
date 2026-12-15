# Tracecut engine

Tracecut parses a profile into one map of stack strings to weights ([parser.mjs](https://github.com/aarushvan/tracecut/blob/main/src/parser.mjs)). Frames in a stack string are escaped and joined with semicolons so names that contain delimiters survive the map key ([stack-key.mjs](https://github.com/aarushvan/tracecut/blob/main/src/stack-key.mjs)). `parseProfile` detects the format from the first non-space character and the JSON shape.

## Parsing

Folded input is read one line at a time. Each line matches a stack and a positive numeric weight, frames are split on `;`, and comments and blank lines are skipped ([parser.mjs](https://github.com/aarushvan/tracecut/blob/main/src/parser.mjs)). Zero or non-finite weights are ignored, and the same stack key accumulates weight in the map.

V8 `.cpuprofile` input builds a node map and a parent map from each node's `children` array. A stack is resolved by walking parents up to the root, dropping synthetic root labels, then reversing the chain ([parser.mjs](https://github.com/aarushvan/tracecut/blob/main/src/parser.mjs)). When `samples` and matching `timeDeltas` exist, each sample is weighted by its delta and reported in microseconds. Otherwise each node's `hitCount` is used and the unit is samples.

Chrome Trace input groups `X`, `B`, and `E` events by `pid:tid`, sorts each list by timestamp, and closes complete spans whose end time has passed ([parser.mjs](https://github.com/aarushvan/tracecut/blob/main/src/parser.mjs)). Self time is a span's duration minus the durations of its children. That self time is added to the stack path at the point the span closes.

## Diffing

`diffProfiles` multiplies every after weight by `beforeTotal / afterTotal` when normalization is on, otherwise by one ([diff.mjs](https://github.com/aarushvan/tracecut/blob/main/src/diff.mjs)). Each unique stack is inserted once into a merged trie. Every node keeps before and after self and total weights. Totals are accumulated along the path from the root. Self weight is added only at the leaf.

One pass finalizes each node, using an explicit stack so very deep profiles do not overflow the call stack. It computes delta self, delta total, before and after shares as percentages of each profile total, and the share delta in percentage points ([diff.mjs](https://github.com/aarushvan/tracecut/blob/main/src/diff.mjs)). The same pass rolls nodes up by symbol name into inclusive and self totals, and sums caller and callee edge weights. Regressions are symbols with positive delta self, sorted descending. Speedups are those with negative delta self, sorted ascending.

## Worker and speed

The module worker runs `computeComparison`. It parses both raw inputs, calls `diffProfiles`, drops `stackRegressions` from the posted result, and returns formats plus the diff ([worker.js](https://github.com/aarushvan/tracecut/blob/main/web/worker.js)). The client creates a module `Worker`, posts the request, and terminates it in `finally` ([compare.js](https://github.com/aarushvan/tracecut/blob/main/web/compare.js)). If worker setup fails, it calls the same function synchronously. Studio aborts the previous comparison when a new one starts ([studio.js](https://github.com/aarushvan/tracecut/blob/main/web/studio.js)).

The speed comes from doing each parse once into a Map keyed by the whole stack string, then merging unique stacks instead of individual samples. V8 and Chrome input resolve stacks through index maps rather than rescanning arrays. The diff visits each trie edge once and builds symbol and edge rankings in separate passes.

These are medians of five runs of `node bench/bench.mjs` on an Apple M5 with Node v24.24.0. Each run parses two profiles of 100,000 samples and computes one diff.

| Format | Parse ms | Diff ms | Total ms | Samples/sec |
| --- | ---: | ---: | ---: | ---: |
| Folded | 98.21 | 4.25 | 102.50 | 1,951,232 |
| V8 .cpuprofile | 86.55 | 0.25 | 86.81 | 2,304,011 |
| Chrome Trace JSON | 102.24 | 0.18 | 102.40 | 1,953,032 |

## Limitation

The SVG exporter skips any frame narrower than 0.75 pixels, so small frames are absent from exported images ([svg-export.mjs](https://github.com/aarushvan/tracecut/blob/main/src/svg-export.mjs)). The canvas view uses a 1.2 pixel cutoff instead ([studio.js](https://github.com/aarushvan/tracecut/blob/main/web/studio.js)).
