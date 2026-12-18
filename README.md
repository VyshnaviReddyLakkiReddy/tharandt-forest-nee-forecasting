# Tharandt Forest NEE Forecasting

A time-series analysis of half-hourly environmental observations from the Tharandt Forest site, with daily Net Ecosystem Exchange (NEE) aggregation, exploratory analysis, and a comparison of statistical and machine-learning approaches.

> **Project context:** MSc Data Science and Analytics dissertation project, Maynooth University (2025–2026). The dissertation PDF is included in `reports/`.

## Project overview

The notebook assesses data quality, examines seasonal and diurnal patterns, aggregates observations to daily values, and evaluates four approaches against a time-ordered 2024 holdout: linear regression, LightGBM, exponential smoothing (ETS), and random forest. Residual diagnostics include distribution checks, autocorrelation plots, and Ljung–Box tests.

The saved notebook reports LightGBM as the strongest model in its comparison (R² 0.819, RMSE 0.864, MAE 0.600). These are the notebook’s recorded results; rerunning the analysis may produce small differences across library versions.

### Evaluation context and limitations

This is an exploratory holdout comparison, not a production forecasting system. The machine-learning models use lagged observed NEE values and weather covariates from the test period, while ETS forecasts the test horizon from its training series. As a result, the models do not have identical information at prediction time, so their scores should not be read as a strictly like-for-like deployment benchmark. A production evaluation should define a consistent forecast horizon and information set, then use a rolling-origin validation design. The analysis also excludes 2020 after the dissertation’s data-quality review identified potential instrument-related issues; this is a project decision and not an independent verification of the cause.

## Repository structure

```text
data/
├── raw/tharandt_forest.rds                # ICOS source data supplied for this project
└── processed/nee_cleaned_dataset.xlsx     # cleaned half-hourly data
notebooks/NEE_Forecasting_Analysis.ipynb   # complete analysis and model comparison
reports/
├── Dissertation.pdf                       # MSc dissertation
├── NEE_Forecasting_Analysis.html          # static notebook export
└── figures/                               # generated when the notebook runs
requirements.txt
```

## Run the notebook

Python 3.10 or later is recommended. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/NEE_Forecasting_Analysis.ipynb` and choose **Run All**. The notebook reads the included RDS file and writes figures to `reports/figures/`. To run it in JupyterLab instead, install `jupyterlab` and launch `jupyter lab`.

## Data and attribution

The source data is from the ICOS Tharandt site. The ICOS data portal provides the source product under CC BY 4.0; this project’s cleaned spreadsheet and RDS file should retain the source attribution. See [the ICOS dataset record](https://hdl.handle.net/11676/4YH35GKLSuCyXHltFaGltLDK) and [ICOS data licence](https://www.icos-cp.eu/data-services/data-portal/data-licence). The supplied dataset is a project extract covering the analysis period; it is not the full portal product.

**Suggested citation:** Bernhofer, C., Eichelmann, U., Gruenwald, T., Hehn, M., Mauder, M., Moderow, U., & Prasse, H. (2024). *ETC L2 Fluxes from Tharandt, 2019-12-31–2024-10-20*. ICOS RI. https://hdl.handle.net/11676/4YH35GKLSuCyXHltFaGltLDK

## Author

**Vyshnavi Reddy Lakki Reddy** · MSc Data Science and Analytics

