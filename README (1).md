# Is There a U.S. Market for Mexican Used Cooking Oil?

**BUS 32120: Data Analysis in Python and SQL, final project (fall 2026)**
**Team:** Sophie Baimeluj Machado, Carolina Correa de Arruda Silveira, Adalberto Fuentes Martinez

## Target audience and question
An entrepreneur who collects used cooking oil (UCO) in Mexico wants to know whether to invest in exporting it to U.S. biodiesel and renewable diesel producers. We use U.S. government data to answer: how large is U.S. demand for UCO, is it gaining or losing against competing feedstocks, does the U.S. import biofuels and from where, and what drives demand?

## Main findings
- U.S. use of yellow grease (EIA's name for UCO) more than doubled from 2021 to 2024, to about 3.4 million tonnes a year. A 1,000-tonne monthly export would be well under 1% of U.S. use.
- Use fell 30% in 2025, when tallow overtook yellow grease, and is recovering strongly in 2026.
- Demand moves more with crude oil and diesel prices than with soybean oil or corn prices.
- A linear regression based on last month's demand and lagged prices explains monthly demand well; a logistic regression for next month's change in share has sensible coefficients but limited predictive power.

## Files
| File | What it is |
|---|---|
| `01_final_analysis.ipynb` | **Main report**: introduction, data quality checks, EDA, feature engineering, linear and logistic regression, conclusions |
| `02_sql_queries.ipynb` | **SQL deliverable**: 13 commented SQLite queries (joins, window functions, GROUP BY, subqueries) with their outputs |
| `00_download_data.ipynb` | Downloads the raw data from the EIA API and FRED and saves it as CSV (needs a free EIA API key) |
| `data/` | The CSV files used by both notebooks |
| `presentation.pdf` | Slides from the in-class presentation |

## Data sources
- U.S. Energy Information Administration (EIA) Open Data API v2: monthly feedstock inputs to biofuel production, annual biofuel imports by country and exports, monthly WTI crude and Gulf Coast diesel spot prices.
- FRED (Federal Reserve Bank of St. Louis), World Bank global prices: monthly soybean oil (`PSOILUSDM`) and corn (`PMAIZMTUSDM`) prices.

Data through September 2026.

## How to run
1. Install Python 3 with `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` and `statsmodels` (plus `requests` if you run `00_download_data.ipynb`).
2. Open `01_final_analysis.ipynb` or `02_sql_queries.ipynb` in Jupyter and run all cells. Both read the CSV files in `data/`, so no API key is needed.
3. To refresh the data, run `00_download_data.ipynb` first and enter an EIA API key when asked (free at https://www.eia.gov/opendata/).
