# India CPI Inflation Analysis |Advance Excel Project & Power Query

## 1. Project Overview

This project focuses on analyzing India's Consumer Price Index (CPI) data to understand inflation trends, changes in household expenses, food price movements, COVID-19 impact, and the relationship between crude oil prices and domestic fuel and energy indices.

The analysis was performed using Microsoft Excel and Power Query. Raw data was cleaned, transformed, and analyzed using Pivot Tables, Pivot Charts, and calculated columns to generate meaningful economic insights.

## 2. Business Objectives

The main objectives of this project are:

- **Food Basket Analysis:** Identify food and essential commodity groups that contribute to household expense pressures.
- **Year-on-Year (YoY) Inflation Analysis:** Understand long-term inflation trends and changes across different categories.
- **COVID-19 Impact Analysis:** Examine CPI movements before, during, and after the COVID-19 period.
- **Crude Oil & Energy Correlation:** Analyze the relationship between crude oil price fluctuations and domestic fuel and energy CPI indices.
- **Sector-wise Analysis:** Compare CPI trends across Rural, Urban, and Rural + Urban sectors.

## 3. Dataset Description

The project uses monthly Consumer Price Index data covering January 2013 to May 2023.

| Dataset Details | Description |
|---|---|
| Country | India |
| Data Period | January 2013 – May 2023 |
| Frequency | Monthly |
| Sectors | Rural, Urban, Rural + Urban |
| Data Format | Excel |
| Original Dataset | 30 columns |
| Total Records | 372 |

**Note:** CPI represents an index number used to measure changes in the price level of goods and services. It does not represent the actual market price in rupees.

## 4. Data Sources

| Data | Source |
|---|---|
| Consumer Price Index (CPI) Data | MoSPI – Ministry of Statistics and Programme Implementation, Government of India |
| Indian Crude Oil Basket Price Data | PPAC – Petroleum Planning & Analysis Cell, Government of India |

PPAC data was used for the crude oil price correlation analysis with relevant CPI indices.

## 5. Data Dictionary

The dataset contains the following important fields:

| Column Name | Description |
|---|---|
| Sector | Represents Rural, Urban, or Rural + Urban |
| Year | Year of observation |
| Month | Month of observation |
| Cereals and Products | CPI index for cereals and related products |
| Meat and Fish | CPI index for meat and fish |
| Egg | CPI index for eggs |
| Milk and Products | CPI index for milk and related products |
| Oils and Fats | CPI index for oils and fats |
| Fruits | CPI index for fruits |
| Vegetables | CPI index for vegetables |
| Pulses and Products | CPI index for pulses and related products |
| Sugar and Confectionery | CPI index for sugar and confectionery |
| Spices | CPI index for spices |
| Food and Beverages | CPI index for food and beverages |
| Housing | CPI index for housing |
| Fuel and Light | CPI index for fuel and light |
| Health | CPI index for health |
| Transport and Communication | CPI index for transport and communication |
| Education | CPI index for education |
| General Index | Overall CPI index |

Additional fields created during data transformation and analysis:

| Column Name | Description |
|---|---|
| Attribute | Sub-category name |
| Value | Corresponding CPI index value |
| Broader_Category | Grouped category name |
| Corona_Period | COVID period classification |
| YoY Inflation % | Year-on-Year inflation percentage |

## 6. Data Cleaning & Transformation

Data cleaning and transformation were performed using Power Query.

Key activities included:

- Corrected the spelling error `Marcrh` to `March`.
- Removed unnecessary leading and trailing spaces from text fields.
- Replaced non-numeric hyphen values (`-`) in Housing data with blanks.
- Preserved structural missing values in Rural Housing instead of replacing them with zero.
- Checked duplicate records using Sector, Year, and Month.
- Created broader categories to group related CPI sub-categories.
- Unpivoted CPI category columns to create an analysis-ready dataset.
- Created a COVID period classification column.
- Created a Year-on-Year (YoY) Inflation % column.

**Important:** Missing values were not automatically replaced with zero because missing data and zero values have different meanings.

## 7. Analysis Performed

### A. Food Basket Analysis

- Analyzed major food categories such as cereals, vegetables, fruits, pulses, meat, and fish.
- Compared CPI movements across different food categories.
- Examined changes in essential commodity price indices.

