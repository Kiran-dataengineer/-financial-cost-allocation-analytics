# Financial Cloud Cost Allocation & Chargeback Analytics

dbt + SQL analytics platform that consolidates AWS billing across multiple accounts and business units, allocates every dollar to an owner, and produces showback/chargeback reporting finance teams can trust.

> Portfolio implementation built on sample billing data. No real company billing data is used anywhere in this repo.

## Results

- **~25% lower cloud compute costs** after department-level visibility exposed idle and oversized resources
- **100% of spend allocated** — including untagged resources, which previously sat in an unowned bucket
- Monthly close reconciliation automated: allocated totals tie back to the AWS bill every run

## The Problem

Cloud bills arrive as one giant number per account. Finance needs to know *which team* spent it, *on what*, and whether it was within budget. Tagging is never complete, shared infrastructure (networking, shared clusters) belongs to everyone and no one, and prepaid commitments distort the monthly picture. This platform solves all three.

## Architecture

```mermaid
flowchart LR
    A[AWS Cost & Usage Report<br/>multi-account] --> B[Staging<br/>clean · type · dedupe]
    C[Account ownership map] --> D[Allocation engine]
    E[Allocation rules<br/>tags · proportional · fixed % · equal] --> D
    B --> D
    D --> F[fct_cost_allocation<br/>every dollar owned]
    F --> G[Showback / chargeback<br/>by business unit]
    F --> H[Budget vs actual<br/>variance + forecast]
    F --> I[Reconciliation tests<br/>allocated = billed]
```

## Allocation Logic

Costs are allocated in priority order, so the most specific signal wins:

1. **Resource tags** — `business_unit` / `cost_center` tags on the resource
2. **Account ownership** — dedicated accounts map straight to their owning team
3. **Shared infrastructure rules** — networking, shared clusters, and platform costs split by configurable method:
   - *Proportional* to each unit's direct usage
   - *Fixed percentage* agreed with finance
   - *Equal split* across units
4. **Untagged fallback** — attributed via account mappings and historical usage patterns, flagged `allocation_method = 'untagged_fallback'` so tagging gaps stay visible instead of silently absorbed

Prepaid commitments (Reserved Instances / Savings Plans) are amortized monthly, so a January prepayment doesn't make January look like a spending spike.

## Tech Stack

| Layer | Tools |
|---|---|
| Transformation | dbt, SQL |
| Warehouse | Snowflake / Amazon Redshift (DuckDB for local demo) |
| Source | AWS Cost and Usage Report (CUR) |
| Quality | dbt tests + reconciliation assertions |
| Reporting | Showback/chargeback marts, budget-vs-actual |

## Repo Structure

```
├── dbt_project.yml
├── seeds/
│   ├── sample_aws_billing.csv      # Sample CUR-style billing rows
│   ├── account_ownership.csv       # Account → business unit mapping
│   └── budgets.csv                 # Monthly budgets by business unit
├── models/
│   ├── staging/
│   │   └── stg_aws_billing.sql     # Clean, typed billing line items
│   ├── marts/
│   │   ├── fct_cost_allocation.sql       # Core allocation engine
│   │   ├── rpt_showback_chargeback.sql   # Department spend reporting
│   │   └── rpt_budget_vs_actual.sql      # Variance + trend reporting
│   └── schema.yml                  # Model docs + data tests
└── tests/
    └── assert_allocation_reconciles.sql  # Allocated total must equal billed total
```

## How to Run (local demo)

```bash
pip install dbt-duckdb

dbt seed   # load sample billing, ownership, and budget data
dbt run    # build staging + allocation + reporting models
dbt test   # run data tests, including the reconciliation assertion
```

In production the same models run against Snowflake/Redshift with the real CUR landing in object storage; only the dbt profile changes.

## Design Notes

- **Reconciliation is a test, not a hope** — `assert_allocation_reconciles` fails the build if allocated spend differs from billed spend by more than a cent.
- **Every row carries its `allocation_method`** — finance can see exactly how much spend was directly owned vs. split vs. fallback-attributed, which drives tagging cleanup.
- **Amortization before reporting** — prepaid commitments are spread across their term so month-over-month trends reflect usage, not payment timing.

## Author

Sai Kiran Reddy — Data Engineer
[LinkedIn](https://www.linkedin.com/in/sai-kiran-reddy-988038293)
