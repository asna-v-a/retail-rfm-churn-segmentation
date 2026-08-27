# Retail Customer RFM & Churn Risk Segmentation

Python + Power BI analysis segmenting 4,312 real customers using RFM (Recency, Frequency, Monetary) scoring on 400,000+ transactions from a real UK online retailer, with a churn-risk flagging system built for CRM action.

---

## 📊 Dashboard Preview

![Retail RFM Dashboard](dashboard_preview.png)

---

## 💡 Key Finding

**216 "At-Risk High Spender" customers represent £667,010 in historical spend** and haven't purchased recently, despite a history of frequent, high-value orders. This segment is the highest-priority win-back target identified by the analysis — high historical value, low recent engagement.

---

## 📖 Case Study & Methodology

For a complete breakdown of data cleaning decisions, RFM scoring logic, segment definitions, and analytical trade-offs, read the full case study:

👉 **[Read Full Case Study (case_study.md)](case_study.md)**

---

## 🛠️ Tech Stack

* **Data Processing & Analysis:** Python (pandas — RFM calculation, quantile-based scoring, segmentation logic)
* **Database:** MySQL (cleaned transaction and customer-segment storage)
* **Visualization:** Power BI Desktop (custom SQL-connected data model, dark theme UI design)
* **Version Control:** Git & GitHub

---

## 📁 Repository Structure

* `data/clean/`: Cleaned transaction data and final RFM segment output.
* `notebooks/`: Python notebooks for data cleaning, RFM calculation, and segmentation.
* `dashboard/`: Power BI dashboard file.
* `case_study.md`: Detailed analytical narrative and project breakdown.

---

## Data

Source: **UCI Online Retail II** — real transaction records from a UK-based online gift-ware retailer, December 2009–December 2011. Publicly available at the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii), licensed CC BY 4.0.

> Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository.

This is real UK e-commerce data, not GCC retail data — the RFM methodology and churn-risk logic demonstrated here apply directly to a GCC retailer's own transaction data.
