# Milestone-2: Exploratory Data Analysis (EDA) and Feature Engineering

**Student Name:** Sagar Shekhar Pujari  
**USN:** 4SF25CI134  
**Section:** 3A  

---

## 1. Project Overview & Objectives
This project performs comprehensive Exploratory Data Analysis (EDA) and Feature Engineering on real-world e-commerce transaction data (**Online Retail II**). The objective is to identify and resolve data quality issues, uncover customer purchasing patterns, engineer meaningful domain-specific features, and produce a clean, analysis-ready dataset.

## 2. Dataset Source & Description
- **Dataset:** Online Retail II (UCI Machine Learning Repository / Hugging Face)
- **Source Link:** [Online Retail II Dataset](https://huggingface.co/datasets/attik/Online-Retail-II-UCI/blob/main/online_retail_II.csv)
- **Domain:** E-Commerce / Retail Transactions (2009–2011)
- **Key Attributes:**
  - `Invoice`: 6-digit transaction identifier (prefix `'C'` indicates cancellations).
  - `StockCode`: Unique product/item code.
  - `Description`: Product name.
  - `Quantity`: Units purchased per transaction.
  - `InvoiceDate`: Date and time of the transaction.
  - `Price`: Unit price in Sterling (£).
  - `Customer ID`: Unique 5-digit customer identifier.
  - `Country`: Country where the customer resides.

## 3. Methodology
1. **Dataset Inspection:** Loaded data using Pandas; analyzed shape, memory usage, data types, and summary statistics.
2. **Data Quality Assessment & Cleaning:**
   - Handled missing `Customer ID` and `Description` values.
   - Removed duplicate transaction rows.
   - Identified and filtered cancelled orders (`Invoice` starting with `'C'`) and invalid/zero prices or negative quantities.
   - Converted `InvoiceDate` to `datetime` and `Customer ID` to proper identifier format.
   - Detected and handled outliers in `Quantity` and `Price`.
3. **Exploratory Data Analysis (EDA):**
   - Conducted univariate, bivariate, and multivariate analysis using histograms, box plots, bar charts, time-series line plots, and correlation heatmaps.
   - Documented 10+ actionable insights on revenue trends, seasonal peaks, top products, and country-level sales distribution.
4. **Feature Engineering:** Created 10+ domain-relevant features without data leakage.

## 4. Key Engineered Features
- **Temporal Features:** `Year`, `Month`, `DayOfWeek`, `Hour`, `IsWeekend` (extracted from `InvoiceDate` to capture shopping seasonality and peak hours).
- **Financial / Mathematical Features:** `TotalPrice` (`Quantity * Price`), `UnitPriceCategory` (binned price tiers).
- **Behavioral / Customer Aggregation (RFM) Features:** `Recency`, `Frequency` (total invoices per customer), `Monetary` (total spend per customer), `AvgBasketSize`, `AvgOrderValue`.
- **Product / Geographic Features:** `IsUK` (binary flag comparing domestic UK vs. international orders), `ProductPopularity` (purchase frequency per `StockCode`).

## 5. Key Findings
- The United Kingdom accounts for the vast majority of orders and revenue, followed by EIRE, Netherlands, Germany, and France.
- Sales volume peaks sharply in Q4 (September–November) ahead of the holiday season.
- Order activity is highest during midday hours (10:00 AM – 3:00 PM) and drops significantly on weekends.
- A small segment of high-frequency wholesale buyers drives a disproportionate share of total revenue.

## 6. Repository Structure & How to Run
```text
4SF25CI134_3A/
├── README.md
└── MileStone2/
    ├── Milestone2_EDA_Feature_Engineering.ipynb
    └── online_retail_II.csv
