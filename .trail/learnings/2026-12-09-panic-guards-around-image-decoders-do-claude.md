---
title: "Panic guards around image decoders do nothing in the web build, so JPEG and JPEG 2000 images are removed whole there"
author: Claude
date: 2026-12-09
branch: main
cost: { minutes: 21, tokens: 195464 }
id: l-2381e79a
scope: repo
status: active
src: agent
touches:
  - crates/redact/src/image.rs
---

## Decided
- The web build (wasm32-unknown-unknown) aborts on panic, so `catch_unwind` around third-party decoders (zune-jpeg, hayro-jpeg2000) cannot turn a decoder panic into "refuse". A malformed image would kill the wasm module mid-redaction.
- So the JPEG/JPEG 2000 sample decoders give nothing where panics abort, and redaction removes such images whole there, before charging the image budget (a charge past the allowance would refuse the whole run instead).
- Where the renderer and redaction disagree on how an image draws (JPX `/Decode`, JPX without `/ColorSpace` under a page `/DefaultRGB`-style default, `/ColorTransform` under `/DP`), redaction removes the image whole rather than writing a copy that could draw differently. Changing the renderer belongs in craft-libs, in its own rev-bump PR.

## Tried and ruled out
- Relying on `catch_unwind` on every target: only works where panics unwind.

## Watch out
- Any new decoder used for in-place redaction needs the same `cfg!(panic = "abort")` gate and a bound on work before decoding (hayro-jpeg2000 builds every tile up front; a 16x16 image can declare millions of tiles).

In the code: `crates/filters/src/dct.rs` `decode_dct`, `crates/filters/src/jpx.rs` `decode_jpx` and its tile-count check, `crates/redact/src/image.rs` `coded_samples`. PR #6205 (issue #283).
