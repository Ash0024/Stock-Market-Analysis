# Stock Market Analysis Dashboard

## Project Overview

This project analyzes stock performance across five tickers to surface volatility, valuation, dividend, and buy/sell signal trends. It is built as an interactive Power BI dashboard with year and ticker-level filtering.

**Period:** Completed during my Data Analyst internship at Aivariant (Nov 2025 – May 2026)

## Dataset

- Synthetic stock dataset with **50,000 rows** across **five tickers** and **20 columns**.
- Fields include ticker, price, volume, beta, dividend, P/E ratio, market cap, 52-week range, RSI (14-day) and MACD.

## Tools Used

| Tool        | Used for                                                                 |
| ----------- | ------------------------------------------------------------------------ |
| Power Query | Data cleaning: setting data types on 20 columns and correcting one value |
| DAX         | Measures and a calculated column for the BUY signal                      |
| Power BI    | Data model and interactive dashboard                                     |

## My Process

1. **Data preparation:** Cleaned the dataset in Power Query by setting data types on all 20 columns and correcting one value.
2. **Data modeling:** Loaded the cleaned data into Power BI and modeled it for analysis.
3. **DAX measures:** Wrote measures for average daily volume, beta, dividend, P/E ratio, market cap, and 52-week high/low.
4. **BUY signal:** Added a calculated column that flags a record as **BUY** when **RSI (14-day) ≤ 45** and **MACD > 0**. The rule flagged **9,400 of 50,000 records (18.8%)**.
5. **Dashboard:** Designed 7 visuals and added Year and Ticker slicers so the whole dashboard filters interactively.

> The BUY rule is a simple screening filter built on two indicators. It has not been back-tested and is not a trading recommendation.

## Key Features

- **Average Daily Volume**: headline KPI card
- **Most Volatile Stocks**: scatter chart plotting ticker against beta
- **Highest & Lowest Dividend**: treemap by ticker
- **Highest & Lowest P/E Ratios**: comparative bar chart
- **Highest Market Cap**: column chart ranking tickers
- **52-Week High/Low Range**: per-ticker chart
- **Buy vs. Sell Signal Split**: donut chart by ticker
- Interactive Year and Ticker slicers filtering the whole dashboard

## My Contribution

Built the full data model, all DAX measures, and all visuals on the dashboard.

## Dashboard Preview

[![Dashboard Overview](https://github.com/Ash0024/Stock-Market-Analysis/raw/main/Screenshots/Stock%20Market%20Dashboard.png)](https://github.com/Ash0024/Stock-Market-Analysis/raw/main/Screenshots/Stock%20Market%20Dashboard.png)

## Repository Structure

```
Power BI/       Power BI dashboard file
Screenshots/    Dashboard image
```
