# Superstore Sales EDA
![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Type](https://img.shields.io/badge/Type-Portfolio%20Project-orange)
### Exploratory Data Analysis & Business Insights
**Author:** [@pardisHpa](https://github.com/pardisHpa)

---

## Project Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) on the
Superstore Sales dataset from Kaggle — a retail dataset containing approximately
9,800 transactions across the United States from 2015 to 2018.

The goal is not just to explore the data, but to extract actionable business
insights that answer real questions a retail analyst might face.

---

## Dataset

| Property | Details |
|---|---|
| Source | [Kaggle — Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) |
| Rows | 9,800 transactions |
| Period | 2015 – 2018 |
| Key Columns | Order Date, Ship Date, Region, Category, Sub-Category, Segment, Sales |

---

## Tools & Libraries

- Python 3
- Pandas
- Matplotlib
- Seaborn
- NumPy
- Jupyter Notebook

---

## Project Structure

```
superstore-sales-eda/
│
├── SalesData.ipynb        # Main analysis notebook
├── README.md              # Project documentation
└── data/
    └── train.csv          # Raw dataset
```

---

## Analysis Summary

### 1. Sales Distribution
Sales data is heavily right-skewed — most transactions are low value while
a small number of large orders disproportionately influence the mean.
A log transformation was applied to reveal the true underlying distribution.

> The median is a more reliable measure of typical sales than the mean
> due to the influence of high-value outliers.

---

### 2. Category Performance
Technology leads total revenue at approximately USD 827K, but with the fewest
orders. Office Supplies generates comparable revenue through 3x more transactions.

| Category | Total Sales | Avg Order Value | Order Count |
|---|---|---|---|
| Technology | USD 827K | USD 456 | 1,813 |
| Furniture | USD 730K | USD 350 | 2,121 |
| Office Supplies | USD 706K | USD 119 | 5,909 |

---

### 3. Sub-Category Deep Dive
Phones and Chairs lead all sub-categories. However, Copiers and Machines
generate high revenue through very few, very large orders — making them
fragile revenue sources. Fasteners, Labels, and Envelopes contribute
minimally and may not justify their operational cost.

---

### 4. Regional Analysis
West and East dominate sales across all categories. South consistently
underperforms — roughly 40% below West in every category. Central shows
an unusually flat distribution across all three categories.

| Region | Furniture | Office Supplies | Technology |
|---|---|---|---|
| West | USD 245K | USD 217K | USD 247K |
| East | USD 206K | USD 200K | USD 263K |
| Central | USD 160K | USD 164K | USD 169K |
| South | USD 117K | USD 124K | USD 148K |

---

### 5. Sales Trend & Seasonality
Overall sales grew steadily from 2015 to 2018, with November 2018 reaching
USD 118K — the highest single month in the dataset.

A recurring seasonal pattern was identified every year:
- **Peak months:** September, November, December
- **Weakest months:** January, February
- November averages USD 87K — nearly 6x higher than February at USD 14K

---

### 6. Regional Seasonality
The Q4 spike exists across all regions but varies significantly in intensity.
East shows the sharpest November surge. West has a unique March spike not
seen elsewhere. South remains flat year-round with minimal seasonal movement.

---

### 7. Shipping Analysis
Shipping mode has no meaningful relationship with order value. Average sales
range only from USD 228 to USD 236 across all four shipping modes — a
difference of just USD 8. Standard Class dominates with 60% of all orders,
suggesting customers prioritize cost over speed.

---

### 8. Customer Segments
Consumer is the largest segment by volume (52% of orders) and total revenue
(USD 1.14M). However, Home Office customers have the highest average order
value at USD 243 — spending more per order than any other segment despite
being the smallest group.

| Segment | Total Sales | Avg Order Value | Order Count |
|---|---|---|---|
| Consumer | USD 1.14M | USD 225 | 5,101 |
| Corporate | USD 688K | USD 233 | 2,953 |
| Home Office | USD 425K | USD 243 | 1,746 |

---

## Key Business Insights

1. **Revenue concentration risk** — High-value sub-categories like Copiers
   and Machines rely on very few orders. Losing key customers in these
   sub-categories would have an outsized revenue impact.

2. **South region is underperforming** — consistently the weakest region
   across all categories and seasons. Investigation into root causes
   (distribution, marketing, pricing) is warranted.

3. **Seasonality creates revenue fragility** — the business is increasingly
   dependent on Q4 performance. A weak Q4 in any year could significantly
   damage annual targets.

4. **Home Office is an underserved opportunity** — highest average order
   value but smallest segment. Targeted engagement could yield strong
   returns at low acquisition cost.

5. **Shipping mode is not value-driven** — premium shipping options are
   not being selected for high-value orders, suggesting pricing or
   awareness barriers.

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/pardisHpa/superstore-sales-eda.git

# Navigate to the project folder
cd superstore-sales-eda

# Launch Jupyter Notebook
jupyter notebook SalesData.ipynb
```

---

## Author

**pardisHpa**
Aspiring Junior Data Analyst | Background in Business & Systems Analysis
Master's in Data Analytics & Information Systems Management — Arden University Berlin

[GitHub](https://github.com/pardisHpa)

---

*Dataset source: Kaggle Superstore Sales Dataset*
