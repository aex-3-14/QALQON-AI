# QALQON Offline AI Anti-Phishing Model (`FUSION-3`)

Standalone runtime model bundle for **QALQON** (`uz.qalqon.security`).

- **Bundle version:** `FUSION-3`
- **Architecture:** `fusion3_infra_residual_oof`
- **Model file:** `ai_model/model_int8.ort` (ONNX Runtime `1.20.0` format, INT8 quantized)
- **Model SHA-256:** `ad3e844ee538a2095d776be39dae1a891746aed927925accf366d79cd8aae3f0`
- **Total bundle size:** `7,702,747` bytes (~7.35 MB across 10 files)
- **Operation:** 100% offline on-device domain classification with swift on-demand RAM offload/reload

## Bundle Contents (`ai_model/`)

| File | Size (bytes) | Purpose |
|---|---:|---|
| `model_int8.ort` | 5,914,160 | INT8 ONNX Runtime FUSION-3 phishing classifier |
| `markov_tables.bin` | 1,541,876 | Memory-mapped `QMK1` 4-gram Markov score tables |
| `token_priors.json.gz` | 126,514 | Compressed lexical token prior log-odds table |
| `psl_rules.json.gz` | 47,235 | Compressed Mozilla Public Suffix List rules (ICANN + PRIVATE) |
| `brands.json` | 42,376 | Brand & impersonation/lure lexicon profiles |
| `infra_taxonomy.json` | 13,859 | Infrastructure/CDN/PaaS taxonomy for 22 infra features |
| `suffix_priors.json.gz` | 13,852 | Compressed suffix prior table |
| `thresholds.json` | 1,880 | Calibrated sensitivity thresholds (`Strict`, `Balanced`, `Minimal`) |
| `metadata.json` | 921 | Bundle version, expected SHA-256, file sizes, and input widths |
| `local_blocklist.json.gz` | 74 | Exact-host local blocklist |

## Using with `QALQON-app`

To assemble a local build of `QALQON-app`:

1. Copy the `ai_model/` directory from this repository into:
   ```text
   app/src/main/assets/ai_model/
   ```
2. Build the Android app locally in your `QALQON-app` workspace.

## Third-Party Dataset & Specification Attributions

The FUSION-3 runtime tables and training pipeline incorporate or derive from the following datasets and specifications (which remain subject to their respective licenses and terms):

- **PhiUSIIL Phishing URL Dataset** — Arvind Prasad & Shalini Chandra, UCI Machine Learning Repository (**CC BY 4.0**). Only normalized domain hostnames were used during training.
- **Phishing.Database ACTIVE** — Mitchell Krog, Nissar Chababy, and Phishing.Database Contributors (<https://github.com/Phishing-Database/Phishing.Database>), **MIT License**.
- **Majestic Million** — Majestic-12 Ltd (<https://downloads.majestic.com/majestic_million.csv>), **CC BY 3.0**.
- **Chrome UX Report (CrUX) Top Origins** — Google LLC via `zakird/crux-top-lists`, **CC BY 4.0**.
- **CERT Polska Warning List** — NASK / CSIRT NASK (<https://hole.cert.pl/domains/v2/domains.json>), used under the CERT Polska Data Usage Policy.
- **anudeepND/whitelist** — anudeepND (<https://github.com/anudeepND/whitelist>), **MIT License**.
- **v2fly/domain-list-community** — v2fly Contributors (<https://github.com/v2fly/domain-list-community>), **MIT License**.
- **Mozilla Public Suffix List** (`psl_rules.json.gz`) — Mozilla Foundation & Public Suffix List Contributors, **Mozilla Public License 2.0 (MPL-2.0)**.
