# correction-detector-benchmark

Regex, small fine-tuned model or LLM, measured on a correction-detection task: see `README.md`. Private data never enters this public repository (`.gitignore`, `tests/test_repo_privacy.py`).

PR history in `docs/history/pulls/` (GitHub pull requests imported on 2026-12-30).

<!-- trunk:begin -->
## trunk workflow

This repository is a **trunk** repository: no pull requests, no `@codex review`, no push to `main` by hand. A finished change goes through the local gate (`trunk gate ci`, `trunk gate codescene`, a review, a change record in `docs/changes/`) and lands with `trunk land`; anything that needs a go from Nathan is pushed as `hold/<slug>` only. Read `~/Workspace/SXN-Labs/trunk/docs/AGENTS.md` (or run `trunk help agents`) for the full sequence, the `--json` contract and the exit codes; `docs/progress/` is generated, never edit it.
<!-- trunk:end -->
