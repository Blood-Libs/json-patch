# `json_patch` — Pure Blood RFC 6902 JSON Patch, RFC 6901 Pointer, RFC 7396 Merge Patch & Diff

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/json-patch/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/json-patch/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/json-patch@v0.1.0 --name json_patch`
> **Docs & Benchmarks:** [blood-libs.github.io/json-patch/](https://blood-libs.github.io/json-patch/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.183 ms | 1.855 ms | **Blood 1.57× faster** |
| WASM32 `Oz` gz | 59.8 KiB | 55.1 KiB | +8% |
| Native ELF / RSS | 300.1 KiB / 2700 KiB | 450.5 KiB / 3388 KiB | -33% ELF |
| LLVM Tests | 50/50 passed (1.75s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room pure **Blood `v0.0.26`** implementation of **RFC 6902 JSON Patch**, **RFC 6901 JSON Pointer**, **RFC 7396 JSON Merge Patch**, and **structural JSON Diff** with full semantic parity against [`idubrov/json-patch`](https://github.com/idubrov/json-patch) (`json-patch 6.0.0`, `MIT/Apache-2.0`).

## Capabilities & Scope

- **RFC 6901 JSON Pointer (`pointer.blood`):**
  - Strict pointer validation (`""` or `'/'`-prefixed; rejects bare tokens and invalid `~` escapes such as `~` at EOF or `~2`).
  - Zero-allocation `PointerTokens` iterator and on-the-fly escaped segment comparator (`cmp_decoded_token`, `eq_decoded_token`) handling `~0` -> `~` and `~1` -> `/` in strict left-to-right order (`~01` -> `~1`, never `/`).
  - Strict array index parsing (`"0"`, `[1-9][0-9]*` with `u64` overflow rejection, and `"-"` append token; rejects leading zeros `"00"`/`"01"`, signs `"+0"`/`"-1"`, and empty indices).
  - Token-boundary-aware `starts_with` and `is_proper_prefix_of` (`"/a/b"` starts with `"/a"`, while `"/ab"` does not).
  - `PointerBuf.resolve` (zero-allocation read borrow) and `PointerBuf.resolve_mut` (in-place mutable visitor with zero subtree cloning).
- **RFC 6902 JSON Patch (`patch.blood`):**
  - Full support for `add`, `remove`, `replace`, `move`, `copy`, and `test`.
  - Transactional atomic `patch(mut doc, p)`: records exact inverse undo entries (including `"-"` appends, array shifts, root replacements, and child-to-parent moves) and rolls back all earlier mutations on any error.
  - High-throughput `patch_unsafe(mut doc, p)` skipping undo recording when rollback is unnecessary.
  - Exact RFC 6902 `test` deep equality (`JsonValue.json_eq`), handling mathematical numeric equality across integer and floating-point representations (`1 == 1.0`, `0 == -0.0`, exact `u64`/`i64` vs `f64` boundary checks) with zero heap allocations.
  - Complete RFC 6902 JSON array parser (`Patch.parse` / `Patch.parse_bytes` / `Patch.from_json_value`) and canonical serializer (`Patch.to_json_string` / `Patch.write_json_into`), ignoring unrecognized operation members per RFC 6902 Section 4.
- **RFC 7396 JSON Merge Patch (`merge.blood`):**
  - Exact recursive `merge(mut doc, patch_val)`: replaces non-object targets, deletes `null` keys, recursively merges nested objects, and strips nested `null` keys even in newly introduced sub-objects.
- **Structural JSON Diff (`diff.blood`):**
  - Deterministic `diff(left, right) -> Patch` matching `json-patch 6.0.0` operation-for-operation, reusing a single `std.bytes.Bytes` path buffer so identical subtrees allocate zero heap memory.
- **Self-Contained JSON Value & RFC 8259 Codec (`value.blood`, `json_codec.blood`):**
  - Exact 3-variant `JsonNumber` (`Uint(u64)`, `Int(i64)`, `Float(f64)`).
  - Hybrid `JsonObject` preserving deterministic ascending UTF-8 key order (matching `serde_json`'s `BTreeMap`): compact flat sorted `Vec<JsonEntry>` for objects up to 64 keys (1 allocation, cache-friendly binary search, zero-alloc escaped-token search of any length) automatically promoting to `std.BTreeMap<str, JsonValue>` above 64 keys for guaranteed `O(log N)` scaling.
  - Strict RFC 8259 parser (UTF-16 surrogate pair decoding, lone-surrogate rejection, no leading zeros or trailing commas, `MAX_JSON_DEPTH = 128` anti-DoS guard) and canonical compact serializer with `zmij`-compatible float formatting.
- **Verified & Fuzz-Hardened (`rfc_tests.blood`, `patch_diff_tests.blood`, `budget_property_tests.blood`):**
  - All RFC 6901 Section 5 examples, all 16 RFC 6902 Appendix A test vectors (`A.1`–`A.16`), all 15 RFC 7396 Appendix A test vectors (`A.1`–`A.15`), upstream `json-patch 6.0.0` unit tests, 4 `@budget(max_heap_allocs: 0)` zero-allocation proofs, and `std.Tape` property + zero-trap fuzz suites.

## Installation

Add `json_patch` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "json_patch", git: "https://github.com/Blood-Libs/json-patch", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### RFC 6902 Atomic Patch

```blood
let doc: json_patch.JsonValue = json_patch.parse_json(
    "[{\"name\":\"Andrew\"},{\"name\":\"Maxim\"}]"
)?
let p: json_patch.Patch = json_patch.Patch.parse("""
[
    {"op": "test", "path": "/0/name", "value": "Andrew"},
    {"op": "add", "path": "/0/happy", "value": true}
]
""")?

