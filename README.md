# Fraud Transaction Monitoring: Rules vs Machine Learning

A fraud monitoring analysis on 6.36 million mobile money transactions. I explored how fraud behaves, built a simple rule set, validated it on unseen data, compared it with a decision tree, and turned the results into a Power BI monitoring dashboard.

![Fraud Monitoring Dashboard](images/dashboard.png)

## Key results

Full month:

| | Existing rule | My rule set |
|---|---|---|
| Frauds caught | 16 of 8,213 | 2,187 of 8,213 |
| Detection rate | 0.19% | 26.63% |
| Precision | 100% | 57.92% |
| Alerts per day | ~0.5 | ~122 |

On the test half of the month, with the same alert budget (1,698 alerts):

| | Rule set | Decision tree |
|---|---|---|
| Frauds caught | 1,139 | 1,420 |
| Detection rate | 28.05% | 34.98% |
| Precision | 67.08% | 83.63% |

- The existing rule catches almost no fraud. Three simple rules catch ~137x more at a workload a small review team can handle.
- The decision tree catches ~25% more fraud than the rules for the same number of alerts. Its advantage comes from better cut-off points on the same signals, not from new signals.

## Business question

A fraud team cannot review every transaction. The question is: **which transactions should raise an alert, so that the team catches as much fraud as possible without drowning in false alarms?**

Every rule is judged on three numbers:

- **Detection rate:** of all fraud, how much did we catch?
- **Precision:** of all alerts, how many were real fraud?
- **Alerts per day:** how much work does it create for analysts?

## Dataset

