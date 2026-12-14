# Claims Financial Intelligence Platform

**Organisation:** Cabinetworks Group
**Role:** Data Analyst
**Period:** May 2025 – Present
**Stack:** SQL · SQL Server · SAP · Python · Pandas · Power BI · Tableau · ETL · Data Modeling · Data Validation · Data Reconciliation · Predictive Modeling · UAT

---

## Case Study Snapshot

**Outcome headline:** One validated claims dataset ended the reconciliation cycle — reporting accuracy and decision speed up 40%.

**Business question:** Why do finance and risk never agree on claims numbers, and how do we get one trusted dataset for quarterly reviews?

**Recommendation (adopted):** Stop reporting from separate SQL Server and SAP extracts. Publish one validated platform dataset — with tie-outs shown — and run quarterly reviews from its Tableau views.

**Impact — before / after:**

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Reporting accuracy & decision speed (index) | 100 | 140 | **+40%** |
| Manual data-preparation effort (index) | 100 | 70 | **−30%** |
| Early delinquency-risk detection (index) | 100 | 115 | **+15%** |
| Portfolio risk-adjusted returns (index) | 100 | 110 | **+10%** |

## Executive Summary

The Claims Financial Intelligence Platform replaced a fragmented, extract-based reporting process with a single validated dataset for claims and reimbursement reporting. Claims data lived in SQL Server, financial data in SAP, and every reporting cycle began with analysts reconciling conflicting extracts by hand. The platform unifies both sources through automated Python/SQL ETL, applies validation and reconciliation rules before data is published, and serves finance and risk teams from Tableau views built for the questions they actually ask in quarterly reviews — reimbursement cycles, expense ratios, denial costs, and claims aging.

**Headline outcomes:** reporting accuracy and decision-making speed improved **40%**, manual data-preparation effort fell **30%**, early delinquency-risk detection improved **15%**, and portfolio risk-adjusted returns improved **10%** through root-cause analysis run on platform data.

---

## Business Context

Cabinetworks Group's finance and risk teams depend on claims and reimbursement data to run quarterly finance reviews, monitor expense performance, and manage portfolio risk. Before this platform:

- The same claim could appear with different values in SQL Server and SAP extracts.
- Every review cycle started with manual reconciliation — analyst time spent proving the numbers instead of using them.
- Denial costs and claims aging — two of the most decision-relevant views — were assembled ad hoc, so figures were hard to reproduce from one quarter to the next.
- There was no early-warning view on delinquency risk; risk signals surfaced only when they became problems.

## Objectives

1. Create **one validated dataset** for claims and reimbursement reporting, sourced from SQL Server and SAP.
2. **Automate** the extract-transform-load cycle so data preparation stops consuming analyst time.
3. Give finance and risk teams **self-serve Tableau views** for reimbursement cycles, expense ratios, denial costs, and claims aging.
4. Add a **predictive layer** for early delinquency-risk detection.
5. Deliver under governance: **UAT sign-off and a Requirement Traceability Matrix (RTM)** for every reporting requirement.

## Stakeholders

- **Finance team** — quarterly reviews, expense-ratio reporting
- **Risk & credit teams** — delinquency monitoring, portfolio performance
- **Business stakeholders** — consumers of the quarterly review pack

## Data Sources

| Source | Content | Role in platform |
|--------|---------|------------------|
| SQL Server | Claims and reimbursement records | Primary transactional source |
| SAP | Member and financial data | Financial system of record |
| Operational extracts | Supporting reference data | Reconciled into the platform dataset |

## End-to-End Workflow

1. **Source profiling** — mapped overlapping claims/reimbursement fields across SQL Server and SAP; identified where and why figures diverged (timing, status definitions, duplicate records).
2. **ETL build** — Python (Pandas) and SQL pipelines extract from both systems, apply cleansing rules (type standardization, deduplication, status normalization), and load one centralized dataset.
3. **Validation & reconciliation layer** — complex SQL checks tie platform totals back to each source system; discrepancies are flagged before publication, not discovered in meetings.
4. **Data modeling** — the published dataset is structured around the reporting grain finance and risk agreed on, so measures are defined once and reused.
5. **Reporting layer** — Tableau views for reimbursement cycles, expense ratios, denial costs, and claims aging, refreshed from the platform dataset.
6. **Predictive component** — models on historical financial data flag early delinquency risk (full documentation: [Project 3](03-predictive-scoring-anomaly-detection.md)).
7. **Governance** — UAT with finance/risk users and an RTM tracing every requirement to its delivered output.

