# Mapping

`mapping.yaml` is the single source of truth for what each component does in control terms. The control map in [`docs/control-map`](../docs/control-map/README.md) and the coverage badges are generated from it.

## Files

| File | Purpose | Status |
|---|---|---|
| `mapping.yaml` | One entry per component or procedure | Example entry only |
| `cis-ig1.yaml` | The 56 CIS v8.1 IG1 safeguards (ID and title) | TRACKER P0-07 |
| `schema.json` | Validates `mapping.yaml` in CI | TRACKER P0-08 |

## Fields

| Field | Meaning |
|---|---|
| `id` | Stable identifier, e.g. `t0-action1-patching` |
| `tier` | 0, 1 or 2 |
| `component` | Tool or procedure name |
| `profiles` | Which of A, B, C it applies to |
| `cis` | CIS v8.1 safeguard IDs |
| `nist_csf` | NIST CSF 2.0 subcategory IDs |
| `ndpa_gaid` | Section references in the official NDPA 2023 or GAID 2025 text |
| `data_location` | Where the tool stores data (needed for cross-border transfer records) |
| `verify` | How to prove it is working |
| `status` | `core`, `optional`, `partner` |
| `reviewed` | Date the entry was last reviewed |
