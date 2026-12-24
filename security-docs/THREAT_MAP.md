# Threat Map - Codex Harness Free Model Router

| Attack Surface | Where It Lives | Mitigation |
| --- | --- | --- |
| Command injection in probe scripts | `runtime/test_availability.sh`, `fmr-test` | Quote shell variables, validate endpoint format, avoid `eval`. |
| Accidental secret leak in examples | `examples/`, `config` files | Keep presets empty; run `secret_scan.py` in CI/pre-commit. |
| Data exfiltration to training-enabled free models | Third-party free model routes | Warn users and block confirmed prompt-retaining endpoints. |
| SSRF via untrusted endpoint input | Local panel probe URL | Restrict schemes and document local-only trust boundary. |

## Penetration Testing / Verification
- Scope dynamic testing (e.g., Strix / `securitymaxxing`) only to owner-authorized local or staging environments before real users onboard.
