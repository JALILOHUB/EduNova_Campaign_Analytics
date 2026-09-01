# EduNova Campaign Analytics

**Independent Educational Rebuild** — Synthetic Dataset

**Analyst:** ABDELJALIL El Khyati  
**Date:** August 31, 2026  
**Tools:** Python (pandas) + Excel (Power Query & PivotTables)

---

## 🎯 Project Overview

This project analyzes campaign performance across **campaign × channel × customer segment** dimensions using two independent approaches:

1. **Python Analysis** (pandas, matplotlib) — Full statistical analysis
2. **Excel Analysis** (Power Query, PivotTables) — Business-ready dashboard

Both approaches cross-validate each other to ensure data integrity.

> ⚠️ **Educational Rebuild:** This is an independent educational project using synthetic data. It must not be presented as paid client work or real commercial experience.

---

##  Key Findings

| Metric | Value |
|--------|-------|
| Total Buyer Revenue | $16,231.71 |
| Total Buyers | 138 (23% conversion) |
| Best Campaign | A ($8,667.45, 53.4%) |
| Best Channel | Email ($8,335.80, 51.4%) |
| Best Segment | Returning ($9,739.76, 60%) |
| Email Warm Non-Buyer Rate (Campaign A) | 90.43% |
| Email Warm Non-Buyer Rate (Campaign B) | 68.82% |

**All cross-validation checks passed** — Python and Excel results match within rounding tolerance.

---

##  Recommendations

### Primary Recommendation
**Prioritize Email + Campaign A** for the next test cycle, as this combination leads buyer revenue in both customer segments.

### Secondary Recommendation
**Use the engaged non-buyer Email audience** as a retargeting test pool. The data shows 90.43% of Campaign A Email users and 68.82% of Campaign B Email users are warm but have not converted — representing a significant opportunity for incremental conversion testing.

### Web Banner
**Do not make permanent budget-cut decisions** from this synthetic sample alone. The observed low performance (11.4% of revenue) should trigger a controlled test and validation with larger/live data before final decisions.

### Campaign B
**Treat as segment-dependent** rather than universally underperforming. Test where data indicates stronger acquisition engagement, while avoiding mixed customer strategies without further evidence.

### Financial Guardrail
**ROI cannot be calculated** from this dataset unless campaign-cost data (CPM/CPC) are available. All recommendations should be tested on a limited budget before scaling.

---

## 📚 Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `customer_id` | Integer | Unique customer identifier (1–600) |
| `customer_segment` | Categorical | Customer type: "New" or "Returning" |
| `channel` | Categorical | Marketing channel: "Email", "Instagram", or "Web Banner" |
| `campaign` | Categorical | Campaign identifier: "A" or "B" |
| `impressions` | Integer | Number of ad impressions shown |
| `clicks` | Integer | Number of clicks on the ad |
| `site_time_seconds` | Integer | Time spent on site in seconds |
| `converted` | Binary | 1 if customer converted, 0 otherwise |
| `revenue_usd` | Float | Revenue generated (USD) |

### Derived Metrics

| Metric | Formula | Description |
|--------|---------|-------------|
| `Warm` | `clicks > 0 OR site_time_seconds > 180` | Engagement indicator (project-defined) |
| `Buyer_Revenue` | `IF(converted=1, revenue_usd, 0)` | Revenue from converted customers only |
| `Conversion_Rate` | `converted / customer_count` | Percentage of customers who converted |
| `AOV` | `Buyer_Revenue / converted` | Average Order Value per buyer |
| `Warm_Rate` | `Warm / customer_count` | Percentage of warm customers |

---

## ⚠️ Limitations & Data Quality

1. **Synthetic dataset** — Conversion rates may differ from real-world benchmarks
2. **No cost data** — ROI/ROAS cannot be estimated without CPM/CPC information
3. **Small sample sensitivity** — Web Banner decisions are sensitive to small buyer counts (n=19)
4. **Project-defined metric** — "Warm" threshold (clicks>0 OR site_time>180s) is not an industry standard
5. **Observational analysis** — Does not establish causality
6. **Validation required** — Results should be validated on real campaign data before financial decisions

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3.12** | Statistical analysis, data quality checks |
| **pandas** | Data manipulation and aggregation |
| **matplotlib** | Visualization |
| **Jupyter** | Interactive analysis environment |
| **Excel** | Business dashboard, Power Query |
| **Power Query** | Data transformation, column profiling |
| **PivotTables** | Interactive analysis and cross-validation |

---

## 📁 Project Structure

```
EduNova_Campaign_Analytics/
│
├── data/
│   ├── EduCampaign_Analytics_Pandas.csv          # Raw dataset
│   └── EduCampaign_Analytics_Excel.xlsx          # Excel workbook with pivots & summary
│
├── notebooks/
│   └── EduNova_Independent_Rebuild_Clean_CORRECTED.ipynb   # Python analysis
│
├── visuals/
│   ├── 01_campaign_channel_revenue.png           # Campaign × Channel revenue
│   ├── 02_segment_campaign_revenue.png           # Segment × Campaign revenue
│   ├── 03_channel_revenue_share.png              # Channel revenue distribution
│   ├── 04_warm_nonbuyer_email.png                # Warm non-buyer analysis (Email)
│   └── 05_excel_summary_dashboard.png            # Excel dashboard screenshot
│
├── visuals/
│   ├── 01_campaign_channel_revenue.png        # Campaign × Channel revenue
│   ├── 02_segment_campaign_revenue.png        # Segment × Campaign revenue
│   ├── 03_channel_revenue_share.png           # Channel revenue distribution (pie chart)
│   ├── 04_warm_nonbuyer_email.png             # Warm non-buyer analysis
│   ── 05_excel_summary_dashboard.png         # Excel executive summary
│
├── README.md                                     # This file
├── requirements.txt                              # Python dependencies
├── LICENSE                                       # MIT License
└── .gitignore                                    # Git ignore rules
```

---

## 🚀 Quick Start

### Python Analysis
```bash
pip install -r requirements.txt
jupyter notebook notebooks/EduNova_Independent_Rebuild_Clean_CORRECTED.ipynb
```

### Excel Analysis
Open `data/EduCampaign_Analytics_Excel.xlsx` and explore:
- **Sheet `edu`**: Raw data with derived columns
- **Sheet `PIVOTS`**: Interactive dashboards with charts
- **Sheet `PIVOT_DATA`**: Supporting PivotTables
- **Sheet `XVAL`**: Cross-validation results (Python vs Excel)
- **Sheet `SUMMARY`**: Executive summary
- **Sheet `QA`**: Data quality checks

---

## 📊 Visualizations

### Python Visualizations
![Campaign × Channel Revenue](visuals/01_campaign_channel_revenue.png)
![Segment × Campaign Revenue](visuals/02_segment_campaign_revenue.png)
![Channel Revenue Share](visuals/03_channel_revenue_share.png)

### Excel Visualizations
![Warm Non-Buyer Analysis](visuals/04_warm_nonbuyer_email.png)
![Excel Summary Dashboard](visuals/05_excel_summary_dashboard.png)

---

## 📋 Portfolio Disclosure

- **Project status:** Independent Educational Rebuild
- **Dataset:** Synthetic
- **Client:** None
- **Purpose:** Demonstrate transferable data-analysis skills

This project intentionally demonstrates the analytical workflow, reasoning, data-quality awareness, and communication skills developed during training. It is **not** presented as professional client work.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) file for details.

---

**Last updated:** August 31, 2026
