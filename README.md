# Backend Automation, Payment Reconciliation & Verification Tooling

I build standalone Python 3.11+ backend utilities, n8n workflows, payment reconciliation engines, webhook test harnesses, and read-only on-chain verifiers. Every repository below runs on the Python standard library only, ships with offline unit tests, and checks every commit in read-only GitHub Actions CI (`permissions: contents: read`).

## Pinned Projects

| Project | What It Does | CI Status | Quick Local Run |
| :--- | :--- | :--- | :--- |
| [n8n-lead-booking-pipeline](https://github.com/morrrison1953-a11y/n8n-lead-booking-pipeline) | 10-node n8n v1 missed-call and web-form intake flow with local DAG and secret validator | [![CI](https://github.com/morrrison1953-a11y/n8n-lead-booking-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/morrrison1953-a11y/n8n-lead-booking-pipeline/actions/workflows/ci.yml) | `python validator.py` |
| [base-usdc-reconciliation-engine](https://github.com/morrrison1953-a11y/base-usdc-reconciliation-engine) | Deterministic Base (`chain_id=8453`) USDC invoice reconciliation with `Decimal` math and replay protection | [![CI](https://github.com/morrrison1953-a11y/base-usdc-reconciliation-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/morrrison1953-a11y/base-usdc-reconciliation-engine/actions/workflows/ci.yml) | `python reconcile.py` |
| [webhook-idempotency-harness](https://github.com/morrrison1953-a11y/webhook-idempotency-harness) | HMAC-SHA256 webhook verifier with 300s replay window, HTTP 409 conflict guard, and monotonic states | [![CI](https://github.com/morrrison1953-a11y/webhook-idempotency-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/morrrison1953-a11y/webhook-idempotency-harness/actions/workflows/ci.yml) | `python processor.py --demo` |
| [deterministic-cvrp-metaheuristic](https://github.com/morrrison1953-a11y/deterministic-cvrp-metaheuristic) | Pure Python CVRP solver (Clarke-Wright, Prins Split DP, VND, LNS) with exact `Decimal` route check | [![CI](https://github.com/morrrison1953-a11y/deterministic-cvrp-metaheuristic/actions/workflows/ci.yml/badge.svg)](https://github.com/morrrison1953-a11y/deterministic-cvrp-metaheuristic/actions/workflows/ci.yml) | `python solver.py --seconds 1.0 --workers 1` |
| [solana-escrow-bounty-scanner](https://github.com/morrrison1953-a11y/solana-escrow-bounty-scanner) | Public read-only Solana SPL vault balance verifier and anti-trap bounty filter | [![CI](https://github.com/morrrison1953-a11y/solana-escrow-bounty-scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/morrrison1953-a11y/solana-escrow-bounty-scanner/actions/workflows/ci.yml) | `python scanner.py --sample` |

## Sample Output (No Download Needed)

Real deterministic outputs from running the bundled offline checks locally:

### 1. n8n Workflow DAG & Lead Normalization (`n8n-lead-booking-pipeline`)

```json
{
  "workflow": {
    "valid": true,
    "node_count": 10,
    "edge_count": 10,
    "execution_order": "v1"
  },
  "sample_count": 3,
  "normalized_channels": ["missed_call", "web_form", "web_form"]
}
```

### 2. Base USDC Invoice Reconciliation (`base-usdc-reconciliation-engine`)

```json
{
  "total_events": 12,
  "applied_confirmed": 6,
  "recorded_pending": 1,
  "ignored_failed": 1,
  "deduplicated_replays": 1,
  "rejected_mismatch": 2,
  "unmatched": 1
}
```

### 3. Webhook Replay & Conflict Guard (`webhook-idempotency-harness`)

```json
{
  "events_processed": 4,
  "final_payment_state": "SETTLED",
  "outcomes": [
    {"http": 200, "status": "applied_new", "event_id": "evt-demo-1", "duplicate_replay": false},
    {"http": 200, "status": "applied_new", "event_id": "evt-demo-1", "duplicate_replay": true},
    {"http": 200, "status": "ignored_out_of_order", "event_id": "evt-demo-2", "current_state": "SETTLED"},
    {"http": 409, "status": "idempotency_payload_conflict", "event_id": "evt-demo-3", "idempotency_key": "idem-demo-1"}
  ]
}
```

### 4. Exact CVRP Route Verification (`deterministic-cvrp-metaheuristic`)

```json
{
  "verification": {
    "valid": true,
    "length_python_round": 493.25,
    "length_decimal_half_up": 493.25,
    "rounding_exact_match": true,
    "baseline_length": 595.84,
    "improvement_pct": 17.22,
    "num_routes": 6,
    "max_load": 49,
    "capacity": 50
  }
}
```

### 5. Solana SPL Escrow Anti-Trap Filter (`solana-escrow-bounty-scanner`)

```json
{
  "mode": "offline_sample",
  "accepted": [
    {"task_id": "SAMPLE-FUNDED-01", "reward_usd": 100.0, "token": "USDC", "reason_code": "OK_ESCROW_LOCKED"}
  ],
  "rejected": [
    {"task_id": "SAMPLE-EMPTY-REPO-02", "reason_code": "EMPTY_REPO_NO_ESCROW"},
    {"task_id": "SAMPLE-PAID-ENTRY-03", "reason_code": "PAID_ENTRY_REJECTED"},
    {"task_id": "SAMPLE-KYC-TRAP-04", "reason_code": "KYC_OR_ANTIFRAUD"}
  ]
}
```

## Verification Standards

- **Zero third-party runtime dependencies:** Python 3.11+ standard library only (`Decimal`, `hmac`, `hashlib`, `unittest`).
- **Read-only cloud CI:** Each project includes `.github/workflows/ci.yml` scoped strictly to `permissions: contents: read` with `persist-credentials: false` and zero repository secrets.
- **Reproducible checks:** Every repo passes `python -B -X utf8 -W error -m unittest discover -s tests -v` offline.
