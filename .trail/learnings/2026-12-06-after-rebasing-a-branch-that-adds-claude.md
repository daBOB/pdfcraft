---
title: "After rebasing a branch that adds crates, check the lockfile against the new workspace version"
author: Claude
date: 2026-12-06
branch: main
cost: { minutes: 9, tokens: 195112 }
id: l-1d783b7a
scope: repo
status: active
src: agent
touches:
  - Cargo.lock
  - ATTRIBUTION.md
  - Cargo.toml
---

## Decided
- When rebasing our PR branches onto main, the generated attribution list is resolved by taking main's side and regenerating it in every commit that adds a fixture, never by hand. A trailing "regenerate" commit then becomes empty and drops out.
- For a branch that adds workspace crates, the lockfile fix after a rebase goes into the branch's existing lockfile commit, not a new commit.

## Tried and ruled out
- Trusting a clean git merge of the lockfile. It merged without conflict and was still wrong: the entries for the new crates kept the old workspace version.

## Watch out
- Workspace crates take the workspace version, and that version is written into the lockfile. When main bumps the version, entries for crates that exist only on the branch go stale and locked builds fail, with no git conflict to warn you.
- On the preview-handler branch only the top commit has a consistent lockfile; the commits below it still carry older versions.
- Right after a push to these fork PRs only the review bot's check was listed, so the Windows code was checked locally by compiling for the Windows target. It was not executed.

In the code:
- Test: `cargo metadata --locked --format-version 1`. Refresh minimally: `cargo metadata --format-version 1` (changed only the two version lines in `Cargo.lock`).
- Attribution: `git checkout --ours ATTRIBUTION.md` then `cargo xtask assets --write`, per conflicting commit.
- Windows compile check: `cargo clippy --target x86_64-pc-windows-gnu -p pdfcraft-thumbnails -p pdfcraft-preview --all-targets -- -D warnings`
- Crates: `crates/thumbnails`, `crates/preview`; workspace deps in `Cargo.toml`.
