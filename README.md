# Monthly snapshots: when predictive signal isn't new signal

A self-contained write-up of one experiment from a customer lifetime value (CLV) prediction challenge: **can teaching a model how customers switch between buying and not buying, month to month, improve a 12-month spend forecast?**

The short answer: the monthly behavior is clearly predictable (AUC 0.87), and the idea still did not improve the leaderboard (1.66352 to 1.66489, within noise). The model probably already knew most of it from support tickets and recency.

![The monthly model predicts next-month buying well (left), but the leaderboard score did not improve (right)](visuals/monthly_snapshot_vs_leaderboard.png)

Read the story first in [ARTICLE.md](ARTICLE.md), or go straight to the notebooks.

## The challenge in one paragraph

*Omnichannel Customer LTV Prediction Challenge*, a Kaggle-style university competition. For 21,512 customers, predict total spend over the 12 months after a cutoff date (`clv_365d`). Scoring is RMSLE (root mean squared log error, lower is better), computed on `log(1 + spend)` so misses are relative rather than absolute. The data are six event tables (customers, products, transactions, web sessions, marketing, support) with about ten months of history (2024-01-01 to 2024-10-30). Models train on features known on 2024-08-31 and the following 12 months of spend; final predictions use features known on 2024-10-30. About 14% of customers spend nothing, and they cause more than half of the squared error, which is why this experiment looks at customers who *went quiet*.

## What is in the repository

| Path | What it is |
|---|---|
| [`notebooks/00_data_preparation.ipynb`](notebooks/00_data_preparation.ipynb) | Cleans the raw tables (needed by notebook 02) |
| [`notebooks/01_snapshot_stability.ipynb`](notebooks/01_snapshot_stability.ipynb) | Checks, before building anything, whether month-to-month structure exists and is predictable |
| [`notebooks/02_monthly_propensity_feature.ipynb`](notebooks/02_monthly_propensity_feature.ipynb) | Builds the monthly purchase-propensity feature and tests it in the main model |
| [`ARTICLE.md`](ARTICLE.md) | The short write-up |
| [`visuals/`](visuals) | Figures used in the article |
| [`data/README.md`](data/README.md) | Which files to place where (the data is not included) |

## Results at a glance

| Step | Result |
|---|---|
| Customers flip between buying and not buying | 74.1% of customers with 4+ months bought in some months and not others; only 21.7% bought every month |
| Chance of buying next month | 76% after a buying month, 41% after a non-buying month (on average) |
| Can monthly snapshots predict next-month buying? | AUC 0.87 (5-fold, by customer); 0.89 on the latest snapshot; "days since last purchase" alone gets 0.70 |
| Strongest drivers of the monthly model | Ticket sentiment, days since last ticket, days since last purchase, ticket count |
| Does it improve the main model? (notebook 02, as run) | Validation 1.5651 vs 1.5637 for the base model; 5-fold CV change -0.0020 (4 of 5 folds improve) versus a pre-set bar of -0.003, so **not kept** |
| Same idea rebuilt on a stronger base model (project log) | Validation 1.5663 to 1.5641; leaderboard **1.66352 to 1.66489** (did not improve; within noise) |

**A note on versions.** Notebook 02 is the first build of the idea, on the 39-column base model. The project later rebuilt it on a stronger base (the same features plus 7 discount and channel features), and the validation and leaderboard figures for that rebuild come from the project's experiment log; that rebuild's notebook is not part of this repository. Both builds lead to the same conclusion. Leaderboard scores exist only for the original competition and cannot be reproduced from this repository.

## Why it might have failed

These are interpretations, not proven facts:

1. The monthly model leaned on signals the main model already had (support tickets and recency), so the new feature was mostly a repackaging.
2. The history is short: only five monthly snapshots could be built from January to August.
3. A feature that predicts *next month* well may add little to a model predicting spend across a whole year.
4. The handoff may have been too thin. One probability may be a poor way to pass on what the monthly model learned; richer handoffs, such as training directly on the snapshots, are untested.

The lesson: passing a feature's own test shows there is signal in the data, not that the signal is new to the model.

## Why the idea may still have potential

With two or more years of history there would be dozens of snapshots per customer, seasonality and a clearer view of each customer's rhythm. Customers who had bought before but were inactive for 6+ weeks bought in only 4.8% of following weeks, which makes them a natural group for win-back tests. Support tickets preceded quiet periods (14.8% bought in the following week with a ticket in the last 4 weeks, versus 32.2% without), so a recent ticket is a possible trigger for follow-up. A caution: within the same customer, sessions and marketing touches showed almost no effect on the next purchase, so predictive features should not be read as causes.

## How to run

```bash
pip install -r requirements.txt
# place the competition files in data/ (see data/README.md)
jupyter lab
```

Run `00_data_preparation.ipynb` first (only 02 needs its output), then 01 and 02. Saved outputs in the notebooks come from the original data, which is not included. Notebook 02 trains several forests and takes a few minutes; notebook 01 takes about 2 to 5 minutes.

## Design choices worth knowing

- **Decision rules were written before running** each experiment, including the bar of a mean 5-fold CV improvement below -0.003 in at least 4 of 5 folds. A single validation split of 4,303 rows moves by about 0.002 from noise alone.
- **Leakage controls.** Features at a cutoff use only data up to that date; monthly-model labels stop at 2024-08-31 so September and October purchases (inside the main model's label window) are never used; the monthly propensity feature is out-of-fold.
- **No tuning.** The main model's configuration is fixed across all comparisons, so any change comes from the new feature.

*No license file is included yet; add one before sharing.*
