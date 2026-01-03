# 📈 2026 AI Stock Forecasting Pipeline
An end-to-end data engineering and machine learning project that fetches real-time 2026 stock market data, stores it in a high-performance **DuckDB** database, and generates AI-driven price forecasts using **Facebook Prophet**.

## 🚀 Features
- **Live Data Ingestion:** Fetches real-time market data for WMT, AMZN, and TGT using `yfinance`.
- **DuckDB Integration:** Efficiently manages and queries large datasets locally with DuckDB.
- **AI Forecasting:** Uses **Prophet** to predict future stock prices, handling 2026 seasonality and trends.
- **Interactive Visuals:** Generates interactive **Plotly Express** HTML charts.
- **BI Ready:** Exports cleaned, merged data for **Tableau** and **PowerBI** visualization.

## 🛠️ Tech Stack
- **Language:** Python 3.14+
- **Database:** [DuckDB](duckdb.org)
- **AI/ML:** [Facebook Prophet](facebook.github.io)
- **Data:** Pandas, YFinance
- **Visualization:** Plotly Express, Tableau

## 📁 Project Structure
```text
├── main.py                 # Data fetching, DuckDB storage, and merging logic
├── forecast_engine.py      # AI Model training and forecast generation
├── requirements.txt        # Python dependencies
├── stocks_2026.duckdb      # Local persistent database (ignored by git)
├── forecast_results_2026.csv # Final dataset for Tableau/BI
└── exports/                # Interactive HTML charts (WMT, AMZN, TGT)
