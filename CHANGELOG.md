# Changelog

All notable changes to `json_patch` (`Blood-Libs/json-patch`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **RFC 6901 JSON Pointer (`pointer.blood`):** `PointerBuf`, `PointerTokens`, `TokenSpan`, `ArrayIndex`, strict validation (`validate_pointer_bytes`, `is_valid_pointer`), strict array index parsing (`parse_array_index`), zero-allocation on-the-fly escaped-segment comparison (`cmp_decoded_token`, `eq_decoded_token`), token-boundary-aware `starts_with` / `is_proper_prefix_of`, and escape/unescape utilities (`encode_token`, `decode_token`).
- **Self-Contained JSON Model & RFC 8259 Codec (`value.blood`, `json_codec.blood`):** `JsonValue`, `JsonNumber` (`Uint(u64)`, `Int(i64)`, `Float(f64)`), deterministic ascending-order `JsonObject` (compact sorted `Vec<JsonEntry>` up to 64 keys promoting automatically to `std.BTreeMap<str, JsonValue>`), zero-allocation `PointerBuf.resolve` / `resolve_pointer` / `JsonValue.pointer`, in-place `PointerBuf.resolve_mut` / `JsonValue.pointer_mut`, zero-allocation RFC 6902 deep value equality (`JsonValue.json_eq`), strict RFC 8259 parser (`parse_json`, `parse_json_bytes`, `MAX_JSON_DEPTH = 128`, strict lone-surrogate rejection), and canonical sorted-key serializer (`write_json_into`, `to_json_string`).
- **RFC 6902 JSON Patch (`patch.blood`):** `Patch`, `PatchOperation` (`Add`, `Remove`, `Replace`, `Move`, `Copy`, `Test`), `PatchError` / `PatchErrorKind`, JSON array parsing & serialization (`Patch.parse`, `Patch.parse_bytes`, `Patch.from_json_value`, `Patch.to_json_value`, `Patch.to_json_string`), transactional atomic `patch` with inverse undo-stack rollback, and hot-path `patch_unsafe`.
- **RFC 7396 JSON Merge Patch (`merge.blood`):** Exact recursive `merge` implementation matching RFC 7396 and `json-patch 6.0.0`.
- **Structural JSON Diff (`diff.blood`):** Deterministic `diff` matching `json-patch 6.0.0` with reusable `std.bytes.Bytes` path buffer traversal.
- **Verification Suite (`rfc_tests.blood`, `patch_diff_tests.blood`, `budget_property_tests.blood`):** All RFC 6901 Section 5 examples, all 16 RFC 6902 Appendix A test vectors (`A.1`–`A.16`), all 15 RFC 7396 Appendix A test vectors (`A.1`–`A.15`), upstream `json-patch 6.0.0` unit tests, atomic rollback & large-object BTreeMap promotion tests, 4 `@budget(max_heap_allocs: 0)` zero-alloc proofs, and `std.Tape` property + zero-trap fuzz suites.
