# Time Series Forecasting: Demand, Energy Load and Stock Price

Three forecasting projects built in Python. Each one asks the same question: **does the model actually beat a simple baseline?** Every notebook tests that on held-out data instead of just plotting a forecast.

## Projects at a glance

| # | Notebook | Data | Question | Main result |
|---|----------|------|----------|-------------|
| 1 | `01_demand_forecasting.ipynb` | Weekly retail sales, 76 stores, 28 SKUs (150,150 rows, 2011-2013) | How many units will the chain sell in the next 26 weeks? | Best model ARIMA(2,0,2): 8.5% error, barely better than the plain average (8.7%). Holt-Winters and Prophet did not help. |
| 2 | `02_energy_load_forecasting.ipynb` | Hourly electricity load, Italy, 2016 | Can I forecast the next 24 hours? Does a seasonal model matter? | Plain ARIMA: 14.2% error. SARIMA with a 24-hour cycle: 8.6%. Copying the same hours from last week: 7.5%, the best. |
| 3 | `03_tesla_prophet_check.ipynb` | Daily Tesla share price, 2010-2017 | Does Prophet beat "the price stays flat" over a year? | No. Prophet: 13.2% error, flat baseline: 9.1%. |

Errors are MAPE (average % difference from actual).

## What I learned
- **Always build a baseline first.** In two of the three projects, the simplest method was as good as or better than the "real" model.
- **Seasonality matters.** The seasonal model cut the energy forecast error from 14.2% to 8.6%, but a plain stationarity test (ADF) would not have warned me.
- **A forecast chart is not a result.** Without a train/test split there is no way to know if the model is any good.
- **A failed experiment is still useful.** In notebook 1, adding promotion data to ARIMA made forecasts worse. I kept it in and noted it.

## Methods used
Train/test split in time order, rolling-origin evaluation (notebook 2), stationarity tests (ADF), ACF plots, seasonal decomposition, Holt-Winters, ARIMA, SARIMA, Prophet, RMSE and MAPE.

## Data cleaning notes
- **Demand:** one missing price filled with the SKU median. Raw week dates shift from Monday to Tuesday in March 2012, so I resample to a clean weekly index.
- **Energy:** 72 missing load hours (24-27 Nov 2016) filled with the same hour one week earlier.
- **Tesla:** no missing values. Data ends March 2017, so it is for method comparison only.

## Limitations
- Demand is forecast as one chain-wide total, not per store or SKU.
- The demand data covers only 2.5 years, which is too short to test yearly seasonality well.
- The energy test covers 15 days in December, not the full year, and does not use temperature or holiday data.
- Nothing here should be used for trading.

## Project structure
```
time-series-forecasting/
├── README.md
├── requirements.txt
├── data/
│   ├── demand.csv
│   ├── TimeSeries_TotalSolarGen_and_Load_IT_2016.csv
│   └── Tesla.csv
└── notebooks/
    ├── 01_demand_forecasting.ipynb
    ├── 02_energy_load_forecasting.ipynb
    └── 03_tesla_prophet_check.ipynb
```

## How to run
```bash
git clone https://github.com/DEV-MANUS-027/time-series-forecasting.git
cd time-series-forecasting
pip install -r requirements.txt
jupyter notebook notebooks/
```
Run the notebooks from inside the `notebooks/` folder, because the data paths are relative (`../data/...`). Notebook 2 takes about a minute to run.

## Author
Satendra Manjhi | [LinkedIn](https://www.linkedin.com/in/satendra-manjhi-ab314230a) | [GitHub](https://github.com/DEV-MANUS-027)
