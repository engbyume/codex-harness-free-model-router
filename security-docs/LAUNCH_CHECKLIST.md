# Pre-Launch Security Checklist - Codex Harness Free Model Router

## Verified Now
- [x] Existing `SECURITY.md` present in repo root.
- [x] `how-it-works/HOW_IT_WORKS.md` and `architecture.mmd` present.

## Required Before External / Production Users
- [ ] Verify all `runtime/*.sh` scripts pass `bash -n` and safe quoting checks.
- [ ] Confirm `tests/` cover malformed URLs and missing-key failure paths.
- [ ] Run `secret_scan.py` after every release tag.
- [ ] Run `trust-pyramid-verify.sh` and confirm all 5 `security-docs/` files are current.
