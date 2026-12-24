# 🚦 RoadWatch India | Road Accident Analytics

> An interactive Power BI Desktop dashboard for analysing road accidents, fatalities and injuries across India (2022–2025).

**Power BI Desktop · Power Query · DAX · CSV**

---

## 📌 About the Project

RoadWatch India transforms road accident data into an interactive analytical dashboard.

The project helps users identify accident trends, compare states and union territories, analyse road categories and understand accident severity through dynamic KPIs and visualizations.

## 📊 Dataset Overview

| Attribute | Details |
| :--- | :--- |
| Country | India |
| Duration | 2022–2025 |
| Total Records | 432 |
| Data Fields | 11 |
| Geographic Coverage | 36 States and UTs |
| Road Categories | National Highways, State Highways and Other Roads |
| Data Format | CSV |

Each record represents an aggregated state/UT, year and road category rather than an individual accident.

## 📈 Dashboard Pages

| Dashboard | Purpose |
| :--- | :--- |
| Executive Overview | National KPIs and annual accident trends |
| Severity Analysis | Fatalities, injuries and accident severity |
| State Comparison | Regional rankings and comparisons |
| Data Explorer | Detailed records and data-quality analysis |
## 📸 Dashboard Screenshots

### 1. Executive Overview

<img width="1392" height="796" alt="rw1" src="https://github.com/user-attachments/assets/493e8dcf-f429-46c3-a6e0-02b49e8292a9" />


### 2. Severity Analysis

<img width="1401" height="805" alt="rw2" src="https://github.com/user-attachments/assets/1cbf2792-112c-40ce-b536-d94f46ae228d" />


### 3. State Comparison

<img width="1387" height="777" alt="rw3" src="https://github.com/user-attachments/assets/91ddfeb0-129a-4947-aacd-50c586dabed9" />


### 4. Data Explorer

<img width="1382" height="782" alt="rw4" src="https://github.com/user-attachments/assets/b1547c95-7aaf-4890-a435-7548a8d2b5b2" />


## ✨ Key Features

- Four interactive Power BI dashboard pages
- 15 DAX measures
- 54 visual elements
- Dynamic KPI cards
- Annual accident trend analysis
- State-wise accident comparisons
- Road category distribution
- Interactive slicers and filters
- Professional dashboard colour scheme
- Data-quality validation

## 🛠️ Tools & Technologies

| Technology | Application |
| :--- | :--- |
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| CSV | Dataset storage |

## 🧮 DAX Measures

```dax
Total Accidents =
SUM(RoadSafe[Total_Accidents])
```

```dax
Persons Killed =
SUM(RoadSafe[Persons_Killed])
```

```dax
Fatal Accident Share =
DIVIDE([Fatal Accidents], [Total Accidents])
```

```dax
Deaths per 100 Accidents =
100 * DIVIDE([Persons Killed], [Total Accidents])
```

## 🔍 Key Findings

| Indicator | Result |
| :--- | ---: |
| Total Accidents | 1,933,547 |
| Persons Killed | 703,325 |
| Persons Injured | 1,871,953 |
| Fatal Accidents | 651,804 |
| Fatal Accident Share | 33.7% |

- Accident counts increased by 9.2% between 2022 and 2025.
- Other Roads account for 46.8% of recorded accidents.
- Tamil Nadu recorded the highest accident count in the supplied dataset.

## 🚀 How to Run the Project

1. Install Microsoft Power BI Desktop.
2. Extract the complete project folder.
3. Open the RoadWatch.pbip or saved .pbix file.
4. Explore the interactive dashboard pages.
5. Apply slicers and filters for detailed analysis.

## ⚠️ Data Quality

Three records contain inconsistencies between fatal accident and fatality counts. These are flagged for review.

The underlying source annexures and 2025 figures have not been independently verified.

## 🎯 Learning Outcomes

- Data cleaning and transformation
- Data modelling in Power BI
- DAX measure development
- Interactive dashboard design
- KPI analysis and reporting
- Data visualization and storytelling
- Data-quality assessment

## 🏁 Conclusion

RoadWatch India provides an interactive and structured approach to understanding road accident patterns across India using business intelligence and data visualization techniques.

---

**RoadWatch India — Turning Data into Road Safety Insights.**
