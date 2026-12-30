# Data Dictionary: ApexPlanet Sales Dataset

**Source File:** `ApexPlanet_DataAnalytics_Dataset.xlsx` (Sheet: `Sales_Dataset`)  
**Records:** 1,000 rows | **Original Columns:** 12 | **Date Range:** 2025-01-01 to 2026-01-01

## Original Columns

| Column Name | Data Type | Description | Business Relevance |
| :--- | :--- | :--- | :--- |
| `Order_ID` | String (ID) | Order identifier (Note: `ORD100050` appears 9 times across distinct orders) | Tracks transactions and order counts |
| `Order_Date` | Date (`YYYY-MM-DD`) | Date when the order was placed | Time-series analysis, seasonality, monthly trends |
| `Customer_ID` | String (ID) | Identifier assigned to the customer (947 unique values) | Retention, repeat purchase, and customer grouping |
| `Customer_Name` | String | Label/name of the customer (e.g., `Customer_227`, 425 unique values) | Reporting reference |
| `Age` | Integer | Age of the customer in years (18–65; 20 missing values filled with median `41`) | Demographic segmentation |
| `Gender` | Categorical | Customer gender (`Male`, `Female`) | Demographic breakdown |
| `City` | Categorical | Customer city (Patna, Kolkata, Mumbai, Hyderabad, Delhi, Bengaluru, Gaya, Pune; 13 missing filled with `Unknown`) | Regional sales performance |
| `Product` | Categorical | Product sold (`Mobile`, `Book`, `Laptop`, `Chair`, `Shoes`, `Rice`) | Product-level revenue and volume |
| `Category` | Categorical | Product category (`Electronics`, `Education`, `Furniture`, `Fashion`, `Grocery`) | Category-level comparisons |
| `Quantity` | Integer | Number of units purchased (1–10) | Volume and demand tracking |
| `Unit_Price` | Float (INR) | Price per unit (145.78 – 49,997.53) | Pricing and margin analysis |
| `Total_Sales` | Float (INR) | Total order value (`Quantity * Unit_Price`) | Primary revenue KPI |

## Engineered Columns (Added During Cleaning)

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Transaction_ID` | String (ID) | Guaranteed unique row ID (`TXN00001` – `TXN01000`) created to resolve `ORD100050` collision |
| `Order_Year` | Integer | Year extracted from `Order_Date` |
| `Order_Month` | String | Full month name extracted from `Order_Date` |
| `Order_Quarter` | String | Calendar quarter (`Q1`–`Q4`) extracted from `Order_Date` |
| `Age_Group` | Categorical | Age bucket (`18-25`, `26-35`, `36-45`, `46-55`, `56-65`) for segmentation |