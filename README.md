# ARIMA and GARCH Modeling of S&P 500 Returns

This repository contains my PSTAT 174 final project analyzing five years of daily S&P 500 closing index values. The project uses daily log returns to compare simple ARIMA/ARMA mean models and then fits a GARCH(1,1) model to study time-varying volatility.

## Project Files

- `sp500_arima_garch_report.Rmd` - main R Markdown report
- `sp500_arima_garch_report.pdf` - rendered final report
- `data/SP500.csv` - daily S&P 500 closing values used in the analysis
- `figures/` - figures generated while rendering the report

## Methods

The report focuses on two time-series methods:

1. **ARIMA / Box-Jenkins modeling**
   - Uses daily log returns instead of raw price levels
   - Compares simple ARMA models using AICc
   - Selects ARIMA(0,0,0) for returns, corresponding to ARIMA(0,1,0) with drift for log prices

2. **GARCH modeling**
   - Uses GARCH(1,1) with Student-t errors
   - Models changing volatility in daily returns
   - Reports volatility persistence through `alpha1 + beta1`

## Data

The dataset is `SP500.csv`, with columns:

- `observation_date`
- `SP500`

The data are daily market-close S&P 500 index values from FRED, sourced from S&P Dow Jones Indices LLC. The series is an index level and does not include dividends.

## Reproducing the Report

Open `sp500_arima_garch_report.Rmd` in RStudio and knit to PDF, or run:

```r
rmarkdown::render("sp500_arima_garch_report.Rmd")
```

Required R packages:

```r
install.packages(c(
  "ggplot2",
  "dplyr",
  "readr",
  "forecast",
  "tseries",
  "rugarch",
  "rmarkdown"
))
```

## Main Conclusion

The S&P 500 price level is nonstationary, so daily log returns are used for modeling. The ARIMA analysis finds little short-run mean predictability in returns. The GARCH model is more useful for describing volatility clustering and persistent changes in risk over time.
