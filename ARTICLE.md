# Monthly Snapshots: When Predictive Signal Isn't New Signal

*A Kaggle-style challenge taught me that a real pattern can fail to improve a model if it is not new information.*

## Concept

The task: predict 12-month spend (`clv_365d`) for 21,512 customers, scored by RMSLE. About 14% of customers spend nothing, and they cause more than half of the error. Some are easy to spot (customers with two or more support tickets had no spend 99.4% of the time). The hard group is customers who went quiet.

The main model sees each customer once: features on August 31 and one 12-month outcome. Customers behave more like a flipbook. Among customers with at least four months of history, 74.1% bought in some months and not in others, 21.7% bought every month, and 4.2% never bought.

With about ten months of data, I built five month-end snapshots (52,941 rows). Each snapshot uses only information up to that date and asks: will this customer buy next month? The predicted probability became one new feature in the main model.

![Timeline of the five monthly snapshots](visuals/snapshot_timeline.png)

*Grey: history the model sees. Blue: the month it predicts. Labels stop at Aug 31.*

Patterns found in the snapshots:

- Customers who bought in one month had a 76% chance of buying the next month, versus 41% for those who did not.
- A support ticket in the previous four weeks cut next-week buying from 32% to 15%.

Why it could help: the main model might learn how behavior changes over time, not just where a customer stands on one day.

![Month-to-month flip rates](visuals/monthly_flip_rates.png)

## Experiment and result

Rule set before running: the feature is kept only if it cuts CV error by more than 0.003 in at least 4 of 5 folds.

- The monthly model predicted next-month buying well: AUC 0.87 (5-fold by customer), against 0.70 for the one-feature rule "fewer days since last purchase".
- In the main model, validation moved from 1.5637 to 1.5651, and the 5-fold CV change was -0.0020 (error down), short of the bar.
- On the leaderboard, a rebuild on a stronger base went from 1.66352 to 1.66489. That did not improve and is within noise.

![The signal is real, but the leaderboard did not improve](visuals/monthly_snapshot_vs_leaderboard.png)

## Conclusion

The main model already had tickets, recency and sentiment, so the snapshots probably added little: a real pattern is not always new information. But the test cannot rule out the handoff. One probability may be too thin a way to pass on what the monthly model learned. Richer handoffs, such as training directly on the snapshots, are untested.

## Code

Notebooks (competition data not included):

- [`00_data_preparation.ipynb`](notebooks/00_data_preparation.ipynb): cleans the raw tables
- [`01_snapshot_stability.ipynb`](notebooks/01_snapshot_stability.ipynb): shows month-to-month structure exists and is predictable
- [`02_monthly_propensity_feature.ipynb`](notebooks/02_monthly_propensity_feature.ipynb): builds the feature and tests it in the main model

*Version note: notebook 02 is the first build (validation 1.5637 to 1.5651). The leaderboard numbers come from a rebuild on a stronger base model that is not part of this repository.*