[PaySim synthetic financial dataset (Kaggle)](https://www.kaggle.com/datasets/ealaxi/paysim1)

Real bank transaction data is almost never public because of privacy, so I used PaySim, a synthetic dataset built from one month of real mobile money logs. It contains ~6.36 million transactions with fraud labels and simulates account takeover fraud, where money is moved out of a hacked account and then cashed out.

**Columns excluded on purpose:** the four balance columns (`oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`). In the simulation, detected fraud is cancelled, so balances reflect the outcome of the fraud check. Using them would be data leakage. They are also inconsistent across the dataset: 64% of rows send more money than the sender had.

## Approach

| Notebook | What it does |
|---|---|
| `01_data_understanding.ipynb` | Grain, sample rows, data types, missing data, weird values |
| `02_exploration.ipynb` | Fraud by type, amount, hour of day and recipient history |
| `03_rules.ipynb` | Rule building, threshold tests, combined rule set, time-based validation |
| `04_model.ipynb` | Decision tree vs rule set at the same alert budget |
| `05_powerbi_export.ipynb` | Aggregated export for the Power BI dashboard |

## Findings

### 1. Data understanding

- One row = one transaction, 6,362,620 transactions over ~31 days (1 step = 1 hour).
- Almost every sender appears only once (6,353,307 unique senders), so sender history cannot be used. Recipients repeat (2,722,362 unique), so recipient history can.
- Fraud rate is 0.13%, about 60x rarer than the 8.07% default rate in my [credit risk project](https://github.com/faizkarol/credit-risk-pd-model).
- Hidden missing data: all 2,151,495 merchant transactions (~34%) store recipient balances as 0, meaning "no information".
- 16 zero-amount transactions, all fraud (likely a simulation artifact). Fraud amounts are capped at exactly 10,000,000 (287 transactions).

### 2. Exploration: four fraud signals

**Transaction type.** Fraud only occurs in TRANSFER and CASH_OUT, split almost evenly (4,097 vs 4,116). Each fraud is a transfer followed by a cash-out. These two types are ~43.5% of all transactions but contain 100% of the fraud, so monitoring can focus on them alone.

**Amount.** Fraud has a much fatter tail of large amounts (90th percentile ~4.5M vs 354k to 1.77M for normal transactions), but in the middle fraud and normal transfers look similar. Every CASH_OUT above 2,847,567 is fraud in this dataset.

**Hour of day.** The number of frauds is flat across all 24 hours, while genuine activity collapses at night. Between hours 2 and 5, the fraud rate rises from ~0.1% to 10% to 22%. These four hours hold 0.13% of transactions but 16% of all fraud.

**New recipient.** 99.9% of fraud TRANSFERs go to an account that has never received money before, vs 12.5% of normal transfers. This was calculated with a window function that only looks backwards in time, so no future information is used. Many real banks ask for extra confirmation for first-time payees for exactly this reason.

### 3. Rules

| Rule | Logic | Detection | Precision | Alerts/day |
|---|---|---|---|---|
| R1 | TRANSFER to a new recipient, hours 1 to 6 | 12.32% | 60.82% | ~54 |
| R2 | CASH_OUT above 2,847,567 | 7.48% | 100% | ~20 |
| R3 | CASH_OUT between hours 2 and 5 | 8.06% | 41.40% | ~52 |
| **Combined** | **any rule fires** | **26.63%** | **57.92%** | **~122** |

What I learned along the way:

- "TRANSFER to a new recipient" alone catches half of all fraud, but at 5.81% precision and ~2,272 alerts per day. Too noisy to run.
- Adding an amount threshold did **not** help: detection dropped while precision stayed flat. Large transfers to new recipients are common among genuine customers too.
- Adding night hours **did** help: precision rose from 5.81% to 60% to 85% depending on the window.
- A rule that is never wrong can still be useless: the existing rule has 100% precision but catches 0.19% of fraud.

### 4. Validation on unseen data

The rules were chosen by looking at the full month, so I re-tested them on a time split: first half (steps 1 to 372) vs second half (373 to 743).

- The R2 threshold recalculated on the first half alone is identical (2,847,567), so it does not depend on future data.
- Detection is stable: 25.23% in the first half vs 28.05% in the test half.
- Precision rose from 50.43% to 67.08%, but this comes from the data, not the rules: genuine transactions drop ~5x in the second half while fraud stays constant. **Precision depends on genuine activity levels, so in practice it needs to be monitored over time, not measured once.**

### 5. Rules vs decision tree

A decision tree (max depth 4, balanced class weights) was trained on the first half using the same four signals, and given the same alert budget as the rules in the test half.

![Frauds caught vs alerts](images/rules_vs_tree.png)

- The tree catches 1,420 frauds vs 1,139 for the rules (~25% more) with the same 1,698 alerts.
- The tree's first split is "new recipient", confirming it as the strongest signal.
- Its advantage comes from better cut-off points: it includes hour 0 in the TRANSFER night window, and flags large daytime CASH_OUTs around 1M to 2.85M, where my rule threshold was perfectly precise but too strict.
- The curve bends sharply around ~1,800 alerts. Beyond that, extra review capacity mostly goes to false alarms. This bend is a natural alert budget for the team.

Rules are easier to explain to auditors and regulators; models catch more. A practical middle ground is to use the model to find better thresholds, then turn them into clear rules.

### 6. Monitoring dashboard (Power BI)

The dashboard shows the rule set as a fraud team would see it day to day: alerts, alerts per day, frauds caught, detection rate and precision, plus daily trends, fraud rate by hour and performance per rule. A transaction type filter updates every visual.

One thing it surfaced immediately: a spike of alerts on day 1 with few frauds caught, the kind of anomaly a monitoring team would investigate before trusting the rules.

## Limitations

- **Synthetic data.** PaySim is simulated. Some patterns are cleaner than real life, for example the perfect CASH_OUT cut-off at 2,847,567 and fraud spread evenly across hours.
- **No sender history.** Almost every sender appears once, so features like "is this amount unusual for this customer?" could not be built.
- **Hour of day is assumed.** The dataset does not say when step 1 starts. The activity pattern suggests hour 0 is around midnight.
- **Small model on purpose.** A deeper model would likely catch more, but would be harder to explain. The goal was a fair, readable comparison with the rules.

## Tools

- **SQL (DuckDB)** for data understanding, exploration, window functions and rule evaluation
- **Python** (pandas, scikit-learn, matplotlib) for the model and charts
- **Power BI** (DAX measures) for the monitoring dashboard
- Jupyter notebooks in VS Code

## How to run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1) and place the CSV in `data/raw/`.
2. Install the packages: `pip install duckdb pandas scikit-learn matplotlib`
3. Run the notebooks in `notebooks/` in order.
4. Open `dashboard/fraud_monitoring.pbix` in Power BI Desktop.

## Project structure

```
fraud-monitoring-project/
├── data/raw/          (dataset, not included)
├── notebooks/         (01 to 05)
├── dashboard/         (Power BI file)
├── images/            (charts and dashboard screenshot)
└── README.md
```

## Author

**Faiz Karol**: Data analyst with a background in credit card decisioning systems (SAS Intelligent Decisioning) and an M.Sc. in Big Data & Business Analytics.
