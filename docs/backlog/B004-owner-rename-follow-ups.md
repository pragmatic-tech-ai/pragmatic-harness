# B004 Owner decision: rename folders and app identity to pragmatic-harness?

- Status: blocked
- Kind: owner
- Session model: opus
- Depends on: none
- Spec: none
- Plan: none
- Branch: none
- Records: none

## Goal

The GitHub repo was renamed to `pragmatic-tech-ai/pragmatic-harness` on 2026-12-04 and both clones' remotes point at
it. Still under the old name; the owner decides which to rename:

- folders: `D:\local-llm-harness` (dev) and `C:\llm-harness\local-llm-harness` (hive; `scripts/hive-test.sh`
  `CLONE_WIN`/`CLONE_FWD`/`CARGO_TARGET_DIR`, the `harness-build` scripts and the `harness-supervisor` scheduled
  task use it);
- app identity: `app/package.json` name `local-llm-harness-app`, `app/src/main/index.ts` AppUserModelId
  `com.local-llm-harness.app` (Windows may treat a new id as a new app);
- `README.md` title (cosmetic; can be done without asking).

## Context

The files above.

## Resume

Ask the owner which. Record the answer; file a chore item (sonnet) for the chosen renames; set this item done.

## Log

- 2026-12-04: filed after the GitHub rename.
