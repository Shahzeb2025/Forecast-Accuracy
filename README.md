# 📊 Teleflex — Forecast Accuracy & Statistical vs Consensus Forecast Analysis

## 🏥 Project Overview
End-to-end supply chain analytics assessment for a medical device company.
Evaluated forecast accuracy of Statistical vs Consensus (S&OP) forecasting 
methods across 10 SKUs, 4 global regions, and 5 product categories over 24 months.

---

## 🖥️ Dashboard Preview

### Power BI — Overview Page
![Overview Dashboard](images/PowerBI_Dashboard_1.png)

### Power BI — Regional Analysis
![Regional Analysis](images/PowerBI_Dashboard_2.png)

### Excel Dashboard
![Excel Dashboard](images/Excel_Dashboard.png)

### Python Analysis
![Python Analysis](images/Python_work.png)

---

## 📌 Key Findings

| Metric | Value |
|---|---|
| Statistical MAPE | 11.73% |
| Consensus MAPE | 4.35% |
| Forecast Value Added (FVA) | 7.38% |
| Statistical Bias | +6.35% |
| North America Bias | +10.1% |
| ML Model MAPE (Gradient Boosting) | 7.73% |

✅ Consensus forecast is nearly **3x more accurate** than Statistical
✅ FVA of **7.38%** confirms S&OP process adds measurable value
⚠️ North America has **highest bias** — priority region for improvement
💡 Stockout paradox — MAPE appears lower during stockouts (statistical illusion)

---

## 📁 Repository Structure

---

## 🔍 Analysis Performed

### 1. Forecast Accuracy Metrics
- MAPE, Bias, MAE, FVA for Statistical & Consensus forecasts
- Overall, by Region, by Category, by SKU

### 2. Demand Driver Impact
- Promotion impact on forecast accuracy
- Stockout paradox — accuracy illusion during supply constraints

### 3. SKU Level Deep Dive
- Individual SKU performance ranking
- Worst performers: SKU-ST-01 (14.43%) and SKU-SL-02 (14.28%)
- Only under-forecasted SKU: SKU-ST-02 (-2.15% bias)

### 4. ML Forecast Improvement

| Model | MAPE | Improvement |
|---|---|---|
| Statistical Baseline | 11.73% | — |
| Ridge Regression | 10.13% | +1.60% |
| Random Forest | 8.91% | +2.81% |
| Gradient Boosting | 7.73% | +3.99% |
| Consensus | 4.35% | +7.38% |

### 5. Business Recommendations
- Deploy Gradient Boosting as improved statistical baseline
- Apply bias correction factor for North America
- Integrate promotional calendars into forecasting engine
- Exclude stockout periods from accuracy KPIs

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Python | Data analysis, ML modeling |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | Ridge, Random Forest, Gradient Boosting |
| Microsoft Excel | Interactive dashboard, Pivot Tables |
| Power BI | Live 4-page interactive dashboard |
| PowerPoint | 13-slide executive presentation |

---

## 📊 Deliverables
- ✅ Python Notebook — end-to-end analysis with visualizations
- ✅ Excel Dashboard — interactive with slicers, real formulas, charts
- ✅ Power BI Dashboard — 4-page live dashboard
- ✅ PowerPoint — 13-slide executive presentation

---

## 👤 Author
**Syed Mohammad Shahzeb**
M.Sc. Statistics — Aligarh Muslim University
Data Science & AI Certification — Besant Technologies
📧 syedshahzeb2325@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/syedshahzeb23)
💻 [GitHub](https://github.com/Shahzeb2025)
