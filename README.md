
# 📊 Pharma Revenue Volatility Analysis (2023–2025)

## 🔎 Project Summary

This project investigates revenue volatility in a multi-year pharmacy sales dataset using:

* PostgreSQL (data modelling & SQL analysis)
* Power BI (visualisation & contribution modelling)
* DAX segmentation (`SWITCH(TRUE())`)

Initial analysis identified:

* 🚀 Revenue peak in 2023
* 📉 16% YoY decline in 2024
* 📈 Slight stabilisation in 2025

This deep dive focuses on identifying **structural revenue drivers** and explaining the root cause behind volatility.

---

# 🎯 Business Problem

After observing a sharp revenue drop in 2024, key questions emerged:

1. Which product class drives revenue most significantly?
2. Why did revenue decline despite higher Average Order Value?
3. Is the volatility pricing-driven or demand-driven?
4. Is there concentration risk within specific product segments?

---

# 🧠 Analytical Approach

## 1️⃣ Data Modelling (PostgreSQL)

* Normalised raw transactional dataset
* Created structured tables for:

  * Product
  * Customer
  * Distributor
  * Sales (fact table)
* Enforced primary & foreign keys
* Converted text fields to numeric for aggregation

---

## 2️⃣ Price-Based Segmentation (Power BI – DAX)

To understand revenue distribution by value tiers, I created dynamic price segmentation using `SWITCH(TRUE())`.

```DAX
Product Segment =
SWITCH(
    TRUE(),
    'Sales'[Price] >= 50000, "Premium",
    'Sales'[Price] >= 20000 && 'Sales'[Price] < 50000, "High Value",
    'Sales'[Price] >= 5000 && 'Sales'[Price] < 20000, "Standard",
    "OTC"
)
```

### Why This Matters

This allowed:

* Contribution analysis by price tier
* Detection of revenue concentration
* Sensitivity testing against demand fluctuations

---

# 📊 Key Findings

## 💊 Analgesics = Core Revenue Driver

* 19.7% of total revenue (largest product class)

Segment contribution within Analgesics:

* Premium → 10.5%
* High Value → 7%
* Standard → 1%
* OTC → 0.17%

### Insight:

Revenue is heavily concentrated in Premium prescriptions.

---

# 📅 Year-by-Year Analysis

## 🚀 2023 – Peak Performance

* Strong overall revenue
* High order volume
* Warning signals in:

  * May (demand drop)
  * August (decline in key drivers)

Even in growth, revenue stability was dependent on Premium demand.

---

## 📉 2024 – Demand-Led Contraction (-16% YoY)

* Order volume declined significantly
* Analgesics peaked only in April & August
* May dropped sharply to 4.86%

### Root Cause:

Revenue decline was driven by reduced demand in Premium & High Value segments — not pricing.

---

## 📈 2025 – Partial Recovery

* Slight revenue increase
* Analgesics weak from Jan–May
* Major drop in October

Volatility persists due to dependency on core drivers.

---

# 🎯 Strategic Insights

1️⃣ Revenue Concentration Risk
Nearly 20% of total revenue depends on one product class.

2️⃣ Demand > Pricing
Revenue movements correlate more strongly with:

* Order volume
* Quantity
* Premium segment demand

3️⃣ Seasonal Pattern
Repeated May dips and August spikes suggest:

* Procurement cycles
* Budget allocation timing
* Inventory restocking behaviour

---

# 🛠 Tools & Skills Demonstrated

* PostgreSQL (joins, aggregation, modelling)
* Power BI
* DAX (`SWITCH(TRUE())`)
* Contribution analysis
* Segmentation modelling
* Time-series pattern detection
* Revenue driver analysis
* Business storytelling

---

# 📌 Executive Conclusion

Revenue volatility between 2023–2025 was not random.

It was driven by:

* Structural dependency on Premium Analgesics
* Demand fluctuations in high-value prescriptions
* Concentration risk within core segments




---
