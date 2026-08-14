# Supply Chain Risk Analysis

~99K orders from a Brazilian marketplace (Olist), one question: why do some deliveries arrive late, and what does that actually cost the business?

I pulled together 8 raw datasets — orders, products, sellers, customers, reviews, payments — cleaned them up in Python, and built risk flags for every order: dispatch time, transit time, whether it beat or missed the promised delivery date. Merged it all into one table, then sliced it by seller, product category, and shipping route to see where the risk was actually concentrated.

The number that made the rest of the analysis worth doing: on-time orders average a 4.15★ review, late ones average 2.55★. About 8.5% of total revenue in the dataset sat inside orders that showed up late, and a handful of sellers were late on close to 1 in 3 of their shipments.

## What's in here

- `Suppy_Chain_Risk_Analysis.ipynb` — the notebook, start to finish
- `clean_risk_data.csv` — the cleaned, merged dataset the notebook produces
- `ANALYSIS_REPORT.md` — full write-up with findings and recommendations, kept jargon-free
- `linkedin_post.md` / `linkedin_post_key_takeaways.md` — shorter summaries written for LinkedIn
- `README.md` — this file

## How it was built

Loaded and audited all 8 tables first — missing values, odd data types, duplicates. Fixed the date columns so I could actually run math on them (subtracting timestamps is a nightmare when they're stored as text). Built new columns from there: approval delay, seller dispatch time, carrier transit time, and a simple `is_late` flag.

Everything got merged into one 113K-row table. Missing product weights and dimensions got filled in using the median for that product's category rather than just dropped — dropping rows felt like throwing away information I didn't need to lose. From there it was a matter of grouping by seller, category, and shipping route to find out where the risk was actually sitting, and saving the final cleaned table.

## Tools

Python — pandas, numpy, matplotlib, seaborn, plotly. Jupyter for the notebook.

## Running it

```bash
git clone https://github.com/your-username/supply-chain-risk-analysis.git
cd supply-chain-risk-analysis
pip install pandas numpy matplotlib seaborn plotly
jupyter notebook Suppy_Chain_Risk_Analysis.ipynb
```

## Why I built this

Late deliveries usually get filed under "shipping problem" and left there. But the review-score gap between on-time and late orders is too big to ignore, and roughly a tenth of the revenue in this dataset runs through orders that missed their promise date. That's not an ops footnote — that's money. I wanted to see if the data actually backed that up, and it did.
