# Supply Chain Risk Analysis — Full Report
### Written in plain English so anyone — even a 15-year-old — can follow it

---

## 1. What This Project Is About

Imagine you order something online. Most of the time it shows up on time and you're happy. But sometimes it shows up late — and when that happens, you're annoyed, maybe you leave a bad review, and maybe you don't shop there again.

This project is a detective investigation into **why some orders arrive late**, using real data from **98,666 orders** on a Brazilian online marketplace called Olist, covering September 2016 to September 2018.

The goal was simple: **find the patterns behind late deliveries, and figure out how much money the company might be losing because of them.**

---

## 2. The Data (What We Started With)

We started with 8 separate spreadsheets that all needed to be joined together, like puzzle pieces:

- **Orders** — when each order was placed, approved, shipped, and delivered
- **Order Items** — what was actually bought, and its price
- **Products** — category, weight, and size of each product
- **Sellers** — who sold the item and from which city/state
- **Customers** — who bought it and from which city/state
- **Reviews** — the star rating (1–5) the customer left
- **Payments** — how the order was paid for
- **Geolocation** — location coordinates for mapping

## 3. Step-by-Step: What The Python Code Did

### Step 1 — Load and Inspect the Data
We loaded every spreadsheet into Python and built a small "audit" tool that instantly shows, for any table: how many values are missing, what data type each column is, and how many unique values it has. This is like doing a health check on the data before touching anything.

### Step 2 — Clean the Dates
All the date columns (purchase date, approval date, delivery date, etc.) were stored as plain text. We converted them into real dates so Python could do math with them (like "how many days between two dates").

### Step 3 — Build the "Risk" Measurements
This is the heart of the project. We created brand-new columns that didn't exist before:

- **Approval delay** — how long it took the seller to approve the order
- **Seller dispatch time** — how long the seller took to hand the package to the courier
- **Carrier transit time** — how long the courier took to deliver it
- **Total delivery time** — the whole journey, start to finish
- **Is Late?** — a simple Yes/No flag: did the order arrive *after* the promised delivery date?
- **Delivery error (days)** — exactly how many days early or late the order was

### Step 4 — Merge Everything Into One Master Table
We joined orders + order items + products + sellers + customers + reviews into a single big table (113,314 rows) so every order could be looked at from every angle at once — who sold it, who bought it, what it was, and how it performed.

### Step 5 — Clean the Missing Data
- Missing product categories were labeled `"unknown"` instead of being left blank.
- Missing product weight/size was filled in using the **average size for that product's category** — a smarter fix than just deleting rows or using a random number.

### Step 6 — Score the Risk
We grouped the data three different ways to find where risk was hiding:
1. **By Seller** — which sellers are late most often?
2. **By Product Category** — which product types get delayed most?
3. **By Route Type** — is shipping *within* the same state safer than shipping *across* states?

### Step 7 — Save the Clean Dataset
The final cleaned and enriched table was saved as `clean_risk_data.csv` — the same file included in this repository — so the analysis can be reproduced or extended by anyone.

---

## 4. What We Found (The Actual Numbers)

| Metric | Result |
|---|---|
| Total orders analyzed | 98,666 |
| Overall late delivery rate | **7.73%** |
| Average review score (all orders) | 4.03 / 5 |
| Average review score — **on-time** orders | **4.15 / 5** |
| Average review score — **late** orders | **2.55 / 5** |
| Total revenue represented in the data | R$ 15,915,872 |
| Revenue sitting inside **late** orders | **R$ 1,357,293 (8.5% of all revenue)** |
| Revenue tied to orders with a bad review (1–2 stars) | **R$ 2,644,748** |
| Late rate — shipping *within* the same state | 5.82% |
| Late rate — shipping *across* state lines | **8.81%** (over 50% higher) |

### 🔑 The Story Behind the Numbers

1. **Late delivery destroys reviews.** A customer who gets their order on time gives an average review of **4.15 stars**. A customer whose order is late gives an average of just **2.55 stars** — a huge, obvious drop. This is the clearest signal in the whole dataset: lateness = unhappy customers.

2. **Cross-state shipping is riskier.** Orders that cross state lines are late **8.81%** of the time, compared to **5.82%** for orders shipped within the same state. Distance and hand-offs between couriers add real risk.

3. **A small group of sellers causes a big share of the problem.** Some individual sellers (with 30+ orders each) had late rates as high as **30%** — meaning nearly 1 in 3 of their orders arrived late, dragging their average review down to around **3.0 stars or lower**.

4. **Certain product categories are naturally riskier.** Categories like *audio equipment*, *underwear/swimwear fashion*, *Christmas items*, *technical books*, and *electronics* had some of the highest late rates (10–13%) among categories with meaningful order volume.

5. **Money is genuinely on the line.** Roughly **8.5% of all revenue** in this dataset flowed through orders that arrived late, and orders with poor reviews (1–2 stars) represent an even bigger slice — about **17% of total revenue**. This is the real, measurable size of the "revenue leakage" problem.

---

## 5. Recommendations — How to Stop the Revenue Leak

These are simple, practical next steps a business could take based on this analysis:

1. **Put the worst sellers on a watch list.** Sellers with a late rate above ~20% (and 30+ orders) should be flagged for a performance review, a dispatch-time improvement plan, or in serious cases, removed from the marketplace.

2. **Set tighter dispatch-time targets for high-risk sellers.** Since "seller dispatch time" (how long a seller takes to hand off the package) is one of the biggest drivers of total delay, giving slow sellers a clear, monitored deadline (e.g. "must dispatch within 2 days") would directly cut late rates.

3. **Add buffer time for cross-state orders.** Since inter-state shipping is over 50% riskier than intra-state, the estimated delivery date shown to the customer should build in extra buffer days for these routes — this alone reduces the number of orders that "break the promise," even if the actual delivery speed doesn't change overnight.

4. **Give extra care to high-risk product categories.** Fragile or high-demand categories (audio, electronics, books) could be assigned to more reliable couriers or given priority handling to bring their late rates down toward the marketplace average.

5. **Turn "late" into an early-warning alert, not an after-the-fact stat.** Since a late delivery predicts a bad review almost every time, the business should treat "order is trending late" as a trigger to proactively contact the customer (apology, discount code, delivery update) *before* the bad review happens — this protects both the review score and the chance of a repeat purchase.

6. **Track revenue-at-risk as an ongoing metric**, not just late rate. Knowing that late orders represent 8.5% of revenue (and low-review orders nearly double that) gives leadership a real financial number to justify investment in logistics fixes — it's no longer just an "operations complaint," it's a revenue problem with a price tag.

---

## 6. Closing Thought

Late deliveries feel like a small, boring operations issue — but the data tells a different story: they are one of the strongest predictors of a bad customer review, and they sit on top of millions in revenue. Fixing the dispatch speed of a handful of risky sellers and adding realistic delivery promises for cross-state orders could meaningfully shrink the revenue leak shown in this analysis.
