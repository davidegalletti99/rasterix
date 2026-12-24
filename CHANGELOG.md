# Changelog

## [0.2.0] - 2026-12-24

This release adds a second input format: rasterix can now generate codecs straight from the
[asterix-specs](https://zoranbosnjak.github.io/asterix-specs/) JSON definitions, alongside the
XML format. The XML schema was changed to match it, and several wire-format bugs are fixed.
It contains **breaking changes**; see *Migrating from 0.1.x* below.

| crate | version |
|---|---|
| `rasterix` | 0.1.3 → 0.2.0 |
| `rasterix-codegen` | 0.1.2 → 0.2.0 |
| `rasterix-core` | 0.1.1 → 0.2.0 |

### Highlights

#### asterix-specs JSON frontend
Pass an unmodified asterix-specs `definition.json` to the builder the same way you pass an XML
file. The `.json` extension selects the frontend, and `builder::build_json_str` takes JSON from a
string. CAT048 edition 1.32 builds and round-trips end to end.
If a definition uses something rasterix doesn't support yet, the build stops with an error that
names the item. Unsupported for now: `case`-dependent items, BDS registers, `rfs`, multiple UAPs
and expansion files.

#### XML schema changes, to match asterix-specs
- **`<uap>` block**: FRNs now come from the item's position in a `<uap>` list (`<entry item="..."/>`,
  `<spare/>` for unassigned slots) instead of an `frn` attribute on each `<item>`.
- **Signed fields**: `type="signed"` (two's complement) generates `i8`..`i64`, sign-extended on decode.
- **ASCII strings**: `type="ascii"` for plain 8-bit characters. `type="icao"` is the new name for
  ICAO 6-bit strings (`string` still works as a legacy alias).
- **Opaque explicit items**: an `<explicit/>` with no `bytes` attribute and no elements becomes
  `{ data: Vec<u8> }`, for RE/SP fields.
- **FX-terminated repetitives**: `counter="fx"`.
- **Unassigned compound slots**: an empty `<spare/>` inside `<compound>`.
- **Named compound sub-items**: every compound sub-item needs an `id`, and the id names the
  generated code (`id="SRL"` in item 130 → `Item130Srl`, field `srl`).

### Fixes
- Extended items: the FX bit that ends the item is now consumed on decode.
- Repetitive counters are measured in bits, not bytes.
- Item ids are now `u16` instead of `u8`.
- Numeric elements wider than 64 bits are rejected with an error.
- Spaces in ICAO strings are encoded as code 32.

### Breaking changes / migrating from 0.1.x
- **Builder API**: `Builder` / `RustBuilder` are replaced by free functions.
  ```rust
  // before
  use rasterix_codegen::builder::{Builder, RustBuilder};
  RustBuilder::new().build_file("cat048.xml", &out_dir)?;
  // after
  use rasterix_codegen::builder;
  builder::build_file("cat048.xml", &out_dir)?;
  ```
- **Parse module**: `parse::parser::parse_category` → `parse::parse_category`.
- **XML definitions**:
  - Remove `frn="..."` from every `<item>` and add a `<uap>` block after the last item.
  - Add an `id` to every compound sub-item.
- **Generated names**: enum types are now named after the struct that owns them, and compound
  sub-item structs after their `id`. Code that refers to generated type names may need updating.
- **`rasterix-core`**: `MemoryBuffer` has been removed. Use `std::io::Cursor<Vec<u8>>` instead.

### Other
- Criterion benchmarks for encode/decode and codegen throughput (`cargo bench -p rasterix`).
- The codegen pipeline now generates code straight from a shared IR. This is what lets more
  frontends plug in.
- Dropped the `syn` dependency and added `serde_json`.

[0.2.0]: https://github.com/davidegalletti99/rasterix/compare/v0.1.3...v0.2.0
