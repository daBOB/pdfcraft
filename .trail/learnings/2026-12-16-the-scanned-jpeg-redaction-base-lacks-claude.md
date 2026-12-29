---
title: "The scanned-JPEG redaction base lacks the colour-transform refusal, and redaction is already under the engine's panic guard"
author: Claude
date: 2026-12-16
branch: main
cost: { minutes: 7, tokens: 163524 }
id: l-f316d78b
scope: repo
status: active
src: agent
touches:
  - crates/redact/src/image.rs
  - crates/engine/src/session/editing.rs
  - crates/engine/src/edit/run.rs
---

## Decided
- The lossless grey/RGB JPEG redaction (PR #2287) is the base a maintainer chose. The CMYK/JPEG 2000 work (PR #6205) is reviewed and rebased on top of it, and it carries the refusals #2287 lacks.

## Watch out
- #2287 ignores `/DecodeParms` (and `/DP`). With `/ColorTransform 0`, the renderer draws a YCbCr JPEG's samples unconverted, but the `image` crate always converts them to RGB. The cleared copy then changes the colour of every unmarked pixel: confirmed by rendering one unmarked pixel before and after, [102,104,198] became [200,60,59]. Without `/DecodeParms` the colours matched exactly. Nothing under the mark leaks; it is a colour error on the rest of the image. When rebasing #6205 onto #2287's final form, keep #6205's refusal (an image with its own `/ColorTransform` is removed whole).
- `pdfcraft_redact::apply` IS under the engine's panic guard on native: `run_checked_edit` wraps every edit in `guard` (since #5699, 2026-11-11). #6205's description says otherwise; that sentence is stale. A decoder's own `catch_unwind` still earns its place: one bad image is removed instead of the whole apply refused. On wasm, panics abort, so the `cfg!(panic = "abort")` gate is still what protects that build.
- The person reviewing from the daBOB account has no merge or push rights on storytold/pdfcraft; a maintainer merges.

In the code:
- #2287: `filters()` and `jpeg_samples()` in crates/redact/src/image.rs; #6205's refusal at crates/redact/src/image.rs:170 on its branch.
- Renderer: craft-libs 9888a585 vendor/hayro-syntax/src/filter/dct.rs:33-48 (`COLOR_TRANSFORM` picks the output colour space).
- Guard: crates/engine/src/session/editing.rs:102 `run_checked_edit`; call site crates/engine/src/edit/run.rs:1223.
- Repro: a 16×16 RGB JPEG (200,60,60), `/DecodeParms << /ColorTransform 0 >>`, a mark at [125,125,175,175] on a 300×300 page, compare `PageRenderer` rgba at (47,47) before and after `apply`.
