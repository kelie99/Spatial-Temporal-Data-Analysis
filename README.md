# Spatial-Temporal-Data-Analysis

A collection of R notebooks exploring spatial and spatio-temporal statistical methods, from classical spatial regression and kriging to spatio-temporal variogram model selection and forecasting.

## Contents

### 1. `spatial_regression_boston_files/` — Spatial Analysis of the Boston Housing Data

**File:** `spatial_regression_boston.qmd`

A Quarto notebook analyzing the corrected Boston housing dataset (`spData::boston`), with the log-transformed corrected median home value (`log(CMEDV)`) as the response.

Workflow:
- **Exploratory analysis** — spatial distribution of housing values and their log-scale histogram.
- **OLS baseline** — a linear model of `log(CMEDV)` on structural and neighborhood covariates (crime rate, zoning, industry, Charles River proximity, NOX, rooms, age, distance to employment centers, highway access, tax rate, pupil-teacher ratio, and socioeconomic status).
- **Residual diagnostics** — mapping OLS residuals and running Moran's I to test for leftover spatial autocorrelation.
- **Empirical & directional variograms** — characterizing spatial dependence in the residuals, including a check for anisotropy.
- **Variogram model fitting** — fitting an exponential variogram model to the empirical residual variogram.
- **Spatial econometric models** — comparing OLS against maximum-likelihood spatial lag (`lagsarlm`) and spatial error (`errorsarlm`) models via AIC.
- **Kriging** — producing a predicted surface for `log(CMEDV)` over a spatial grid, with 5-fold cross-validation (ME, RMSE).

**Key finding:** OLS residuals retain significant spatial autocorrelation; spatial lag/error models improve on OLS by AIC, and the fitted variogram supports a kriged prediction surface with cross-validated error metrics.

### 2. `spatio-temp_variogram_model_selection/` — Spatio-Temporal Modeling with Variogram Comparison

**File:** `NEON_spatio_temporal_analysis.Rmd`

An R Markdown notebook covering two applications of spatio-temporal analysis:

**a. NEON phenology data** (EFI NEON Forecasting Challenge)
- Visualizing time series of the green chromatic coordinate (`gcc_90`) across field sites.
- Mapping site locations and observed values across the continental US.
- Animating spatial patterns over time (`gganimate`).
- Summarizing spatial (by latitude/longitude) and temporal (by day-of-year, faceted by year) averages.

**b. NOAA maximum temperature data** (July 1993)
- Constructing an empirical spatio-temporal variogram from an `STFDF` object, with a fixed latitude effect.
- Fitting and comparing five spatio-temporal variogram models:
  - Separable (Exponential space / Exponential time)
  - Metric (joint exponential with spatio-temporal anisotropy scaling)
  - Matern separable (Matern space / Matern time)
  - Hybrid Matern-space / Exponential-time
  - Hybrid Exponential-space / Matern-time
- **Model selection by MSE** — the separable exponential model achieves the lowest MSE, suggesting the extra flexibility of the Matern smoothness parameter isn't needed for this dataset, and that a parsimonious, independent space/time structure best describes daily temperature fluctuations.
- **Spatio-temporal kriging** (`krigeST`) — predicting max temperature over a spatial/temporal grid for July 1993, with predictions and standard errors visualized via `stplot`.

Data files: `july-max-temp.RDS`, `phenology-sites.csv`, `phenology-targets.csv.gz`.

## Requirements

These notebooks use R with the following packages:

\```
sf, sp, spData, spdep, spatialreg, gstat, dplyr, ggplot2, broom,
RColorBrewer, gganimate, ggmap, mgcv, spacetime, tidyverse
\```

## Acknowledgements

The spatio-temporal NEON/NOAA analysis is based on original material by Toryn L. J. Schafer and Christopher K. Wikle (2024), from the [EFI NEON Forecasting Challenge](https://github.com/eco4cast/neon4cast-targets/) and the [Statistical Methods Seminar Series](https://github.com/eco4cast/Statistical-Methods-Seminar-Series/tree/main/wikle-schafer_spacetime).
