---
title: "New refusals for JPEG and JPEG 2000 redaction go in the decode helper, not the main clearing function"
author: Claude
date: 2026-12-07
branch: main
cost: { minutes: 11, tokens: 251306 }
id: l-27f80ca8
scope: repo
status: active
src: agent
touches:
  - crates/redact/src/image.rs
  - crates/redact/src/tests.rs
  - crates/redact/README.md
---

## Decided
- A check that makes a JPEG or JPEG 2000 image be removed whole belongs in the helper that decodes those two codecs. It is only reached for them, so it needs no codec test and cannot change how other images are cleared.

## Tried and ruled out
- Putting the check in the main clearing function. It is at the lint's cognitive-complexity limit (32 of 30 with one more branch), and the lint must be fixed, not silenced. An earlier refactor on the same branch was needed for the same reason.

## Watch out
- Run the new test once with the guard removed; an sYCC case needs no new fixture, one byte of the existing colour box is changed at run time.

In the code:
- Helper: `coded_samples`, main function: `decode_and_clear`, both in `crates/redact/src/image.rs`.
- `cargo clippy -p pdfcraft-redact -- -D warnings`
