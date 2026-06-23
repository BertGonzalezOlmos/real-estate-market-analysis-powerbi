# Real Estate Market Analysis Dashboard

## Project Overview
This project presents a **Power BI dashboard** designed to analyze a real estate dataset and uncover insights about **property prices, average price per square foot, and market valuation across locations**.  

The dashboard combines descriptive analysis with business-oriented DAX measures to identify whether specific locations are **overpriced, undervalued, or fairly priced** compared to the overall market average.

---

## Objective
The goal of this project is to transform raw property data into an interactive dashboard that supports decision-making by answering questions such as:

- Which locations have the highest average price per square foot?
- Which areas are priced above or below the market average?
- How do property prices vary across cities?
- Which locations may represent better market opportunities?

---

## Tools Used
- **Power BI**
- **DAX**
- **Power Query**
- **Excel** (source data preparation)

---

## Dashboard Features
The dashboard includes the following key metrics and analyses:

### Key KPIs
- **Total Properties**
- **Average Property Price**
- **Average Price per SqFt**
- **Market Price Difference %**
- **Market Status by Location**

### Main Analyses
- Average price per square foot by location
- Comparison of each city against the overall market average
- Classification of locations as:
  - **Overpriced**
  - **Undervalued**
  - **Fairly Priced**
- Identification of pricing patterns across the market

---

## DAX Measures Implemented

### 1. Average Price per SqFt
Calculates the average property price per square foot.

### 2. Market Price Difference %
Measures how far each location’s average price per square foot is from the overall market average.

### 3. Market Status
Classifies each location based on its market price difference:
- **Overpriced** → above the selected threshold
- **Undervalued** → below the selected threshold
- **Fairly Priced** → within the normal market range

---

## Business Insights
Some of the insights that can be obtained from this dashboard include:

- Locations such as **Delhi** and **Gurugram** show higher average price per square foot than the market average, suggesting stronger market pricing.
- Other locations such as **Kanpur** and **Prayagraj** appear below the market average, which may indicate more affordable or potentially undervalued areas.
- Most locations remain relatively close to the market average, showing a fairly balanced pricing structure across the dataset.

---

## Files Included
- `Real_Estate_Dashboard.pbix` → Power BI dashboard file
- `data_propiedades_con_ID.xlsx` → source dataset
- `README.md` → project documentation

---

## Project Structure
```bash
real-estate-market-analysis-powerbi/
│
├── data/
│   └── data_propiedades_con_ID.xlsx
│
├── dashboard/
│   └── Real_Estate_Dashboard.pbix
│
└── README.md
