# E-commerce Analytics Case Study

End-to-end analysis of an anonymised e-commerce dataset: sales and customer behaviour, an app onboarding funnel, competitive pricing for a marketplace merchant, and the design of an A/B test to fix the biggest drop-off.

**Tools:** Python (pandas, NumPy, SciPy, statsmodels), SQL (BigQuery), Looker Studio

---

## Key findings

**Sales and customers**
- **Bilgisayar** (computers) drives 56% of sales with the highest average basket (349 TL), but also the highest cancellation rate (4.9%) and 80% of all cancelled sales. Reducing cancellations here is the biggest lever for net sales.
- **Anne Bebek Çocuk** (mother & baby) is the volume category: most orders and customers, but a low basket (130 TL). Bundles and cross-selling could turn volume into revenue.
- 98.4% of customers buy from a single category, so cross-category recommendations are an unused opportunity.
- In the last two months, 56.5% of active customers were new, while 1,349 customers stopped buying: **strong acquisition but weak retention**.

<img src="images/category_dashboard.png" alt="Category Sales Dashboard" width="750">

**App onboarding funnel**
- 42% of sessions start on the onboarding screen, but only about 1 in 5 of them reach the home page.
- The drop is strongest for non-logged-in users and on Android.

**Competitive pricing (Merchant A vs competitors)**
- Merchant A faces competition on about half of its offers, almost always from Merchant B.
- When a competitor is present, A is the cheapest in only 21% of offers (median price gap +8.5%).
- A discounts and changes prices more often than any other merchant, but **not more on competitive products**. With a discount, A wins on price in 54% of competitive offers vs 19% without.
- 14% of competitive offers are within 5% of the cheapest price, so small, targeted price cuts could win them.

<img src="images/market_dashboard.png" alt="Market Analysis Dashboard – Merchant A" width="750">

**A/B test design**
- Proposed test: a "Skip / Start shopping" button on the onboarding screen.
- Primary metric: onboarding → home rate (baseline 21.1%). Guardrails: login, order and address selection rates.
- Per-user randomisation, about 6,755 users per group to detect +2 pp (α = 0.05, power = 80%), at least two full weeks, no peeking, SRM check, two-proportion z-test with confidence intervals.

---

## Approach highlights

- **Data quality first:** checked keys, duplicates and joins for every table. Found that the customer and order tables can only be linked by row order (not by order number), so they are loaded from CSV instead of BigQuery to keep the correct link.
- **Careful definitions:** partial months are normalised to daily averages so calendar effects are not mistaken for growth; the "last two months" window is fixed to a clear cutoff and tested with a sensitivity check.
- **Robust statistics:** medians instead of means for skewed price gaps; sessions, users, members and channels compared side by side.
- **From analysis to action:** every section ends with clear findings and recommendations.

---

## Repository structure

```
├── ecommerce_analytics_case.ipynb   # full analysis
├── images/                          # dashboard screenshots
└── README.md
```

## How to run

The data is not included in this repository. To run the notebook with your own copy of the data:

1. Load the tables into a BigQuery dataset named `retail`.
2. Replace `your-gcp-project-id` in the notebook with your Google Cloud project ID.
3. Place `ordersa.csv` and `customera.csv` in the runtime (see the Customer & Orders section).
4. Install the requirements: `pip install pandas numpy scipy statsmodels google-cloud-bigquery db-dtypes`

---

**Author:** Şevval Yılmaz · [LinkedIn](https://www.linkedin.com/in/sevval-yilmaz-9b3ab0133/)
