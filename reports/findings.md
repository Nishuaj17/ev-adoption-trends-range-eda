# Electric Vehicle EDA Findings Report

## Analysis 1: EV Manufacturer Distribution

Question:
Which manufacturers dominate the EV market?

Visualization:
Bar chart of top 10 EV manufacturers by registration count.

Key Findings:
- Tesla leads with 59,629 vehicles.
- Nissan ranks second with 13,023 vehicles.
- Chevrolet ranks third with 11,251 vehicles.

Observation:
The market is heavily concentrated around Tesla.

Implication:
High manufacturer concentration may influence market competition
and charging infrastructure demand.

---

## Analysis 2: BEV vs PHEV Adoption

Question:
Which EV technology has greater adoption?

Visualization:
Count plot comparing BEV and PHEV vehicles.

Key Findings:
- BEV: 100,156
- PHEV: 30,287

Observation:
Battery Electric Vehicles significantly outnumber Plug-in Hybrids.

Implication:
The market appears to be shifting toward full electrification.

---

## Analysis 3: EV Adoption Trend Over Time

Question:
How has EV adoption changed over time?

Visualization:
Line chart of registrations by model year.

Key Findings:
- Growth accelerates after 2020.
- Highest registrations occur in 2022 (28,013).

Observation:
Adoption growth is non-linear and rapidly increasing.

Implication:
Rising adoption may indicate increasing infrastructure demand.

## Analysis 4: Average Electric Range by Manufacturer

Question:
Which EV manufacturers(including all manufacturers) offer the highest average electric range?

Visualization:
Bar chart showing average electric range by manufacturer.

Key Findings:
- Jaguar has the highest average electric range (~206.6 miles).
- Tesla ranks second (~103.9 miles).
- Chevrolet and Nissan also show relatively strong range performance.

Observation:
Manufacturers differ substantially in average range capabilities.

Insight:
Market dominance does not necessarily correspond to highest range performance.
Some lower-volume manufacturers may offer stronger technical performance.

Why it matters:
Electric range influences consumer adoption, charging behavior,
and infrastructure planning.

## Analysis 5: City-Level EV Adoption Concentration

Question:
Which cities show the highest concentration of EV adoption?

Visualization:
Bar chart of top 10 cities by EV registrations.

Key Findings:
- Seattle leads with 22,823 EVs.
- Bellevue ranks second with 6,733.
- Redmond ranks third with 4,814.

Observation:
EV adoption is highly concentrated in a limited number of urban centers,
with Seattle showing dominant concentration.

Insight:
EV demand appears clustered geographically rather than evenly distributed.

Why it matters:
Urban concentration can influence charging infrastructure placement,
grid demand planning, and policy prioritization.

## Analysis 6: Electric Range Trends Over Time

Question:
Has average electric range improved over model years?

Visualization:
Line chart showing average electric range by model year.

Key Findings:
- Average range increases steadily from early years through 2020.
- 2020 shows a major jump (~241 miles).
- 2021–2023 show unexpectedly sharp declines.

Observation:
The post-2020 drop appears anomalous and may indicate data distortion
rather than genuine technological decline.

Insight:
Exploratory analysis identified a potential data-quality issue requiring validation.

Why it matters:
Investigating anomalies is part of rigorous data analysis.
Unexpected patterns should be validated before conclusions are drawn.

NOTE: Analysis 7-8 were exploratory and not included in final report.

## Analysis 9: County-Level EV Adoption Concentration

Question:
Which counties show the highest concentration of EV adoption?

Visualization:
Bar chart of top counties by EV registrations.

Key Findings:
- King County leads with 68,477 EVs.
- Snohomish County ranks second with 14,651.
- Pierce County ranks third with 10,019.

Observation:
EV adoption is heavily concentrated in a small number of counties,
with King County showing dominant regional concentration.

Insight:
Regional EV demand appears clustered rather than evenly distributed,
suggesting infrastructure requirements may also be geographically concentrated.

Why it matters:
Regional concentration can help inform charging station placement,
grid planning, and public policy prioritization.

## Analysis 10: Electric Range Comparison Among Major Manufacturers (Focused Comparative Analysis)
[comparing this with Analysis 4 might give different  insight as the two of them answer different questions]

Question:
How do major EV manufacturers compare in average electric range?

Visualization:
Bar chart comparing average electric range across major manufacturers.

Key Findings:
- Tesla has the highest average range (~103.9 miles).
- Chevrolet ranks second (~97.8 miles).
- Nissan ranks third (~87.6 miles).
- Ford shows the lowest average range among selected manufacturers.

Observation:
Tesla leads not only in registration volume but also in average electric range.

Insight:
Tesla’s market dominance may be associated with both scale and product performance,
rather than registration volume alone.

Why it matters:
Range competitiveness can influence consumer adoption,
market positioning, and charging demand behavior.

## Analysis 11: Relationship Between Electric Range and Adoption

Question:
Is higher electric range associated with greater EV adoption?

Visualization:
Manufacturer-level comparison of vehicle count and average electric range.

Key Findings:
- Tesla combines both high adoption and high average range.
- Nissan also shows relatively strong adoption with competitive range.
- Some manufacturers show weaker range but still substantial adoption.

Observation:
There appears to be partial positive association between range and adoption,
but the relationship is not purely linear.

Insight:
Electric range may contribute to adoption,
but additional factors such as pricing, brand strength,
and product availability likely also influence market uptake.

Why it matters:
Adoption dynamics appear multifactorial rather than driven by range alone.

