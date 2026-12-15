# Packline layout

Packline parses C, Rust, and Go declarations into records, then computes each field's offset and each struct's size, alignment, padding, and cache-line crossings ([parser.mjs](https://github.com/aarushvan/packline/blob/main/src/parser.mjs)). Three targets are defined: x86_64 SysV, ARM64 AAPCS, and wasm32 ([layout.mjs](https://github.com/aarushvan/packline/blob/main/src/layout.mjs)).

## Rules by language and target

For C, `long` takes the target's long size, pointer-sized names such as `size_t` and `intptr_t` use the pointer size, fixed-width names take their bit width, and the remaining built-ins come from a fixed size table ([layout.mjs](https://github.com/aarushvan/packline/blob/main/src/layout.mjs)). x86_64 and arm64 have 8-byte pointers and longs. wasm32 has 4-byte pointers and longs.

For Rust, `usize` and `isize` use the pointer size, `char` is 4 bytes, `bool` is 1 byte, and `u8` through `u128` and `f32`/`f64` take their named widths. Only `#[repr(C)]` structs are accepted ([parser.mjs](https://github.com/aarushvan/packline/blob/main/src/parser.mjs)). A pointer is one word, except a pointer to an unsized type such as `str` or `[T]`, which is two words.

For Go, words are always 8 bytes regardless of target ([layout.mjs](https://github.com/aarushvan/packline/blob/main/src/layout.mjs)). A string is two words, a slice is three, and complex types align to half their size. A trailing zero-size field in a non-empty Go struct adds one guard byte before final alignment.

Placement walks fields in order. Each field starts at the next multiple of its alignment, and any gap is recorded as padding ([layout.mjs](https://github.com/aarushvan/packline/blob/main/src/layout.mjs)). Effective field alignment is the field type alignment capped by a pack value and floored by any explicit minimum alignment. Struct alignment is the maximum field alignment, and size is rounded up to that alignment. A field crosses a cache line when its byte range spans a 64-byte boundary, assuming offset zero starts a line. Nested type layouts are memoized, and a recursive by-value type raises an error.

## Dynamic program

`optimize` groups fields by the key `align/size/hot`, where hot is counted only for nonzero-size fields ([optimize.mjs](https://github.com/aarushvan/packline/blob/main/src/optimize.mjs)). Fields in one group are interchangeable for the objective, so a state stores only how many fields remain in each group, the current end offset modulo the period `max(structAlign, 64)`, and a boolean for whether the current cache line already holds hot bytes. The memo key is the remaining counts joined with the residue and the occupied flag.

From a state, the solver tries each group that still has a field. Its transition aligns the residue to the field alignment, adds its size with safe-integer checks, computes how many new cache lines the field touches, and updates residue and occupancy ([optimize.mjs](https://github.com/aarushvan/packline/blob/main/src/optimize.mjs)). Candidate scores are compared lexicographically: total bytes, then hot cache lines touched, then a BigInt `delay` accumulated from hot field positions. Ties fall back to the field's original index. The final order is reconstructed from the memo table and run through `placeFields` again.

The search stops with an error after 150,000 visited states by default ([optimize.mjs](https://github.com/aarushvan/packline/blob/main/src/optimize.mjs)). It rejects structs with more than 256 fields outright.

## Example

I ran `node bin/packline.mjs inspect --preset http-request` and `node bin/packline.mjs optimize --preset http-request --source` ([presets.mjs](https://github.com/aarushvan/packline/blob/main/src/presets.mjs)). The tool reports the original struct as 80 B, alignment 8 B, 15 B padding (18.75%), 2 cache lines, 50.78% payload utilization. The optimized result is 72 B, saving 8 B (10.00%), with order `body, consumed, ready, method, status, scratch, retry, deadline_ns`. Before:

```c
#[repr(C)]
struct HttpRequest {
    ready: bool,
    /* @hot */
    body: *const u8,
    method: u8,
    /* @hot */
    consumed: usize,
    status: u16,
    scratch: [u8; 36],
    retry: bool,
    deadline_ns: u64,
}
```

After:

```c
#[repr(C)]
struct HttpRequest {
    /* @hot */
    body: *const u8,
    /* @hot */
    consumed: usize,
    ready: bool,
    method: u8,
    status: u16,
    scratch: [u8; 36],
    retry: bool,
    deadline_ns: u64,
}
```

The two hot fields move to offset 0 and 8, and the 7-byte gaps before them disappear.

## Limitation

The parser rejects C bit-fields with a syntax error ([parser.mjs](https://github.com/aarushvan/packline/blob/main/src/parser.mjs)). C unions, flexible members, and external type resolution are also outside the supported subset ([README.md](https://github.com/aarushvan/packline/blob/main/README.md)). Reordering also changes offsets, so it can break an established ABI or serialized layout.
