# Customer Segmentation Analysis — Excel Dashboard

## Overview

An interactive Excel dashboard analysing customer behaviour across 50,000 records to identify which customer segments drive the most revenue and which payment methods are most popular. Built using Pivot Tables, Charts, and Slicers on a Kaggle dataset.

---

## Business Questions Answered

- Which customer segment (High Value, Loyal, Occasional, Regular) contributes the most revenue?
- How does average spend vary across customer segments and regions?
- Which payment method (Card, UPI, Wallet) is most preferred across segments?
- How are customers distributed across Rural, Semi-Urban, and Urban regions?

---

## Dashboard Preview

![Customer Segmentation Dashboard](dashboard.png)

---

## Key Insights

- **Occasional customers** make up the largest segment (44.22%) but may not be the highest revenue contributors — High Value customers drive disproportionate revenue relative to their size (10.55%)
- **Urban regions** show the highest average spend across all segments
- **High Value customers** have the highest average monthly spend (~400+), followed by Loyal customers
- Payment method preferences vary by segment — useful for targeted marketing strategies

---

## Features

- **5 KPI Cards** — Total Customers (50,000), Total Revenue (₹19.2 Cr), Average Order Value (₹77.38), Average Purchase Frequency (4.69), Average Return Rate (0.15)
- **4 Interactive Charts** — Customer Segment Size (Donut), Revenue Contribution by Segment (Bar), Average Monthly Spend by Segment (Horizontal Bar), Average Spend by Region (Grouped Bar)
- **Dynamic Slicers** — Filter by Payment Method (Card, UPI, Wallet), Region (Rural, Semi-Urban, Urban), and Customer Segment (High Value, Loyal, Occasional, Regular)

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data analysis and dashboard development |
| Pivot Tables | Data aggregation and summarisation |
| Slicers | Interactive filtering across all charts |
| Charts | Data visualisation (Donut, Bar, Horizontal Bar, Grouped Bar) |

---

## Dataset

- **Source:** Kaggle
- **Size:** 50,000 rows
- **Fields:** Customer ID, Segment, Region, Payment Method, Revenue, Order Value, Purchase Frequency, Return Rate

---

## How to Use

1. Download the `.xlsx` file from this repository
2. Open in Microsoft Excel (2016 or later recommended)
3. Use the slicers at the bottom to filter by Payment Method, Region, or Customer Segment
4. All charts and KPI cards update dynamically based on slicer selections

---

## Project Structure

```
customer-segmentation-excel/
│
├── Customer_Segmentation_Analysis.xlsx   # Main dashboard file
├── dashboard.png                          # Dashboard screenshot
└── README.md                              # Project documentation
```

---

## Author

**Mahadevan R**  
Aspiring Data Analyst | SQL · Python · Power BI · Excel  
[LinkedIn](https://linkedin.com) · [GitHub](https://github.com/Mahi070295) · mahadevanr41@gmail.com
