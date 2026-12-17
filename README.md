# QALQON Offline AI Anti-Phishing Model (`FUSION-5.1`)

Standalone runtime model bundle for **QALQON** (`uz.qalqon.security`).

- **Bundle version:** `FUSION-5.1` (`5.1.0`)
- **Architecture:** `fusion5_1_compact_int8` (distilled FUSION-4 compact base + PaaS Specialist v3 + Regular-tier UZ Residual Adapter + batch-invariant binary-u8 body probe + `Fusion51Policy`)
- **Model file:** `ai_model/fusion5_1_compact_int8.ort` (ONNX Runtime `1.20.0` format, INT8 quantized)
- **Model SHA-256:** `f74a9b5d39a3a0772aaff7b36572189ae017e8b53b6f7ed8ab4a59b97079be20`
- **Total bundle size:** `13,204,138` bytes (~12.59 MB across 13 files)
- **Operation:** 100% offline on-device domain classification with swift on-demand RAM offload/reload

## Bundle Contents (`ai_model/`)

| File | Size (bytes) | Purpose |
|---|---:|---|
| `fusion5_1_compact_int8.ort` | 11,249,128 | INT8 ONNX Runtime FUSION-5.1 phishing classifier |
| `markov_tables.bin` | 1,640,416 | Memory-mapped `QMK1` 2/3/4-gram Markov score tables |
| `token_priors.json.gz` | 145,494 | Compressed lexical token prior log-odds table |
| `psl_rules.json.gz` | 47,235 | Compressed Mozilla Public Suffix List rules (ICANN + PRIVATE) |
| `brands.json` | 42,376 | Brand & impersonation/lure lexicon profiles |
| `uzbekistan_brands_v5_1.yaml` | 24,286 | Uzbekistan brand protection profiles for `Fusion51Policy` |
| `infra_taxonomy_v5_1.json` | 19,672 | FUSION-5.1 CDN, PaaS risk-tier, and mobile redirector taxonomy (`sync_v5_paas_gate`) |
| `suffix_priors.json.gz` | 15,166 | Compressed suffix prior table |
| `infra_taxonomy.json` | 13,859 | Base infrastructure taxonomy for 22 infra features |
| `thresholds.json` | 3,669 | Calibrated thresholds (`minimal`, `balance`, `strict`), PaaS allow floors, and v5.1 metadata |
| `onelink_allowlist_v5_1.json` | 1,707 | Verified official `*.onelink.me` exact-host allowlist |
| `metadata.json` | 1,056 | Bundle version, expected SHA-256, file sizes, and input widths |
| `local_blocklist.json.gz` | 74 | Exact-host local blocklist |

## Benchmark Highlights (`balance` mode, ORT `1.20.0`)

- **Clean PaaS FPR (`GOLD_TEST`, n=151 VT-clean PaaS):** `8.61%` false BLOCK (`0.8524` within-suffix ROC-AUC vs 854 PaaS phish; down from `60.93%` false BLOCK / `0.7880` AUC in FUSION-4 Compact).
- **Main Test (`test_main`, n=48,980 benign / 27,212 phish):** `0.23%` hard BLOCK FPR, `78.06%` BLOCK + WARN recall.
- **Confirmed UZ Holdout (n=28):** `82.14%` BLOCK recall.
- **Batch-256 vs Single-1 Drift:** `2.384e-07` max absolute difference; CPU inference latency `p50 = 1.28 ms` / `p95 = 2.03 ms` (`0.505 ms/domain` at batch-256).

## Using with `QALQON-app`

To assemble a local build of `QALQON-app`:

1. Copy the `ai_model/` directory from this repository into:
   ```text
   app/src/main/assets/ai_model/
   ```
2. Ensure runtime inference syncs `infra_features[:, 1]` from `infra_taxonomy_v5_1.json` (`sync_v5_paas_gate = true`) and evaluates scores using `thresholds.json`, `onelink_allowlist_v5_1.json`, and `uzbekistan_brands_v5_1.yaml`.
3. Build the Android app locally in your `QALQON-app` workspace.

## Third-Party Dataset & Specification Attributions

The FUSION-5.1 runtime tables and training pipeline incorporate or derive from the following datasets and specifications (which remain subject to their respective licenses and terms):

- **PhiUSIIL Phishing URL Dataset** — Arvind Prasad & Shalini Chandra, UCI Machine Learning Repository (**CC BY 4.0**). Only normalized domain hostnames were used during training.
- **Phishing.Database ACTIVE** — Mitchell Krog, Nissar Chababy, and Phishing.Database Contributors (<https://github.com/Phishing-Database/Phishing.Database>), **MIT License**.
- **Majestic Million** — Majestic-12 Ltd (<https://downloads.majestic.com/majestic_million.csv>), **CC BY 3.0**.
- **Chrome UX Report (CrUX) Top Origins** — Google LLC via `zakird/crux-top-lists`, **CC BY 4.0**.
- **CERT Polska Warning List** — NASK / CSIRT NASK (<https://hole.cert.pl/domains/v2/domains.json>), used under the CERT Polska Data Usage Policy.
- **PhishDestroy Primary (`destroylist`)** — curated primary feed, **CC0-1.0 / MIT License**.
- **third-party-web** — Patrick Hulce (<https://github.com/patrickhulce/third-party-web>), **MIT License**.
- **Wikidata P856 Official Websites (Uzbekistan Q265)** — **CC0-1.0**.
- **anudeepND/whitelist** — anudeepND (<https://github.com/anudeepND/whitelist>), **MIT License**.
- **v2fly/domain-list-community** — v2fly Contributors (<https://github.com/v2fly/domain-list-community>), **MIT License**.
- **Mozilla Public Suffix List** (`psl_rules.json.gz`) — Mozilla Foundation & Public Suffix List Contributors, **Mozilla Public License 2.0 (MPL-2.0)**.
