# ⚡ Electric Vehicle Adoption & Infrastructure Analysis

A data-driven exploratory analysis of 130K+ electric vehicle records to understand adoption trends, manufacturer dominance, range performance, and infrastructure implications.

---

## 📌 Problem Statement

Electric vehicle adoption is rapidly increasing, but understanding its distribution across manufacturers, geographies, and technology types is critical for infrastructure planning and policy decisions.

This project aims to analyze:

- EV adoption trends over time  
- BEV vs PHEV market shift  
- Manufacturer and model dominance  
- Geographic concentration of EV usage  
- Impact of electric range on adoption  
- Policy-related CAFV eligibility patterns  

---

## 📊 Project Overview

This project explores electric vehicle (EV) adoption patterns using Electric Vehicle Population Data through Exploratory Data Analysis (EDA).

The analysis investigates:

- Manufacturer-level market concentration  
- Battery Electric Vehicle (BEV) vs Plug-in Hybrid (PHEV) adoption trends  
- Geographic concentration of EV demand  
- Electric range performance across manufacturers  
- Data quality anomalies and corrected trend analysis  
- CAFV (Clean Alternative Fuel Vehicle) eligibility patterns  
- Model-level adoption dynamics  

This project is designed as a **portfolio-ready data analytics case study**.

---

## 📂 Dataset

- **Dataset:** Electric Vehicle Population Data  
- **Source:** Kaggle  
- **Records:** 130,443  
- **Features:** 17  

---

## 🛠️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## ❓ Key Questions Explored

1. Which manufacturers dominate EV adoption?  
2. Is the market shifting toward BEVs over PHEVs?  
3. How is EV adoption distributed geographically?  
4. Has electric range improved over time?  
5. Does higher range relate to stronger adoption?  
6. How do CAFV eligibility patterns vary across manufacturers?  

---

## 🔑 Key Insights

- Tesla dominates EV adoption with the highest registrations and strong range performance.  
- The market is clearly shifting toward Battery Electric Vehicles (BEVs).  
- EV adoption is heavily concentrated in a few urban regions.  
- Electric range has improved significantly over time after cleaning anomalies.  
- A large portion of CAFV eligibility is marked as "unknown", indicating data gaps.  
- Adoption is driven by a small number of high-volume manufacturers and models.  

---

## 💼 Business Impact

- Helps plan EV charging infrastructure deployment  
- Supports policymakers in identifying high-demand EV regions  
- Provides insights into manufacturer competitiveness  
- Helps forecast transition from hybrid to fully electric vehicles  
- Assists in infrastructure readiness planning for future EV growth  

---

## 📈 Major Findings

### Market Concentration
Tesla emerged as the dominant manufacturer, with adoption concentrated among a small number of brands.

### Technology Transition
The market is rapidly shifting toward Battery Electric Vehicles (BEVs), indicating strong electrification momentum.

### Geographic Concentration
EV adoption is highly concentrated in specific urban regions, suggesting infrastructure clustering.

### Range Performance
After correcting zero-value anomalies, BEV range performance shows strong improvement over time.

### Data Quality Insight
Zero-range values significantly distorted early analysis and required careful cleaning and correction.

### Policy Insight
CAFV eligibility patterns vary widely across manufacturers, with a large "unknown" classification segment.

---

## 📊 Key Visualizations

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
![Range Trend](visuals/range_trend_cleaned.png)

---

## 🧠 What I Learned

- Real-world datasets contain hidden anomalies that significantly affect analysis  
- Data cleaning can completely change analytical conclusions  
- EV adoption is highly concentrated across geography and manufacturers  
- Visualization is essential for storytelling in data analysis  
- Structured EDA helps uncover both technical and business insights  

---

## 📁 Project Structure

```text
EDA_Project/
│
├── data/
│   └── Electric_Vehicle_Population_Data.csv
│
├── visuals/
│   ├── top_manufacturers.png
│   ├── adoption_trend_year.png
│   ├── bev_phev_trend.png
│   ├── top_models.png
│   ├── range_trend_cleaned.png
│   └── top_cities.png
│
├── reports/
│   └── findings.md
│
├── notebooks/
│   └── ev_analysis.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore