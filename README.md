# Stock Market Insight Dashboard — Power BI

A Power BI proof-of-concept dashboard for analyzing NIFTY 50 stocks — combining company fundamentals, quarterly financials, and historical price data with a next-day closing price prediction generated from an LSTM model.

## 📊 Overview

This project brings together fundamental and market data for NIFTY 50 companies into a single Power BI report, so users can explore:

- **Company profiles** — sector, industry, market cap, P/E ratio
- **Earnings performance** — revenue, net income, EPS
- **Quarterly financial trends** — quarter-over-quarter revenue/EPS movement
- **Historical price action** — daily OHLC + volume data
- **Next-day price predictions** — generated via an LSTM (Long Short-Term Memory) neural network

## 🗂️ Repository Structure

```
Stock-Market-Insight-Dashboard-Power-BI/
│
├── POC-Stock Market Insight/
│   ├── POC-StockMarketInsightFinal.pbix                        # Main Power BI report
│   ├── merged_nifty_50_historical_data_with_symbols 1.xlsx     # Historical OHLCV price data
│   ├── nifty_50_company_data.csv                                # Company profile data (sector, market cap, P/E)
│   ├── nifty_50_earnings_report.csv                              # Revenue, net income, EPS by company
│   ├── stock_quarterly_financials.csv                            # Quarterly financials by company
│   └── predicted_closing_prices_stock_next_day.csv               # LSTM next-day price predictions
│
└── stockpredictmodel.ipynb    # Jupyter notebook — LSTM model for next-day price prediction
```

## 🧩 Data Sources

| File | Description | Rows |
|---|---|---|
| `nifty_50_company_data.csv` | Symbol, company name, sector, industry, market cap, P/E ratio | 52 |
| `nifty_50_earnings_report.csv` | Symbol, revenue, net income, P/E ratio, EPS | 53 |
| `stock_quarterly_financials.csv` | Symbol, quarter, revenue, net income, P/E ratio, EPS | 212 |
| `predicted_closing_prices_stock_next_day.csv` | Symbol, date, predicted next-day close | 52 |
| `merged_nifty_50_historical_data_with_symbols 1.xlsx` | Daily Date, Open, High, Low, Close, Volume, Dividends, Stock Splits, Symbol | — |

Price data was sourced via the [`yfinance`](https://pypi.org/project/yfinance/) library.

## 🤖 Prediction Model

`stockpredictmodel.ipynb` builds an LSTM-based time series model (TensorFlow/Keras) to forecast next-day closing prices:

1. Downloads historical price data via `yfinance`
2. Scales price data with `MinMaxScaler`
3. Trains an LSTM network (`tensorflow.keras.models.Sequential`) to learn price patterns
4. Outputs next-day closing price predictions, which feed into the Power BI dashboard

> **Note:** This notebook is a work-in-progress POC — the model training/prediction cells aren't fully complete yet. Treat it as a starting point rather than a finished pipeline.

## 📈 Power BI Report

Open `POC-StockMarketInsightFinal.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to explore the dashboard. It combines the CSV/XLSX sources above into visuals covering company fundamentals, earnings, quarterly trends, and predicted vs. historical prices.

## 🛠️ Tech Stack

- **Power BI** — dashboard & data modeling
- **Python** — pandas, numpy, scikit-learn, TensorFlow/Keras, matplotlib, yfinance
- **Jupyter Notebook** — model development

## 🚀 Getting Started

1. Clone this repo:
   ```bash
   git clone https://github.com/sejal2117/Stock-Market-Insight-Dashboard-Power-BI.git
   ```
2. Open the `.pbix` file in Power BI Desktop to view the dashboard.
3. (Optional) To rerun the prediction model:
   ```bash
   pip install pandas numpy scikit-learn tensorflow keras matplotlib yfinance
   jupyter notebook stockpredictmodel.ipynb
   ```

## 📌 Status

Proof of concept — built to demonstrate an end-to-end flow from raw market data → ML-based prediction → BI visualization.

## 👤 Author

**Sejal Yadav**
[GitHub](https://github.com/sejal2117) · [Behance](https://behance.net/sejalyadav17)
