# When did repeat buying slow down?

[AI & analytics portfolio](https://github.com/Aryan-Sorout/Projects) · Product analytics · SQL

First-month repeat buying fell from 45.6% in cohort six to 34.1% in cohort seven. Blank cells represent future months. Cohort twelve has no follow-up yet.

![Analysis results](report.png)

## Method

[SQL query](cohorts.sql) deduplicates paid customer-months, assigns the first paid month and joins a complete grid of observable ages. Each rate divides active buyers by original cohort size. A fixture checks duplicate orders, voids and months with zero activity.

## What could change the decision?

With real orders, compare acquisition channels and seasonality before attributing the decline to a product change. Monthly activity allows customers to return after a gap.

**Data** · 4,000 simulated customers over 12 complete months. The generator deliberately lowers repeat purchase probability from cohort seven onward.

[Source code](run.py) · [Full results](results.txt)

## Run locally

Use Python 3.12 in a virtual environment.

```sh
python -m pip install -r requirements.txt
python run.py
```