## Analysis 11b: Corrected Relationship Between Electric Range and Adoption

Question:
Is higher electric range associated with greater EV adoption?

Visualization:
Manufacturer-level comparison of vehicle count and average electric range,
after excluding invalid zero-range records.

Key Findings:
- Tesla combines the highest adoption with the highest average range (~240 miles).
- Chevrolet, Nissan, and Volkswagen also show competitive range performance.
- Range performance varies meaningfully across manufacturers.

Observation:
Removing zero-value anomalies substantially changes comparative range results.

Insight:
After data cleaning, there is stronger evidence that higher range may be
associated with stronger adoption, though additional factors likely also contribute.

Why it matters:
Data cleaning materially altered analytical conclusions,
demonstrating the importance of validating placeholder values.

## Analysis 12: CAFV Eligibility Distribution

Question:
How are vehicles distributed across Clean Alternative Fuel Vehicle (CAFV) eligibility categories?

Visualization:
Bar chart of CAFV eligibility classifications.

Key Findings:
- 60,551 vehicles are CAFV eligible.
- 53,446 vehicles fall into an eligibility unknown category.
- 16,446 vehicles are not eligible due to low battery range.

Observation:
A substantial share of vehicles fall into an unresolved "eligibility unknown" category.

Insight:
CAFV qualification patterns are influenced not only by battery range,
but also by data availability and classification coverage.

Why it matters:
Eligibility classifications may affect policy incentives,
consumer adoption, and regulatory planning.

## Analysis 13: BEV vs PHEV Adoption Trend Over Time

Question:
Is the market shifting increasingly toward Battery Electric Vehicles over Plug-in Hybrids?

Visualization:
Stacked area chart of BEV and PHEV registrations by model year.

Key Findings:
- BEV adoption accelerates sharply in recent years.
- PHEV growth is comparatively modest.
- The gap between BEV and PHEV volumes widens substantially after 2020.

Observation:
Recent EV adoption growth is increasingly driven by BEVs.

Insight:
The market appears to be moving beyond transitional hybrid adoption
toward stronger full-electrification preference.

Why it matters:
This has implications for charging demand,
battery ecosystem growth,
and infrastructure planning.

## Analysis 14: Top EV Models by Registration

Question:
Which individual EV models drive adoption most strongly?

Visualization:
Bar chart of top EV models by registration count.

Key Findings:
- Tesla Model 3 has the highest registrations.
- Tesla Model Y ranks second.
- Nissan Leaf ranks third.

Observation:
Adoption concentration is driven not only by manufacturers,
but also by a relatively small number of dominant models.

Insight:
Flagship vehicle models appear to play a major role in shaping EV adoption patterns.

Why it matters:
Model-level concentration may influence demand forecasting,
charging behavior,
and product competition.

## Analysis 15: CAFV Eligibility Patterns by Manufacturer

Question:
How do CAFV eligibility classifications differ across manufacturers?

Visualization:
Cross-tab analysis of manufacturers by CAFV eligibility category.

Key Findings:
- Some manufacturers show substantial "eligibility unknown" counts.
- Ford exhibits large unknown and not-eligible segments.
- Chevrolet appears comparatively concentrated in eligible vehicles.

Observation:
CAFV eligibility patterns vary meaningfully across manufacturers.

Insight:
Eligibility outcomes may reflect not only battery range differences,
but also variation in product portfolios and data coverage.

Why it matters:
Manufacturer-level eligibility differences may influence incentives,
market positioning, and policy impacts.


# Limitations

## Data Quality Constraints

### 1. Zero-Value Electric Range Records
Some records contained electric range values recorded as zero,
particularly for recent model years and manufacturers such as Rivian.

These appear to represent placeholder or missing values rather than
true vehicle performance measurements.

Impact:
Uncorrected zero values distorted average range analysis and required filtering.

---

### 2. Eligibility Unknown Classification
A large number of records fall into the category:

"Eligibility unknown as battery range has not been researched"

This introduces uncertainty in interpreting CAFV eligibility patterns.

Impact:
Policy-related conclusions should be interpreted cautiously.

---

### 3. Geographic Scope
The dataset reflects a specific regional EV population
(rather than global or national EV adoption).

Impact:
Findings may not generalize broadly beyond the observed region.

---

### 4. Adoption Drivers Not Fully Observed
The dataset does not include variables such as:

- Vehicle price
- Consumer income
- Charging availability
- Incentive policies
- Brand preference

Impact:
Adoption behavior cannot be explained by electric range alone.

---

## Future Work
Potential extensions include:

- Charging infrastructure analysis
- EV demand forecasting
- Adoption prediction models
- Geospatial charging optimization

# Conclusion

This analysis examined electric vehicle adoption patterns,
technology trends, geographic concentration,
range performance, and policy-related eligibility factors.

Key conclusions include:

- EV adoption is highly concentrated among a small number of manufacturers,
with Tesla showing dominant market presence.

- Battery Electric Vehicles are increasingly driving market growth,
with evidence of growing preference for full electrification over PHEVs.

- EV adoption is geographically concentrated,
suggesting infrastructure demand may be regionally clustered.

- Electric range performance improved substantially over time,
though anomaly detection and data cleaning were necessary to correct distorted trends.

- Manufacturer-level range competitiveness appears related to adoption,
though additional factors likely also influence market outcomes.

Overall, the findings suggest EV growth is shaped by a combination of
technology performance,
market concentration,
regional demand patterns,
and policy factors.