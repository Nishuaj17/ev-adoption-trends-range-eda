# Exploratory Data Analysis of Electric Vehicle Adoption Trends and Range Performance

## Project Overview

This project explores electric vehicle (EV) adoption patterns using Electric Vehicle Population Data through Exploratory Data Analysis (EDA).

The analysis investigates:

- Manufacturer-level market concentration  
- Battery Electric Vehicle (BEV) vs Plug-in Hybrid (PHEV) adoption trends  
- Geographic concentration of EV demand  
- Electric range performance across manufacturers  
- Data quality anomalies and corrected trend analysis  
- CAFV (Clean Alternative Fuel Vehicle) eligibility patterns  
- Model-level adoption dynamics

This project was developed as a portfolio-ready data analytics case study.

---

## Dataset

Dataset: Electric Vehicle Population Data  
Source: Kaggle

- Records: 130,443  
- Features: 17

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook

---

## Key Questions Explored

1. Which manufacturers dominate EV adoption?

2. Is the market shifting toward BEVs over PHEVs?

3. How is EV adoption distributed geographically?

4. Has electric range improved over time?

5. Does higher range relate to stronger adoption?

6. How do policy-related CAFV eligibility patterns vary?

---

## Major Findings

### Market Concentration
Tesla emerged as the dominant manufacturer by registrations, while adoption is driven by a relatively small number of major manufacturers.

### Technology Transition
Recent growth is increasingly driven by Battery Electric Vehicles, suggesting stronger full-electrification momentum.

### Geographic Concentration
EV adoption appears clustered in specific cities and counties, with implications for infrastructure planning.

### Range Performance
After correcting zero-value anomalies, BEV range performance shows strong long-term improvement.

### Data Quality Insight
Zero-value electric range records created major distortions and required anomaly investigation and cleaning.

### Policy Insight
CAFV eligibility patterns vary across manufacturers and include a substantial unresolved eligibility-unknown segment.

---

## Key Visualizations

### EV Adoption Trend by Model Year
![Adoption Trend](visuals/adoption_trend_year.png)

---

### BEV vs PHEV Trend
![BEV vs PHEV](visuals/bev_phev_trend.png)

---

### Top EV Models
![Top Models](visuals/top_models.png)

---

### Corrected BEV Range Trend
![Corrected Range](visuals/range_trend_cleaned.png)

---

## Project Structure

```text
EDA_Project/
│
├── data/
│   └── Electric_Vehicle_Population_Data.
│
├── visuals/
│   ├── top_manufacturers.png
│   ├── adoption_trend_year.png
│   ├── bev_phev_trend.png
│   ├── top_models.png
│   └── range_trend_cleaned.png
│
├── reports/
│   └── findings.md
│
├── notebooks/
│   └── ev_analysis.ipynb
│
└── README.md
```

---

## Limitations

- Some records contained placeholder zero-range values that required filtering.

- CAFV eligibility contains an unresolved “eligibility unknown” segment.

- Adoption drivers such as pricing, incentives and charging availability were not included in the dataset.

---

## Future Work

Potential extensions include:

- EV demand forecasting  
- Geospatial charging infrastructure analysis  
- Predictive modeling for adoption trends  
- Charging network optimization

---

## Author

EDA project focused on electric mobility analytics.