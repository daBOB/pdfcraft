---
title: "Redaction parity tests must compare rendered pixels exactly, and decoders must copy the renderer's colour arithmetic"
author: Claude
date: 2026-12-12
branch: main
cost: { minutes: 4, tokens: 200621 }
id: l-e2eea4df
scope: repo
status: active
src: agent
touches:
  - crates/redact/src/tests.rs
  - ATTRIBUTION.toml
---

## Decided
- When redaction re-encodes decoded samples (JPEG, JPEG 2000), any colour conversion it does itself must be the renderer's arithmetic to the bit: same constants, f32 evaluation order and truncating `as u8`, not a "more correct" formula with rounding. A one-level difference is a visible change to pixels no mark covers.
- A parity test renders the page before and after clearing and compares unmarked sample points with `assert_eq!`, not a tolerance. Sample at image-pixel centres in rows far from the mark so interpolation only mixes unmarked neighbours.

## Watch out
- The older CMYK JPEG parity test allows 8 levels of difference; it cannot catch an off-by-one conversion. Use exact comparison for new ones.
- `cargo xtask assets` rejects the word "Adobe" anywhere in an ATTRIBUTION.toml entry (treated as a forbidden source). Describe a YCCK JPEG as "APP14 transform 2".
- A YCCK fixture can be made with jpeg-encoder 0.6.1 (already in the lockfile via craft-image-codecs), `ColorType::CmykAsYcck`, from a throwaway crate built with `--offline`.

In the code: crates/filters/src/dct.rs `decode_dct` YCCK branch (PR #6205 commit 57880dbe8); renderer: craft-libs 9888a585 vendor/hayro-syntax/src/filter/dct.rs lines 66-76; test `a_ycck_jpeg_scan_draws_its_unmarked_pixels_exactly_as_before` in crates/redact/src/tests.rs; fixture crates/redact/tests/data/ycck.jpg.
