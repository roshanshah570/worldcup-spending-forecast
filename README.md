# Did the 2026 World Cup Boost Restaurant and Hotel Spending in US Host Cities?

I forecast what restaurant and hotel spending would have looked like in 9 US cities without the tournament, then compared those forecasts with actual June and July 2026 data.

**Result: no detectable boost.** Host cities finished 7.4 percentage points below their forecasts and non-host cities finished 5.1 below. The estimated World Cup effect is **−2.2 points**, which is within normal city-to-city variation (p = 0.44).

![Actual vs. forecast spending for host and non-host cities](outputs/results_figures/host_vs_control_actual_vs_baseline.png)

**Tools:** Python, pandas, statsmodels, pmdarima, scikit-learn, Matplotlib, Seaborn, Jupyter

**Methods:** SARIMA forecasting, walk-forward validation, difference-in-differences, permutation testing, placebo testing

## Results

| Measure (June–July 2026) | Value |
|---|---|
| Host cities vs. forecast | −7.4 pts |
| Non-host cities vs. forecast | −5.1 pts |
| **Estimated World Cup effect** (host minus non-host) | **−2.2 pts** |
| Permutation test p-value | 0.44 |
| Same method on summer 2025, with no World Cup | +1.8 pts |

*Values are rounded, so the difference may not match exactly.*

- **Every city came in below its forecast.** Because non-host cities fell too, the drop can't be credited to the tournament alone.
- **The host vs. non-host gap is not unusual.** Of the 126 ways to split these cities into groups of 5 and 4, 55 give a gap at least as large.
- **The method finds similar gaps in a normal year.** Summer 2025 produced a gap of similar size in the opposite direction.
- **Kansas City (−14.0) and Boston (−10.7) fell furthest below forecast.** Los Angeles (−2.9) came closest.

![Average gap between actual and forecast spending by city](outputs/results_figures/city_deviation.png)

## Approach

| Group | Cities |
|---|---|
| Host | Atlanta, Boston, Dallas, Kansas City, Los Angeles |
| Non-host (control) | Austin, Charlotte, Chicago, Denver |

1. **Prepare the data.** Filter monthly card spending to 9 cities, starting in January 2022 to avoid the COVID-era distortion.
2. **Forecast a summer without the World Cup.** Fit a separate SARIMA model for each city, using only data through May 2026.
3. **Validate the models.** Test each city on two 12-month holdout windows, always training on earlier data only.
4. **Estimate the effect.** Subtract the non-host gap from the host gap, which removes changes that affected both groups.
5. **Test the result.** Compare it with every possible city grouping and with summer 2025.

### Model accuracy

Average error (RMSE) was 4.7 percentage points. The models beat a "same as last month" forecast in 12 of 18 tests, with an average MASE of 0.87 (below 1 is better than that simple forecast).

I first used MAPE, but switched to MASE because many values are close to zero, which pushed MAPE above 900% even when the actual errors were small.

## Limitations

- **Small sample:** with 9 cities and 2 months, an effect smaller than about 5 points would be hard to detect.
- **Less reliable host forecasts:** average MASE was 0.94 for host cities and 0.79 for non-host cities. Atlanta and Kansas City were among the weakest.
- **Monthly, city-wide data:** short spikes on match days or near stadiums could be averaged out.
- **Provisional data:** July 2026 figures may be revised.

**Next steps:** repeat the analysis with weekly data, and test total spending to see whether visitors spent in other categories.

## Repository

| Path | Contents |
|---|---|
| [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb) | Data cleaning and exploration |
| [`notebooks/02_modeling.ipynb`](notebooks/02_modeling.ipynb) | SARIMA model for each city |
| [`notebooks/03_model_evaluation.ipynb`](notebooks/03_model_evaluation.ipynb) | Walk-forward validation |
| [`notebooks/04_quantifying_results.ipynb`](notebooks/04_quantifying_results.ipynb) | World Cup effect and significance tests (**start here**) |
| `data/` | Raw and cleaned data |
| `outputs/` | Charts and result tables |

## Requirements

Tested with Python 3.13 and these package versions:

| Package | Version | Used for |
|---|---|---|
| pandas | 3.1.2 | Data cleaning |
| numpy | 2.5.5 | Calculations |
| statsmodels | 0.15.0 | SARIMA models |
| pmdarima | 2.1.1 | Automatic model selection |
| scikit-learn | 1.10.0 | Validation splits and error metrics |
| matplotlib | 3.11.2 | Charts |
| seaborn | 0.13.2 | Charts |
| jupyter | 1.1.1 | Running the notebooks |

## Run it yourself

```bash
git clone https://github.com/roshanshah570/worldcup-spending-forecast.git
cd worldcup-spending-forecast
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels pmdarima jupyter
jupyter notebook notebooks/04_quantifying_results.ipynb
```

Notebook 4 reads the raw data directly, so it runs on its own. Results may shift slightly with different package versions.

## Data source

[Opportunity Insights Economic Tracker](https://economictracker.org): Chetty, Friedman, Stepner, and the Opportunity Insights Team (QJE 2023). Spending is measured as the change from January 2020 levels.
