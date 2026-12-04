# `capacity` — 5-Minute Live Demo Walkthrough (`0` Cloud Credentials)

Turnkey offline CLI + HTML scorecard script for live team walkthroughs. Runs completely offline from deterministic fixtures with zero GCP credentials, zero live daemons, and `< 2s` CLI startup.

---

## Pre-Flight (30 Seconds Before Sharing Screen)

From the repository root (if `.venv` is already synced, add `--offline --no-config` or `--no-sync` in air-gapped environments):

```bash
uv run capacity demo --html-out /tmp/capacity_scorecard.html
```

Verify `/tmp/capacity_scorecard.html` opens cleanly in your browser (static snapshot: controls are intentionally read-only; use `capacity serve --port 8080` only if you want live interactive sliders).

---

## Minute 0:00–0:45 — Cold CLI Run & Executive Scorecard

Run the single offline showcase command live in the terminal (completes in `< 2s`):

```bash
uv run capacity demo --html-out /tmp/capacity_scorecard.html
```

Walk through the 6-line CLI receipt:

```text
=== Capacity v0.6.1 — End-to-End Executive Showcase Scorecard ===
1. FinOps for AI KPIs:    CPVO=$0.1750/outcome | CPWT_1M=$5.6193 | TER=7.4% | CSR=68.4% | ECUR_168h=57.0%
2. Folder RHPT Pooling:   Siloed=15 GSUs -> Pooled=9 GSUs (Saved=6 GSUs / $12,000/mo)
3. Batch 0.5x Trap Saved: $11,250.00/mo (Lifts PT utilization 24% -> 67.1%)
4. Disaggregated P/D:     8 Prefill + 11 Decode Replicas (vs 24 Monolithic, saves 5 replica[s])
5. Multi-Gateway Audit:   LiteLLM (48 Prisma engines, cooldown=5s, status=tune_required) + Envoy CEL + GKE epp
6. HTML Scorecard Saved:  /tmp/capacity_scorecard.html
```

**Core point:** One stateless compiler turns trace files into right-sized commitments, burst-isolating gateway manifests, `$0` night backfill schedules, and FOCUS 1.2 chargeback ledgers.

---

## Minute 0:45–3:00 — 4-Tab HTML Scorecard Tour

Switch to `/tmp/capacity_scorecard.html` and click across the four tabs:

| Tab | What to Highlight |
| :--- | :--- |
| **1. Dual-Mode Sizing & Holt Forecast** | Active-hours duty cycle (`23.8%` business week vs. `24x7` `P50 = 0` trap), `+24h` daily-peak Holt projection, and disaggregated `8` Prefill + `11` Decode replicas saving `5` replicas vs. `24` monolithic. |
| **2. Micro-Burst & Prefix-Cache Physics** | Why calm `60s` charts still fire `429` storms on `1s`/`10s` Provisioned Throughput (`PT`) buckets (`+5%` burst credit, `1x/0.1x/4x` `<=200K` vs. `2x/0.2x/7.5x` `>200K`), plus Block-0 contamination and `thought_signature` preservation (`0.77%` collapse vs. `89.9%` healthy multi-turn affinity). |
| **3. Multi-Gateway (`LiteLLM` / `Envoy` / `K8s epp`)** | Side-by-side compiled manifests: `LiteLLM` weighted Redis callback + PgBouncer Prisma check (`48` engines -> `tune_required`), `Envoy AI Gateway` two-phase `256`-token floor + post-SSE `CEL` deduction, `GKE epp` prefix/KV pod scorer, and the 8 canonical `X-Vertex-AI-LLM-*` header policies. |
| **4. FOCUS 1.2 FinOps, EDF Scheduler & 5 KPIs** | Shared Folder `RHPT` pooling (`15 -> 9` GSUs, `-$12,000/mo`), 3-Tier `EDF` overnight residual backfill replacing `+0.5x` Batch double-pay (`$11,250/mo` saved, lifting `ECUR_168h` `24% -> 67.1%`), and Two-Pool chargeback separating *Active Consumed* from *Unallocated Idle*. |

**Optional multi-tenant hub view** (with fail-closed `--strict-public-check` redaction gate using [`examples/scenarios/multi_tenant_enterprise.json`](../examples/scenarios/multi_tenant_enterprise.json)):

```bash
uv run capacity demo --scenario-file examples/scenarios/multi_tenant_enterprise.json --strict-public-check --html-out /tmp/enterprise_scorecard.html
```

---

## Minute 3:00–4:15 — Pick-One CLI Deep-Dive (Optional)

Run whichever subcommand matches the audience (all verified offline in [`README.md`](../README.md)):

- **Sub-second `1s` vs. `60s` illusion check:**
  ```bash
  uv run capacity optimize --demo --model gemini-3.8-flash --sixty-sec-tpm 150000 --peak-1s-tps 4750
  ```
- **Compile all 3 gateway configs (`LiteLLM`, `Envoy CEL`, `GKE epp`):**
  ```bash
  uv run capacity gateway --target all --model gemini-3.8-flash --gsus 20 --rps 650
  ```
- **3-Tier `EDF` residual schedule + FOCUS 1.2 two-pool chargeback:**
  ```bash
  uv run capacity schedule --demo --model gemini-3.8-flash --gsus 20
  uv run capacity chargeback --model gemini-3.8-flash --gsus 10 --tenant-file examples/chargeback_tenants.json --waterfill-tpm 300000
  ```

---

## Minute 4:15–5:00 — Empirical Proof & Interactive Q&A

Cite the committed open-loop Level 3 benchmark receipts in [`benchmarks/results/l3_receipt.json`](../benchmarks/results/l3_receipt.json) (`receipt_sha256: 453569d1555b...` across `10,000` Azure LLM trace arrivals and `1,500` live HTTP/1.1 SSE streams):

| Metric | Measured Result | Baseline Comparison |
| :--- | :---: | :--- |
| **7-day total cost** | **`-43.03%`** (`$11,072.47`) | vs. `$19,436.47` static active-`P99` (`L0`), within `3.34%` of `$10,714.23` `L2` oracle |
| **Tier-0 unhandled `429` rate** | **`0.00%`** | vs. `64.64%` naive 24x7 average |
| **Burndown accounting drift** | **`0.00%`** | vs. `40.31%` unweighted 60s default and `51.31%` stateless round-robin |
| **Peer `PT` starvations** | **`0`** | vs. `61` (unweighted 60s) and `144` (stateless round-robin); `26.84%` vs. `0.25%` cache hit |

Replay the receipt check live if requested:

```bash
uv run python -m benchmarks.run_l3_benchmark --offline
```

For live slider recalculation during Q&A (`http://localhost:8080`):

```bash
uv run capacity serve --port 8080
```
