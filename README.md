# 🛍️ Customer Segmentation with RFM Analysis

> Segmenting e-commerce customers using the RFM framework (Recency, Frequency, Monetary) to support targeted marketing campaigns.

---

## 📌 Business Problem

Not all customers are equal. Sending the same message to every customer wastes budget and leads to high churn rates. This project segments customers by purchasing behaviour to help the marketing team answer:

- Who are our most valuable customers?
- Which customers are at risk of leaving?
- Where should we focus retention efforts?

---

## 📊 Dataset

**Online Retail II** — UCI Machine Learning Repository  
- ~500,000 transactions from a UK-based online retailer (2010–2011)  
- Source: [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)

---

## 🔧 Methodology

### 1. Data Cleaning
- Removed transactions without a `CustomerID`
- Excluded cancelled orders (invoice codes starting with `C`)
- Filtered out negative quantities and prices

### 2. RFM Metrics

| Metric | Definition |
|--------|-----------|
| **Recency** | Days since the customer's last purchase |
| **Frequency** | Total number of unique purchases |
| **Monetary** | Total amount spent |

### 3. Scoring
Each metric was scored 1–5 using quintile-based binning.  
Customers were assigned a combined RFM score (e.g. `555` = best possible).

### 4. Segmentation

| Segment | Profile |
|---------|---------|
| 🏆 Champions | Bought recently, often, and spent the most |
| 💛 Loyal Customers | Buy regularly with good frequency |
| 🌱 New Customers | Recent first-time buyers |
| ⚠️ At Risk | Previously active, now silent |
| 🔴 Cannot Lose Them | High-value customers who haven't returned |
| 💤 Lost | Long inactive, low value |

---

## 📈 Key Findings

> *(Update with your actual results after running the notebook)*

1. **Champions** represent ~X% of the customer base but account for ~Y% of total revenue.
2. **At Risk** customers have an average recency of X days — a reactivation email sequence is recommended.
3. **New Customers** have high recency but low frequency — an onboarding flow could significantly improve conversion to loyal buyers.

---

## 💡 Marketing Recommendations

| Segment | Recommended Action |
|---------|-------------------|
| Champions | Reward them — loyalty perks, early product access, referral programme |
| Loyal Customers | Upsell higher-value products, enrol in loyalty programme |
| New Customers | Onboarding email sequence, product education |
| Potential Loyalists | Membership offers to increase purchase frequency |
| At Risk | Personalised reactivation campaigns with limited-time offers |
| Cannot Lose Them | Win-back campaigns, direct outreach, understand churn reasons |
| Lost | Low-cost periodic campaigns only |

---

## 🗂️ Project Structure

```
rfm-analysis/
│
├── data/
│   └── online_retail_II.xlsx     # Raw dataset (not tracked by Git)
│
├── notebooks/
│   └── rfm_analysis.ipynb        # Full analysis notebook
│
├── images/
│   ├── rfm_segments.png          # Segment distribution charts
│   └── rfm_heatmap.png           # Recency × Frequency heatmap
│
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

- **pandas** — data manipulation and aggregation
- **seaborn / matplotlib** — visualisations
- **numpy** — numerical operations

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/rfm-analysis.git
cd rfm-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset from Kaggle and place it in /data

# 4. Run the notebook
jupyter notebook notebooks/rfm_analysis.ipynb
```

---

## 📋 Requirements

```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
openpyxl>=3.1.0
jupyter>=1.0.0
```

---

## 👤 Author

**Your Name**  
Data Analyst | [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

---

*This project was developed as part of a data analytics portfolio. The dataset is publicly available via the UCI Machine Learning Repository.*
