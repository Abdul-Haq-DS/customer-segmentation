# Customer Segmentation — K-Means Clustering

An end-to-end machine learning project that segments 793 retail customers
into 4 distinct behavioral groups using K-Means clustering — built on the
Kaggle Superstore dataset.

> Part of a growing Data Analytics portfolio. See also:
> [Sales Analytics Dashboard](https://github.com/Abdul-Haq-DS/sales-analytics-dashboard)

---

## Segment Preview

![Segment Heatmap](exports/charts/chart4_segment_heatmap.png)

---

## The 4 Customer Segments

| Segment | Customers | Avg Revenue | Avg Profit | Margin | Key Trait |
|---|---|---|---|---|---|
| VIP Champions | 102 (12.9%) | $7,257 | $1,527 | 23.6% | Highest value |
| Steady Regulars | 439 (55.4%) | $2,578 | $328 | 13.6% | Business backbone |
| Dormant Low-Value | 156 (19.7%) | $971 | $168 | 17.6% | Inactive 252 days |
| Discount Destroyers | 96 (12.1%) | $2,523 | -$633 | -24.8% | Losing money |

---

## Key Business Findings

- **VIP Champions (13% of customers) generate 54% of total profit**
  — protect this segment, never over-discount them
- **Discount Destroyers lose $633 per customer on average**
  — 96 customers costing the business ~$60,767 in losses
  — root cause: 27.7% average discount, well above 20% break-even
- **Dormant segment has 17.6% margin — better than Steady Regulars**
  — reactivating even 30% of them adds ~$7,800 in recovered profit
- **K=4 selected via elbow method and silhouette scoring (0.2115)**

---

## Business Recommendations

### VIP Champions
- Never apply discounts above 15% — they buy at full price
- Offer exclusive loyalty rewards and early product access
- Assign dedicated account managers to top 20 by revenue

### Steady Regulars
- Largest segment — 5% margin improvement = significant impact
- Upsell campaigns to push toward VIP tier
- Moderate discounts (10-15%) to increase order frequency

### Dormant Low-Value
- Send re-engagement email — last purchase 252 days ago
- Time-limited incentive to return
- If no response in 30 days — deprioritize marketing spend

### Discount Destroyers
- Immediately cap discounts at 20% for this segment
- Estimated profit recovery: $60,000+ annually
- Retrain sales team on discount approval thresholds

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.11 | Core language |
| Pandas | Data manipulation |
| Scikit-learn | K-Means, PCA, StandardScaler |
| Matplotlib / Seaborn | Visualizations |
| Jupyter | Development environment |

---

## Project Structure

\`\`\`
customer-segmentation/
├── data/
│   ├── clean_superstore.csv        <- Source data from Project 1
│   ├── customer_features.csv       <- 793 customers × 14 features
│   └── customer_segments_final.csv <- Final data with segment labels
├── notebooks/
│   └── 01_customer_segmentation.ipynb
├── exports/
│   └── charts/
│       ├── chart1_elbow_curve.png
│       ├── chart1_segment_distribution.png
│       ├── chart2_cluster_scatter.png
│       ├── chart2_revenue_vs_profit.png
│       ├── chart3_pca_scatter.png
│       ├── chart4_segment_heatmap.png
│       ├── chart5_profit_margin.png
│       └── chart6_discount_vs_margin.png
└── requirements.txt
\`\`\`

---

## How to Run

### 1. Clone the repository
\`\`\`bash
git clone https://github.com/Abdul-Haq-DS/customer-segmentation.git
cd customer-segmentation
\`\`\`

### 2. Install dependencies
\`\`\`bash
conda create -n segmentation python=3.11
conda activate segmentation
pip install -r requirements.txt
\`\`\`

### 3. Add the dataset
Download the Superstore dataset from Kaggle and place it at:
\`data/clean_superstore.csv\`

Or copy from Project 1:
\`\`\`bash
cp ../sales-analytics-dashboard/data/processed/clean_superstore.csv data/
\`\`\`

### 4. Run the notebook
\`\`\`bash
jupyter notebook notebooks/01_customer_segmentation.ipynb
\`\`\`

---

## ML Approach

\`\`\`
Raw orders (9,994 rows)
      ↓
Customer aggregation (793 customers × 9 features)
      ↓
Outlier capping (99th percentile)
      ↓
StandardScaler (mean=0, std=1)
      ↓
K-Means (K=4, silhouette=0.2115)
      ↓
PCA visualization (49.5% variance explained)
      ↓
4 named business segments + recommendations
\`\`\`

---

## Dataset

- Source: [Kaggle Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Orders: 9,994 rows
- Customers: 793 unique
- Period: January 2014 to December 2017

---

## Author

Abdul
Data Analyst Portfolio Project — Project 2 of 4
