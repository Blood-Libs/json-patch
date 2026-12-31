# NOTICE

`json_patch` (`Blood-Libs/json-patch`) is an independent, clean-room pure Blood
implementation of RFC 6902 JSON Patch, RFC 6901 JSON Pointer, RFC 7396 JSON Merge
Patch, and structural JSON Diff.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `idubrov/json-patch` (`json-patch` `6.0.0`, crates.io)
  - **Repository:** <https://github.com/idubrov/json-patch>
  - **Crate Version Studied:** `json-patch 6.0.0` (VCS commit `a07122dbf1bc09e789d839b1a87027128ebd989f`)
  - **Original Authors / Copyright:** Copyright (c) 2017 Ivan Dubrov (`<dubrov.ivan@gmail.com>`) and `json-patch` contributors
  - **Original License:** Dual-licensed under MIT / Apache-2.0 (`MIT/Apache-2.0`)
- **IETF Specifications Implemented:**
  - **RFC 6901** — JavaScript Object Notation (JSON) Pointer
  - **RFC 6902** — JavaScript Object Notation (JSON) Patch (including Appendix A.1–A.16 test vectors)
  - **RFC 7396** — JSON Merge Patch (including Section 3 and Appendix A.1–A.15 test vectors)
  - **RFC 8259** — The JavaScript Object Notation (JSON) Data Interchange Format

## Semantics Implemented

- **RFC 6901 JSON Pointer (`pointer.blood`):** Strict syntax validation (`""` or `'/'`-prefixed with `~0`/`~1` escape validation), zero-allocation `PointerTokens` iterator and on-the-fly escaped token comparison (`cmp_decoded_token` / `eq_decoded_token`), strict array index parsing (`"0"`, `[1-9][0-9]*`, `"-"`), token-boundary-aware `starts_with` / `is_proper_prefix_of`, and owned `PointerBuf` builder (`parse`, `from_tokens`, `push_back`, `push_back_index`, `pop_back`, `resolve`, `resolve_mut`).
- **JSON Data Model & RFC 8259 Codec (`value.blood`, `json_codec.blood`):** Self-contained `JsonValue` with exact 3-variant `JsonNumber` (`Uint(u64)`, `Int(i64)`, `Float(f64)`), deterministic sorted `JsonObject` (compact sorted `Vec<JsonEntry>` up to 64 keys promoting automatically to `std.BTreeMap<str, JsonValue>` for O(log N) operations at scale), single-pass RFC 8259 parser with strict UTF-16 surrogate validation and depth guard (`MAX_JSON_DEPTH = 128`), canonical sorted-key serializer with `zmij`-compatible float formatting, zero-allocation pointer lookup (`resolve`), and zero-allocation RFC 6902 deep value equality (`JsonValue.json_eq`).
- **RFC 6902 JSON Patch (`patch.blood`):** `Patch`, `PatchOperation` (`Add`, `Remove`, `Replace`, `Move`, `Copy`, `Test`), JSON parsing and serialization, transactional atomic `patch` with exact inverse undo-stack rollback on any operation failure, and direct hot-path `patch_unsafe`.
- **RFC 7396 JSON Merge Patch (`merge.blood`):** Exact recursive `merge` algorithm including nested `null` deletion and object promotion.
- **Structural JSON Diff (`diff.blood`):** Minimal RFC 6902 `diff` producing deterministic patches matching `json-patch 6.0.0`, using a single reusable `std.bytes.Bytes` path buffer with zero heap allocations across unchanged subtrees.

This repository contains no source code copied verbatim from any upstream crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
