# Capstone-Enterprise-Data-Reconciliation_Dashboard

An end-to-end data analytics project built using Python, NumPy, Pandas, Matplotlib, and Seaborn. This project demonstrates core data manipulation, statistical computation, data cleaning, relational merging, exploratory data analysis (EDA), and data visualization workflows on retail customer and transaction datasets[cite: 1, 2].

---

## Project Overview

This repository covers three main phases of a data analytics pipeline:
1. **Python Fundamentals & NumPy Array Operations:** Demonstrating core Python data structures/operators and performing vectorized statistical, reshaping, conditional indexing, and month-over-month growth calculations on 12-month electronics sales data.
2. **Data Wrangling with Pandas:** Loading customer and purchase records, inspecting schema types, handling missing values (`NaN` imputation and data type casting), and performing an inner join across datasets.
3. **Exploratory Analysis & Visualization:** Filtering transactional segments, running multi-dimensional `groupby` aggregations, and generating visual reports to uncover revenue drivers and customer purchasing behavior[cite: 1, 2, 3, 4].

---

## Tech Stack

* **Language:** Python 3.x
* **Libraries:** `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`
* **Environment:** Jupyter Notebook / Google Colab

---

## Key Analytical Insights

* **Top Revenue Market:** Mumbai generated the highest revenue (**73,000 INR**), driven primarily by high-value electronics purchases.
* **Top Customer:** Aarav emerged as the highest-spending customer (**73,000 INR** across multiple transactions).
* **Demographic Spending Trends:** Male customers recorded a higher average transaction value compared to female customers due to big-ticket items like laptops and smartphones.
* **Temporal Trend:** Purchase amounts peaked in early February before shifting toward lower-cost daily accessories later in the month[cite: 2, 3, 4].

---

## Visualizations Included

1. **Total Purchase Amount by City** (Bar Chart)
2. **Share of Purchases by Gender** (Pie Chart)
3. **Top 3 Customers by Total Spending** (Seaborn Bar Chart)
4. **Chronological Purchase Trend** (Line Chart)[cite: 4]

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
