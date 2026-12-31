# Open issues

## Pillow 13.0.0 has no fix for GHSA-rr9w-vmjp-9cg9, and the benchmark does not reach it (checked 2026-12-31, re-check 2027-01-31)

Dependabot alert 5 (https://github.com/sxnlabs/correction-detector-benchmark/security/dependabot/5): Pillow <= 13.0.0, no patched version. The flaw is in `ImageMath` integer divide and modulo: `INT32_MIN / -1` or `% -1` on a mode `I` image crashes the process (hardware divide exception).

Not reached here:
- Pillow comes in only through matplotlib (`uv.lock`); no file of the repo imports `PIL`.
- `src/cdbench/report.py` uses matplotlib to write two PNG charts (`savefig`) from computed numbers; no image is read from outside.
- Neither matplotlib nor transformers calls `ImageMath` (GitHub code search on both repos, 2026-12-31: 0 results).

On 2027-01-31, or as soon as Pillow ships a fixed version: bump it (`uv lock --upgrade-package pillow`) and remove this entry.
