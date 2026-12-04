# B003 Owner decision: fix the mural stale-text bug in mural itself?

- Status: blocked
- Kind: owner
- Session model: opus
- Depends on: none
- Spec: none
- Plan: none
- Branch: none
- Records: docs/records/2026-11-24-model-providers/

## Goal

The owner decides where the mural bug is fixed. The bug: a bound text changed while its part is collapsed, then set
to the same value once shown, keeps showing the old text (seen as `••••7f2a` on a repository with no key). The app
works around it (HiddenTextRule: raise visibility-true properties before texts, visibility-false after).

- **A:** fix it in mural (separate repo and package release, then bump the app's mural dependency and drop nothing —
  the rule stays harmless).
- **B:** keep the workaround only.

## Context

- Repro: `docs/records/2026-11-24-model-providers/task-7-report.md`, section "mural follow-up".
- Workaround: `app/src/renderer/src/RepositoryEditorViewModel.ts` (HiddenTextRule comment), also used by
  TemplateEditor, Session, InstrumentPanel and Chat view models.

## Resume

Ask the owner A or B. If A, file a new item (kind phase, opus) naming the mural repo and the repro; this repo only
gets the dependency bump afterwards. Set this item done.

## Log

- 2026-12-04: filed.
