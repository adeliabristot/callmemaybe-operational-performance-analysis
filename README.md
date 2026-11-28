# CallMeMaybe — Operational Performance Analysis

**TripleTen Data Analytics Capstone | Adélia Bristot**

## Business objective
Design an evidence-based screening framework for a virtual telephony provider to identify operational issues and prioritize supervisory investigations without treating statistical alerts as definitive measures of employee performance.

## Data and methodology
- 53,902 raw call records and 732 client records; 49,002 call records after exact deduplication, representing 806,709 calls between August 2 and November 28, 2019.
- Data quality audit, weighted KPIs, operator-level aggregation and exploratory visualization.
- Mann–Whitney U, Spearman correlation and a within-date permutation test (2,000 permutations); Bonferroni correction and sensitivity analyses.
- Eligibility-aware percentile thresholds for missed calls, waiting time and outbound activity; five scenarios and Jaccard stability analysis.

## Key findings
| Metric | Result |
|---|---:|
| Identified operators | 1,092 |
| Overall missed inbound rate | 52.73% |
| Missed inbound calls without an operator ID | 99.11% |
| Missed rate for identified operators | 0.99% |
| Mean answered inbound waiting time | 13.03 seconds |
| Operators with at least one alert | 230 |
| Operators with multiple alerts | 26 |
| Multiple alerts across all five scenarios | 10 |
| Operators without evaluable indicators | 442 |

| Hypothesis | Result | Interpretation |
|---|---:|---|
| Inbound volume and missed rate | p = 0.239344 | No robust evidence at the main threshold |
| Waiting time and missed rate | rho = 0.214568; p = 0.001058 | Weak positive association |
| Daily outbound activity | p = 0.000500 | Heterogeneity under the permutation model |

All three decisions remain unchanged after Bonferroni correction.

## Recommendations
1. Investigate call routing, abandonment and event logging before attributing missed calls to staff.
2. Prioritize contextual review of operators with stable multiple alerts.
3. Monitor waiting times and missed rates together, with denominators and identification coverage.
4. Establish benchmarks by actual role, schedule and operational conditions.
5. Improve data traceability and continuously monitor validated KPIs.

## Limitations
Aggregated records, unidentified operators and missing role/schedule information limit individual attribution. Percentile-based alerts are exploratory, not formal performance standards; statistical associations do not establish causality. Exact duplicates may include legitimate aggregated records.

## Repository structure
- `callmemaybe_analysis.ipynb` — executed, condensed English adaptation of the capstone, with charts and aggregate results.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes local datasets and temporary files.

## Reproduce locally
Install dependencies with `python -m pip install -r requirements.txt`. Obtain the original course datasets through authorized access and place them in `data/` as `telecom_dataset_us.csv` and `telecom_clients_us.csv` (rename the downloaded files if necessary). Run `jupyter notebook` from the repository directory and execute the notebook. Datasets are not distributed here. Saved outputs are available without the source CSVs.

## Original project deliverables
The original course notebook also references an interactive dashboard and a CAR executive report. They are not included in this public adaptation; their publication permissions and current accessibility have not been verified.
