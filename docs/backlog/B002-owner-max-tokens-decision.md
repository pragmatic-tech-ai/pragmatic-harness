# B002 Owner decision: Max tokens -1 default for OpenRouter

- Status: blocked
- Kind: owner
- Session model: opus
- Depends on: none
- Spec: docs/specs/2026-11-24-model-providers-design.md
- Plan: none
- Branch: none
- Records: none

## Goal

The owner picks how an OpenRouter request treats Max tokens `-1` (see B001 for the failure):

- **A (recommended):** send the space left in the context window, `n_ctx - prompt_tokens`. Still "unlimited" within
  the window; OpenRouter no longer reserves 65536.
- **B:** a fixed default cap for OpenRouter only (e.g. 4096).
- **C:** keep omitting it; the owner sets Max tokens per session (workaround: 1024).

## Context

B001 and the spec Status line.

## Resume

Ask the owner A, B or C. Record the answer here, set this item done, and unblock B001 (board and file).

## Log

- 2026-12-04: filed; proposal A was put to the owner on 2026-11-25, no answer yet.
