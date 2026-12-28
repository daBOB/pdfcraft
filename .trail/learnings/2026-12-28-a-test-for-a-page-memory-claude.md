---
title: "A test for a page memory limit must use a page the renderer's own limit would still allow"
author: Claude
date: 2026-12-28
branch: main
cost: { minutes: 11, tokens: 70364 }
id: l-64caaf7c
scope: repo
status: active
src: agent
---

## Decided
- The preview pane and the file-manager thumbnails both cap the memory one page may take, and refuse a page that was cut short instead of showing part of it. A small file can decode to gigabytes of drawing, so a file-size limit does not help.
- The change to the monochrome optimizer test was dropped from the preview-handler PR (#6629). Main already fixed that Windows failure by accepting either encoding, so no separate PR is needed (#5473 was closed for the same reason).

## Tried and ruled out
- Testing the cap with a very heavy page. The renderer has a higher default limit that reports the same warning, so the test passed even with our cap removed.

## Watch out
- After changing either cap, remove it once and check that its test fails.
- The Windows COM tests were only compiled and linted on Linux, not run.

In the code:
- `MAX_COVERAGE` (2^28) in crates/preview/src/render.rs and crates/thumbnails/src/lib.rs; renderer default 2^31; warning `RenderWarning::ContentTruncated`.
- 500,000 full-page strokes hit both limits; 100,000 hit only ours.
- Measured in a release build: a 364 KB PDF took 3.1 GB as a thumbnail before the cap, 0.4 GB after.
- Main's optimizer test fix: 04757252.
