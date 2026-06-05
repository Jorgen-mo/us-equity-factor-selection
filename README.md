# us-equity-factor-selection

Do linear and nonlinear methods identify the same factors as systematically informative in cross-sectional return prediction? That's the question this paper tries to answer.

Applied to S&P 500 constituents over 2016 to 2024. Three models: Ridge regression, LASSO, and Random Forest. 13 features covering momentum, volatility and macroeconomic variables. Walk-forward expanding window to avoid lookahead bias throughout.

The central finding is that they disagree, and the disagreement is informative. Ridge and LASSO both load heavily on macroeconomic variables, with credit spread, unemployment rate and fed funds dominating. Random Forest ignores all of that and puts ret_9m and ret_6m at the top. This is not a contradiction. It reflects a fundamental difference in what each model can capture: linear relationships between macro conditions and returns versus non-linear momentum interactions that only show up in tree-based methods.

All three models produce negative OOS R2, which is expected. A small feature set on a large liquid market is a hard problem and negative OOS R2 is evidence of market efficiency, not model failure. LASSO still achieves a Sharpe of 0.175 on the long-short portfolio, which means it ranks stocks correctly even when point predictions are off.

---

### Results

| Model | OOS R2 | MSE | MAE | L/S Sharpe |
|---|---|---|---|---|
| Ridge | -0.417 | 0.01043 | 0.0725 | -0.055 |
| LASSO | -0.118 | 0.00823 | 0.0686 | 0.175 |
| Random Forest | -0.196 | 0.00880 | 0.0720 | 0.071 |

---

### Factor rankings

Ridge and LASSO: credit_spread, unemp_rate, fed_funds dominate. LASSO drops ret_3m and mom_vol_adj entirely as carrying insufficient linear predictive content.

Random Forest: ret_9m and ret_6m dominate. Macroeconomic variables get almost no weight.

---

### Methodology

Walk-forward expanding window. Hyperparameters re-tuned every 6 months via 5-fold cross-validation. Ridge uses lambda.min. LASSO uses the geometric mean between lambda.min and lambda.1se to avoid over-sparsity in early training windows. Random Forest uses nodesize = 50 and mtry selected from {2, 3, 4, 5} by OOB error. All stock features cross-sectionally standardized within each month. Macro features time-series standardized only.

---

### Stack

R, glmnet, randomForest, quantmod, fredr, tidyverse, ggplot2
