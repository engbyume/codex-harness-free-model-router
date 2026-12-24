# Security Rules - Codex Harness Free Model Router

**Stack:** Local Python package + shell runtime probes + skill definition. Also see [../SECURITY.md](../SECURITY.md).

## Rules
- Keep presets empty by default; never hardcode API keys, proxy URLs, or personal tokens in `src/`, `examples/`, or `runtime/`.
- Pass endpoint URLs and CLI arguments safely without `shell=True` injection in Python or unquoted expansion in `runtime/*.sh`.
- Reject non-HTTPS remote endpoints by default (allow `http://` only for explicit loopback `127.0.0.1` / `localhost`).
- Run `secret_scan.py` and `pytest` before pushing changes.

## Verification
- Run `bash ~/.agents/workspace/scripts/trust-pyramid-verify.sh .` before claiming work done.
- Keep secrets out of git history; rotate immediately if ever exposed.
