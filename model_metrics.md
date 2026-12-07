# Model Metrics — Dividend Aristocrats Capstone

## Final model

| Item | Value |
| --- | --- |
| Model | Ridge regression with `positive=True` (weights ≥ 0), scikit-learn Pipeline (scaler + Ridge) |
| Alpha | 10 |
| Target | `fwdReturn12m` (forward 12-month total return) |
| Features (8, ranked within month) | `earningsYield_rank`, `fcfYield_rank`, `divYieldTTM_rank`, `divCover_rank`, `divCAGR1y_rank`, `returnOnInvestedCapital_rank`, `interestCoverageRatio_rank`, `mom12_1_rank` |
| Training rows | 6,078 (Feb 2014 – Sep 2022, 104 months) |
| Gap (dropped) | 789 rows (Oct 2022 – Sep 2023) |
| Test rows | 1,620 (Oct 2023 – Sep 2025, 24 months) |
| Saved as | `final_model.joblib` (dict: model, features, target) |

### Coefficients (scaled features)

| Feature | Coefficient | Share of total weight (rounded to nearest whole number) |
| --- | --- | --- |
| Dividend growth (`divCAGR1y_rank`) | 0.0114 | 39% |
| Dividend yield (`divYieldTTM_rank`) | 0.0074 | 25% |
| Free-cash-flow yield (`fcfYield_rank`) | 0.0050 | 17% |
| Dividend cover (`divCover_rank`) | 0.0046 | 16% |
| Return on invested capital (`returnOnInvestedCapital_rank`) | 0.0007 | 2% |
| Earnings yield, interest coverage, momentum | 0.0000 | 0% |
| Intercept | 0.1175 | (training-mean return) |

## Metrics used

- **Rank IC:** within-month Spearman correlation between predicted and actual 12-month return, averaged over months. Measures ranking skill.
- **RMSE:** root mean squared error of the predicted return. Measures level-forecasting skill; compared with a dummy model that always predicts the training mean.
- **R²:** test set only.

## Model comparison: walk-forward cross-validation (training data only)

Four expanding-window folds, each with a 12-month gap: validate on 2019, 2020, 2021, and Jan–Sep 2022. Best setting per model family, ranked by mean rank IC across folds. Target `fwdReturn12m`.

| Model | Features | Best setting | Mean rank IC | Mean RMSE |
| --- | --- | --- | --- | --- |
| **Positive Ridge (final)** | 8 ranked | alpha 10, weights ≥ 0 | **+0.080** | 0.2801 |
| Equal-weight composite | 8 ranked | prior signs | +0.069 | N/A (ranking score) |
| Monotonic HistGB | 8 ranked | 15% leaf, 300 rounds | +0.016 | 0.2826 |
| Dummy (training mean) | none | mean | 0.000 | 0.2795 |
| Ridge | 8 ranked | alpha 1 | −0.005 | 0.2832 |
| Random Forest | 8 ranked | 15% leaf | −0.006 | 0.2803 |
| Extra Trees | 8 ranked | 15% leaf | −0.030 | 0.2800 |
| HistGradientBoosting | 8 raw | 2% leaf, 300 rounds | −0.030 | 0.2900 |

Final model by fold (rank IC): 0.340, 0.020, −0.212, 0.173.

No model beat the dummy's RMSE. The final model was chosen on rank IC among models with dummy-level RMSE.

## Test set results (Oct 2023 – Sep 2025)

| Metric | Final model | Dummy |
| --- | --- | --- |
| Rank IC (mean of 24 months) | +0.0485 | 0 (constant prediction) |
| Months with positive rank IC | 18 of 24 | — |
| Rank IC, test year 1 (Oct 2023 – Sep 2024) | +0.082 | — |
| Rank IC, test year 2 (Oct 2024 – Sep 2025) | +0.015 | — |
| RMSE | 0.2795 | 0.2787 |
| R² | −0.013 | −0.007 |

- Rough standard error of the test rank IC: 0.148 (about 2 independent years), so +0.0485 is about one-third of one standard error.
- Predicted returns, 5th–95th percentile: 9.57% to 13.44% (standard deviation 1.23 points, against 27.78 points for actual returns).
- Equal-weight composite on the test set: rank IC +0.009.

### Same model refit on return in excess of SPY (`excessReturn12m`)

| Metric | Final model | Dummy |
| --- | --- | --- |
| Rank IC | +0.0485 | 0 |
| RMSE | 0.2950 | 0.2942 |
| R² | −0.153 | −0.148 |

Coefficients match the final model to within 0.0001; test predictions correlate 0.99999 with the final model's.

### Actual 12-month return by predicted fifth (all 1,620 test rows pooled)

| Predicted fifth | Rows | Mean | Median |
| --- | --- | --- | --- |
| Q1 (lowest) | 336 | 14.3% | 8.4% |
| Q2 | 320 | 5.1% | 3.8% |
| Q3 | 320 | 5.6% | 5.7% |
| Q4 | 320 | 6.3% | 3.1% |
| Q5 (highest) | 324 | 15.2% | 13.5% |

Q1's high mean comes from 42 rows above +50% (mostly CAH, ALB, CHRW, WMT, NUE).

### Portfolio comparison (average of 24 monthly values)

| Group | Test year 1 | Test year 2 | All 24 months |
| --- | --- | --- | --- |
| Model's top fifth | 13.1% | 16.9% | 15.0% |
| All Aristocrats (equal weight) | 8.1% | 10.4% | 9.3% |
| SPY | 19.9% | 20.4% | 20.1% |

Top fifth beat all Aristocrats in 23 of 24 months and beat SPY in 7 of 24.

## Disclosures

- The test set was first scored on October 29, 2026, after model selection was final, and no modeling choice changed afterwards.
- Treating level prediction as the main goal and ranking as secondary was confirmed after that scoring.
- About 100 settings were tried across seven model families on the same training data.

## Sources

- Finalized walk-forward results: `FMP_Preprocessing.ipynb`, Cell 29.
- Test results: `FMP_Modeling.ipynb`, Cells 2, 5, 7 and 10, and the excess-target check after Cell 2.
- Environment: scikit-learn 1.7.2.
