# B001 OpenRouter: Max tokens -1 reserves the model's whole output

- Status: blocked
- Kind: fix
- Session model: sonnet
- Depends on: B002
- Spec: docs/specs/2026-11-24-model-providers-design.md
- Plan: none
- Branch: none
- Records: none

## Goal

With Max tokens `-1` ("unlimited"), an OpenRouter request no longer makes OpenRouter reserve credit for the model's
full output limit. Live finding 2026-11-25: the owner's key got
`402 ... You requested up to 65536 tokens, but can only afford 2666` on a Gemini model. Done = the chosen behaviour
(B002) is implemented with a test, the spec line is updated, the hive is redeployed on the owner's go, and one live
OpenRouter turn with Max tokens -1 succeeds on the owner's key.

## Context

- `backend/src/providers/openrouter/link.rs:159-160`: `max_tokens` is sent only when it is not -1 (`Self::UNSET`).
- Tests at `link.rs:443-452` pin today's omission (`assert!(body.get("max_tokens").is_none())`).
- Spec `docs/specs/2026-11-24-model-providers-design.md:268` ("`max_tokens`, when it is not -1") and the Status line.
- Proposed (pending B002): when -1, send `n_ctx - prompt_tokens` (the space left in the window), where the link
  already knows `n_ctx` and its prompt estimate.

## Resume

Blocked on B002. When B002 is answered: change `link.rs`, replace the omission test with one for the chosen value,
update spec line 268, `scripts/hive-test.sh -- providers::` then `-- --tests`, `--restore`; one Opus review in the
foreground; ask the owner for the go to push and redeploy (CLAUDE.md "Deploy"), then the owner runs one turn.

## Log

- 2026-12-04: filed from the model-providers live proof.
