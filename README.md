# Will the customer accept the coupon?

[Read the executed analysis notebook](coupon_acceptance.ipynb)

In 12,684 hypothetical driving scenarios, 7,210 offers (56.8%) were accepted for immediate or later use. The business question is which offers warrant a real-world pilot.

Carryout had the highest stated acceptance (73.5%), followed by restaurants under $20 (70.7%). Coffee houses split respondents almost evenly (49.9%). Restaurants priced $20–$50 reached 44.1%, and bars reached 41.0%.

Usual visits helped distinguish customers within the same offer category. Among drivers reporting their bar habits, 76.9% of those visiting more than three times a month accepted, compared with 37.1% of those visiting three times or fewer. Coffee house offers showed a similar pattern: 66.0% acceptance among at-least-monthly visitors versus 34.6% among less frequent visitors.

**Recommendation.** Pilot carryout and inexpensive restaurant offers first. For coffee houses, test whether one-day coupons generate additional purchases among both frequent and occasional visitors. Randomize offers within each group, include a no-offer control, and compare actual purchases and margin after discounts per eligible customer.

**What the evidence supports.** These are descriptive differences among survey scenarios. Multiple scenarios may come from one respondent, and the data do not identify respondents for clustered inference. Stated interest alone cannot establish incremental sales or profitability.

## Data and reproduction

The [course-provided survey data](data/coupons.csv) come from the [UCI In-Vehicle Coupon Recommendation dataset](https://archive.ics.uci.edu/dataset/603/in+vehicle+coupon+recommendation). From the repository root, open the notebook in Jupyter with Python 3, pandas, Matplotlib and seaborn 0.12 or later, then run all cells.