## Technical Deep-Dive

- **SQL:** multi-table joins across claims and financial tables; CTEs to stage reconciliation logic in readable steps; aggregations for cycle, ratio, and aging measures; window functions for period-over-period comparisons.
- **Python (Pandas):** repeatable cleansing and transformation steps that were previously manual spreadsheet work; the same code runs every cycle, so preparation is identical each time.
- **Validation design:** record counts, control totals, and cross-system tie-outs run as part of the load — a failed check stops publication instead of shipping a wrong number.
- **Tableau:** parameterized views for the quarterly review pack; denial-cost and claims-aging views designed first because stakeholders used them most.

## Deliverables

- Centralized, validated claims & reimbursement dataset (SQL Server + SAP)
- Automated Python/SQL ETL pipelines (−30% manual preparation effort)
- Tableau quarterly-review views: reimbursement cycles, expense ratios, denial costs, claims aging
- Reconciliation and validation check suite
- Predictive delinquency-risk scoring feed (with risk & credit teams)
- UAT documentation and Requirement Traceability Matrix

## Challenges & How They Were Solved

| Challenge | Solution |
|-----------|----------|
| Same figures differed between SQL Server and SAP extracts | Source profiling to find the divergence causes, then explicit reconciliation rules in the load |
| Analysts re-did preparation manually every cycle | Coded the preparation in Python/SQL — identical, repeatable, automated |
| Stakeholders distrusted new numbers vs. their old extracts | Control totals and tie-outs published with the data; UAT sign-off before go-live |
| Requirements drift during the build | RTM kept every requirement traced to a delivered, tested output |

## Key Findings

1. **The problem was fragmentation, not analysis.** Once both systems fed one validated dataset, the recurring cross-team reconciliation disputes disappeared — the analysis itself had never been the bottleneck.
2. **Denial costs and claims aging carried the decisions.** Of all the views built, these two drove the quarterly review conversation, so they became the flagship views and got the most design attention.
3. **Portfolio variance had concentrated causes.** Root-cause analysis on platform data showed a small set of recurring drivers behind portfolio-performance variances — focusing follow-up on those drivers contributed to a **10% improvement in risk-adjusted returns**.
4. **Validation is a feature, not overhead.** Publishing tie-out results with the data is what converted skeptical stakeholders; trust followed the checks, not the charts.

## Results & Business Impact

| Metric | Result |
|--------|--------|
| Reporting accuracy & decision-making speed | **+40%** |
| Manual data-preparation effort | **−30%** |
| Early delinquency-risk detection | **+15%** |
| Portfolio risk-adjusted returns | **+10%** |
| Quarterly finance reviews | Run from the platform's Tableau views, from a single source |

## What This Project Demonstrates

- End-to-end ownership: source profiling → ETL → validation → modeling → BI delivery → governance
- Cross-system data integration (SQL Server + SAP) with reconciliation discipline
- Stakeholder-facing BI design driven by actual decision workflows
- Applied predictive modeling in a business process, not as a side experiment
- Delivery governance (UAT, RTM) expected in regulated, finance-adjacent environments

## Tech Stack

| Area | Technologies |
|------|--------------|
| Databases | SQL Server, SAP |
| Languages | SQL, Python |
| Libraries | Pandas |
| BI / Visualization | Tableau, Power BI |
| Process | ETL, Data Modeling, Validation, UAT/RTM |

## Key KPIs

| KPI | Result |
|-----|--------|
| Reporting accuracy & decision speed | +40% |
| Manual data-preparation effort | −30% |
| Early delinquency-risk detection | +15% |
| Portfolio risk-adjusted returns | +10% |

## Project Structure

```
claims-financial-intelligence-platform/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p1_pipeline.png)

![chart](images/p1_impact.png)

## How to Review This Project

This is a production-work case study. Company data is confidential and is not published here; the repo documents the problem, method, and measured results. To review the work, read the case study above and the charts in `images/`.

## Limitations

Internal data and code are not public; findings are reported as measured in the project and cannot be independently reproduced from this repo.
