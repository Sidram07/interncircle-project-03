# InternCircle Project 03: E-commerce Sales Trend Analysis

An end-to-end descriptive analysis of simulated 2025 e-commerce orders. Although the learner guide title mentions customer churn, its required work is sales trends, category comparisons, top customers/Pareto share, and business recommendations. **This project does not build a churn prediction model.**

## Business questions

- Which month generated the most and least revenue, and how did revenue change month to month?
- Which categories lead in revenue, average order value, and order count?
- What share of revenue comes from the top 10% of observed customers?
- What actions should the business investigate next?

## Repository structure

```text
.
├── Customer_Churn_Sales_Analysis.ipynb
├── Business_Summary.pdf
├── README.md
├── requirements.txt
├── data/
│   └── ecommerce_orders.csv
└── visualizations/
    ├── monthly_revenue.svg
    ├── category_revenue.svg
    └── customer_pareto.svg
```

## Dataset and assumptions

The included CSV contains **2,000 simulated orders** created with NumPy seed 42. It has order dates in 2025, customer IDs sampled from 1–300, categories Electronics/Fashion/Home/Books at probabilities 0.30/0.35/0.20/0.15, and order amounts drawn from `Gamma(shape=2.0, scale=600)`, rounded to cents. Generator call order matches the worked example in the InternCircle guide.

Amounts are in an unspecified currency. Orders are treated as independent; the data has no product, cost/margin, returns, discount, campaign, or customer tenure fields. Random customer assignment may leave some of the 300 IDs with no orders; the report uses the count of customers actually observed. Top-decile size is floor(observed customers / 10), matching the guide’s example. These synthetic results demonstrate analysis methods and must not be treated as real market evidence.

## Results at a glance

- Total revenue: **$2,404,233** across 2,000 orders.
- Best month: **2025-02** ($232,027); lowest month: **2025-08** ($179,784).
- Leading category: **Fashion**, $853,985 (35.5% of revenue; 700 orders).
- Top 30 of 300 observed customers account for **18.9%** of revenue.

See the one-page business brief for interpretation and recommendations.

## Run in Jupyter or Google Colab

1. Install the dependencies: `pip install -r requirements.txt`
2. Open `Customer_Churn_Sales_Analysis.ipynb` in Jupyter, or upload the notebook and `data/ecommerce_orders.csv` to Colab.
3. Run all cells from top to bottom. To regenerate the CSV, remove the existing CSV first; seed 42 makes the result repeatable.

The notebook creates the CSV if it is absent. It uses pandas, NumPy, and Matplotlib.

## Push to GitHub

Create an empty repository on GitHub, then from this project folder run:

```bash
git init
git add README.md requirements.txt Customer_Churn_Sales_Analysis.ipynb data visualizations Business_Summary.pdf
git commit -m "Add InternCircle Project 03 sales analysis"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Replace `USERNAME/REPOSITORY` with the URL of your repository. Keep the dataset synthetic; do not add real customer information without permission.

## Tools

Python 3.10+, pandas, NumPy, Matplotlib, Jupyter.