json_patch.patch(mut doc, p)?
// doc == [{"happy":true,"name":"Andrew"},{"name":"Maxim"}]
```

### RFC 7396 Merge Patch

```blood
let doc: json_patch.JsonValue = json_patch.parse_json(
    "{\"title\":\"Goodbye!\",\"author\":{\"givenName\":\"John\",\"familyName\":\"Doe\"}}"
)?
let mp: json_patch.JsonValue = json_patch.parse_json(
    "{\"title\":\"Hello!\",\"author\":{\"familyName\":null}}"
)?

json_patch.merge(mut doc, mp)
// doc == {"author":{"givenName":"John"},"title":"Hello!"}
```

### Structural Diff & Round-Trip Apply

```blood
let left: json_patch.JsonValue = json_patch.parse_json("{\"a\":1,\"b\":[10,20]}")?
let right: json_patch.JsonValue = json_patch.parse_json("{\"a\":2,\"b\":[10],\"c\":true}")?

let p: json_patch.Patch = json_patch.diff(left, right)
let out: json_patch.JsonValue = left.clone()
json_patch.patch(mut out, p)?
assert out == right
```

### Zero-Allocation RFC 6901 Pointer Resolution & In-Place Mutation

```blood
let doc: json_patch.JsonValue = json_patch.parse_json("{\"a/b\":{\"m~n\":[10,20]}}")?
let ptr: json_patch.PointerBuf = json_patch.PointerBuf.parse("/a~1b/m~0n/1")?

// Zero heap allocations (`@budget(max_heap_allocs: 0)`):
let .Some(v) = ptr.resolve(doc) else { return }
assert v.as_u64() == .Some(20u64)

// Mutate in place without cloning ancestors or subtrees:
let _ = ptr.resolve_mut(mut doc) { mut slot => slot = json_patch.JsonValue.from_u64(99u64) }
```

## Parity & Coverage vs Upstream `json-patch 6.0.0`

| Capability | Upstream `json-patch 6.0.0` | `json_patch` `v0.1.0` |
|---|---|---|
| RFC 6901 Pointer validation, `~0`/`~1` escapes, array indices | Yes (`jsonptr 0.8.2`) | Yes (`PointerBuf`, `PointerTokens`, `parse_array_index`) |
| RFC 6901 `resolve` / `resolve_mut` | Yes (`Value::pointer` / `pointer_mut`) | Yes (`PointerBuf.resolve` zero-alloc + `resolve_mut` callback) |
| RFC 6902 `add`, `remove`, `replace`, `move`, `copy`, `test` | Yes | Yes (full A.1–A.16 parity) |
| Atomic `patch` with inverse undo-stack rollback | Yes | Yes |
| Non-transactional hot-path `patch_unsafe` | Yes | Yes |
| RFC 6902 `test` cross-type numeric equality (`1 == 1.0`, `0 == -0.0`) | Yes | Yes (exact `u64`/`i64`/`f64` boundary parity) |
| RFC 7396 JSON Merge Patch (`merge`) | Yes | Yes (full A.1–A.15 parity) |
| Structural JSON Diff (`diff`) | Yes | Yes (exact operation-for-operation parity) |
| JSON Patch serialization / deserialization | Yes (`serde_json`) | Yes (`Patch.parse` / `Patch.to_json_string` / `to_json_value`) |
| Zero-alloc pointer scan, lookup & `test` (`@budget(max_heap_allocs: 0)`) | Partial (allocates `Cow::Owned` on escaped lookup) | Yes (proven `@budget(max_heap_allocs: 0)`) |
| Optional OpenAPI / JSON Schema derives (`schemars`, `utoipa`) | Optional Cargo features | Not included (core zero-dep library) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Yes (`caps: []`, `0 unsafe`) |

## Known Limitations

- **Schema derive integrations (`schemars` / `utoipa`):** Rust-ecosystem JSON Schema / OpenAPI derive crates are outside the scope of this zero-dependency pure Blood core.
- **Large-object long escaped token lookup:** On `JsonObject`s that have promoted past 64 keys into `std.BTreeMap<str, JsonValue>`, resolving a pointer segment that contains `~0`/`~1` escapes AND exceeds Blood's 23-byte inline string length allocates one decoded key string for B-tree lookup; unescaped tokens of any length, escaped tokens <= 23 bytes, and all lookups on `<= 64`-key objects perform zero heap allocations.
- **Arbitrary-precision numbers:** Like default `serde_json` (without `arbitrary_precision`), JSON numbers use exact 64-bit `Uint(u64)` / `Int(i64)` / finite IEEE-754 `Float(f64)`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `json-patch` 6.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`13619724068612278080`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 324-json-patch Benchmark Workload (RFC 6902 Patch + Atomic Rollback + RFC 7396 Merge + Structural Diff)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.183 ms/call | 1.855 ms/call | **Blood 1.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2700 KiB | 3388 KiB | -20% |
| **Native ELF binary** (stripped release) | 300.1 KiB | 450.5 KiB | -33% |
| **Release build time** (cold) | 2.9s | 12.1s | 4.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.745 ms/call | 2.345 ms/call | **Blood 1.34× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 182.9 KiB / **72.5 KiB** | 194.4 KiB / 75.1 KiB | -3% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 128.4 KiB / **59.8 KiB** | 132.2 KiB / 55.1 KiB | +8% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=50 executed=50 passed=50 failed=0 skipped=0 refused=0` (1.75s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.57× faster natively** (`1.183 ms` vs `1.855 ms`) and **Blood is 1.34× faster in WASM32** (+8% `Oz` gz), with `0 unsafe`, `caps: []`, -33% native ELF, and -20% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
