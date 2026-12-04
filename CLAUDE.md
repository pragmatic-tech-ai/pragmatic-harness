# pragmatic-harness: rules for agent sessions

GitHub: `pragmatic-tech-ai/pragmatic-harness` (renamed from local-llm-harness on 2026-12-04; local folders keep the
old name). Work is tracked in `docs/backlog/` — read its README first; one item per session.

## Layout

- `backend/` — Rust: worker (`:8777`), supervisor control plane (`:8778`), agent runtime (`:8779`), providers
  (Pragmatic local, OpenRouter). Dependencies vendored in `backend/vendor` (regenerate with `cargo vendor vendor`).
- `app/` — Electron + mural TypeScript app (rail: Sessions, Agents, Models).
- `docs/` — `roadmap.md`, `specs/`, `plans/`, `records/<plan>/`, `backlog/`.

## Builds and tests

- **Rust never builds or tests on this machine.** Use `scripts/hive-test.sh [--features F] [-- <cargo test args>]`
  from the repo root (bash). One filter per run; finish every session that used it with
  `scripts/hive-test.sh --restore`. The only local cargo use allowed is `cargo vendor vendor` (fetch) and
  `rustfmt --edition 2021 <files>` (formatting only).
- App: `cd app && npx vitest run <files>`, `npm test`, `npm run typecheck:web`, `npm run typecheck:node`,
  `npm run build`. No `npm install`.
- New or changed `.mu` views are checked in the real window before the owner sees them: Playwright `_electron`
  (`D:/architecture-agent/Plexus/node_modules/playwright`), electron from `app/node_modules/electron`,
  `ELECTRON_RUN_AS_NODE` stripped, screenshots to `D:\tmp\<item>\`, and the screenshot is looked at. A mural
  ItemsControl of plain strings renders nothing — list items need a row VM plus a DataTemplate. When a part is shown
  or hidden, raise visibility-true properties before its texts and visibility-false ones after (mural stale-text
  bug, see B003).

## Deploy to the hive (owner go required)

Merge to main and push only on the owner's explicit go. Then on `ssh pragmatic-hive`:
`cd C:\llm-harness\local-llm-harness; git pull --ff-only`, `powershell -File C:\llm-harness\harness-build\stop-sup.ps1`,
`cmd /c C:\llm-harness\harness-build\build-both.cmd` (expect `CANDLE_EXIT=0 LLAMA_EXIT=0 SUP_EXIT=0`),
`schtasks /Run /TN harness-supervisor`; log `C:\llm-harness\harness-build\supervisor.out`. The runtime is
`ws://192.168.1.101:8779`.

## Style

- Rust: snake_case, rustfmt, every error or user-visible string and reused wire key a named const, helpers are
  associated functions (no new free functions).
- TypeScript: OOP only (no module-level functions or variables), Allman braces, no semicolons, PascalCase public
  members and interfaces, wire fields keep snake_case, literals as `private static readonly` PascalCase consts,
  view models extend `Observable`, `.mu` labels stay inline.

## Standing rules

- Commits: `git -c user.name="Eugene Napryaglo" -c user.email="napryaglo@users.noreply.github.com" commit`, message
  ending with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Never use another email.
- Never push without the owner's explicit go. A question from the owner is not a go.
- Fix every review finding, Minors included; no deferrals. Discoveries are fixed in the item or filed as new items.
- Records, specs and plans live in this repo; `D:\tmp` is scratch only. Never `git add .superpowers/`.
- The OpenRouter API key lives only in `C:\llm-harness\agent-data\repositories.toml` on the hive. It must never
  reach the app, an RPC result, the trace, a session file, a log, git, or a message to the owner.
- Never read, print or modify `C:\Users\visor\.npmrc`.