### B. Year-on-Year Inflation Analysis

- Calculated YoY inflation percentages.
- Analyzed long-term CPI trends.
- Compared inflation movements across different categories and sectors.
- Identified changes in inflation patterns over the study period.

### C. COVID-19 Impact Analysis

Classified the data into three periods:

- **Before COVID:** Before March 2020.
- **COVID Period:** 2020–2021.
- **After COVID:** After 2021.

Compared CPI movements across these periods to understand changes in food, health, housing, transport, and other categories.

### D. Crude Oil & Energy Correlation Analysis

- Used Indian Crude Oil Basket Price data from PPAC.
- Compared crude oil price movements with relevant domestic CPI indices.
- Examined the relationship between crude oil prices and Fuel & Light CPI.
- Used Excel's `CORREL` function to calculate correlation.

**Correlation interpretation:**

- Positive correlation: Both variables tend to move in the same direction.
- Negative correlation: Variables tend to move in opposite directions.
- Near-zero correlation: Little linear relationship is observed.

Correlation indicates a statistical relationship; it does not prove that crude oil price changes directly cause CPI changes.

### E. Sector-wise Analysis

Compared CPI trends across:

- Rural
- Urban
- Rural + Urban

This helps understand differences in price movements across sectors.

## 8. Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and calculations |
| Power Query | Data cleaning and transformation |
| Pivot Tables | Summarizing and analyzing data |
| Pivot Charts | Visualizing trends and comparisons |
| Excel Formulas | Calculating inflation and correlation |
| Slicers | Interactive data filtering |

## 9. Excel Functions Used

| Function | Purpose |
|---|---|
| SUM | Calculates total values |
| AVERAGE | Calculates average values |
| COUNT | Counts numeric values |
| IF | Applies logical conditions |
| COUNTIF / COUNTIFS | Counts records based on conditions |
| SUMIF / SUMIFS | Calculates totals based on conditions |
| CORREL | Measures the correlation between two variables |

*Only retain functions in this list that are actually used in the final workbook.*

## 10. Key Insights & Findings

The project focuses on identifying:

- Food categories contributing to household inflation pressures.
- Long-term changes in CPI and YoY inflation.
- Differences in inflation trends across Rural and Urban sectors.
- CPI movements during the COVID-19 period.
- The statistical relationship between crude oil prices and domestic fuel and energy indices.

The exact findings and numerical values should be taken from the final Pivot Tables and analysis sheets in the workbook.

## 11. Business Recommendations

Based on the analysis objectives, the following areas can support economic planning:

- Monitor essential food categories to identify inflationary pressure.
- Track YoY inflation trends for long-term price monitoring.
- Compare Rural and Urban inflation patterns when planning policies.
- Monitor fuel and energy CPI alongside crude oil price movements.
- Use historical CPI trends to support budgeting and economic decision-making.

## 12. Project Workflow

1. Collected and reviewed the raw CPI dataset.
2. Imported the data into Power Query.
3. Cleaned and transformed the dataset.
4. Created broader categories and unpivoted the data.
5. Created COVID period and YoY inflation columns.
6. Analyzed data using Pivot Tables.
7. Developed Pivot Charts for trend visualization.
8. Compared crude oil prices with relevant CPI indices using correlation.
9. Prepared findings and recommendations.

## 13. Workbook Structure

The Excel workbook contains sheets for:

- Cover
- Raw Data
- Data Dictionary
- Cleaning Log
- Clean Data
- Broader Category
- Additional analysis and Pivot Table sheets

## 14. Limitations

- The analysis is based on the available historical dataset.
- Missing values were preserved where appropriate.
- Correlation does not establish causation.
- The COVID period comparison shows changes over time but does not independently prove that COVID-19 caused those changes.
- CPI index values should not be interpreted as actual rupee prices.

## 15. Conclusion

This project demonstrates the use of Excel and Power Query for cleaning, transforming, and analyzing India's CPI data.

It combines inflation analysis, food basket analysis, COVID-19 period comparison, sector-wise analysis, and crude oil price correlation to understand historical economic trends and support data-driven decision-making.

---

**Project Type:** Data Analytics | Economic Analysis

**Tools:** Microsoft Excel, Power Query, Pivot Tables, Pivot Charts

**Data Sources:** MoSPI and PPAC, Government of India
