# Data

The competition data is **not included** in this repository, and the `.gitignore` keeps it out of version control. To run the notebooks, obtain the files from the *Omnichannel Customer LTV Prediction Challenge* and place them in this folder.

## Expected raw files (`data/`)

| File | One row is | Used for |
|---|---|---|
| `customers.csv` | one customer | signup date, region, acquisition channel, age range, income band |
| `products.csv` | one product | category, list price, margin, seasonality, promotion eligibility |
| `transactions.csv` | one purchase line item | date, product, channel, quantity, discount, price paid |
| `web_sessions.csv` | one website or app visit | date, clicks, dwell time, cart activity, device |
| `marketing.csv` | one marketing contact | channel, offer, whether it was opened or clicked |
| `support.csv` | one support ticket | date, issue type, sentiment, resolution hours |
| `train_labels.csv` | one customer | the target `clv_365d`, the cutoff date and a churn flag |
| `sample_submission.csv` | one customer | submission template (only read by notebook 00) |

History runs from 2024-01-01 to 2024-10-30. Customers are linked across tables by `customer_id` (and `product_id` for products).

## Processed files (`data/processed/`)

Run `notebooks/00_data_preparation.ipynb` once. It writes the `*_clean.csv` files that notebook 02 reads. Notebook 01 reads the raw files directly.

## Run order

`00` (prepare data) then `01` and `02` in any order.
