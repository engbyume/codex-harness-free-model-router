# How Codex Harness Free Model Router Works

**Project Rating:** 8/10 (Clean local panel + runtime probes + tests; keep presets empty by default)

## 1. How the Product Works
A user-configured local panel and skill for switching a Codex harness between free and paid model routes.

## 2. How the Backend and Data Flow Work
Python package `src/codex_harness_free_model_router` paired with `runtime/fmr-test` and `runtime/test_availability.sh` to probe endpoint availability, plus `skill/` and `skills/` definitions. Includes `tests/` and `examples/`.

## 3. Architecture Diagram
Source diagram file: [architecture.mmd](./architecture.mmd)

```mermaid
flowchart LR
  User["Developer"] --> Panel["Local Panel / Skill"]
  Panel --> Src["src/codex_harness_free_model_router"]
  Src --> Runtime["runtime/test_availability.sh"]
  Runtime --> Routes["Configured Free / Paid Endpoints"]
```

## Maintenance Rule
Update this file and `architecture.mmd` whenever product behavior, routes, schemas, or architecture change. Checked by `trust-pyramid-verify.sh`.
