# Australian Wholesale Electricity Price Dashboard

This project analyses Australian National Electricity Market (NEM) weekly wholesale electricity spot prices using Australian Energy Regulator (AER) regional spot price data.

The project was built as an end-to-end analyst workflow, connecting data cleaning, SQL querying, Excel validation, and Power BI dashboarding.

## Project Objective

The goal was to build a complete analytics workflow using:

- Excel Power Query for data cleaning and reshaping
- SQLite and SQL for structured querying
- Excel for validation, pivot analysis, and summary metrics
- Power BI and DAX for dashboard reporting

## Data Source

Australian Energy Regulator (AER) weekly volume-weighted average spot price data by NEM region.

The dataset includes weekly regional spot prices for:

- New South Wales
- Queensland
- South Australia
- Tasmania
- Victoria

Note: 2025 reflects partial-year observations based on the available data.

## Workflow

1. Imported raw AER CSV data
2. Cleaned and reshaped the data using Power Query in Excel
3. Converted wide-format regional price columns into a long-format analysis table
4. Loaded the cleaned data into SQLite
5. Used SQL to generate analytical outputs for regional averages, yearly trends, volatility, and price spikes
6. Built an Excel analysis workbook with pivot tables and summary metrics
7. Built an interactive Power BI dashboard using DAX measures and slicers

## Tools Used

- Excel
- Power Query
- SQLite
- SQL
- Power BI
- DAX

## Key Insights

- South Australia had the highest average weekly spot price across the dataset.
- Victoria recorded the highest weekly price spike at $1,019/MWh.
- Victoria and South Australia showed the widest price ranges.
- 2022 stood out as a major high-price period across multiple NEM regions.
- 2025 should be interpreted carefully because it reflects partial-year data.

## Dashboard Pages

### 1. Market Overview

Summary cards and yearly regional spot price trends.

![Market Overview](images/market_overview.png)

### 2. Regional Comparison

Regional average prices, yearly trends, and a year-by-region matrix.

![Regional Comparison](images/regional_comparison.png)

### 3. Volatility & Price Spikes

Regional price ranges, highest weekly prices, and the top weekly price spike events.

![Volatility and Price Spikes](images/volatility_price_spikes.png)

## Project Structure

```text
electricity-market-dashboard/
├── data_raw/
├── data_clean/
├── excel/
├── images/
├── powerbi/
├── sql/
└── README.md