# Prompt Log

## Purpose

This file summarizes how I used an LLM assistant during the take-home exercise. I used it to clarify the forecasting setup, pressure-test modeling choices, and review the communication of the final result.

## Prompts Used

### 1. Forecasting Setup

Help me frame this as a forecasting problem. The customer wants to know whether FRED monthly retail sales can act as a leading indicator for Walmart quarterly revenue. What target, features, baseline, and evaluation setup should I define before modeling?

### 2. Time-Series Alignment

I have monthly FRED retail-sales data and quarterly Walmart revenue data. What are the main risks when aligning these two time series, especially around fiscal quarters, year-over-year growth, and release timing?

### 3. Baseline Choice

What naive baselines would be appropriate for this problem? I want baselines that are simple, realistic, and hard enough that a FRED-based model has to add real value.

### 4. Look-Ahead Bias

For this dataset, should I use same-quarter FRED growth or lagged FRED growth to predict Walmart revenue growth? Please explain the look-ahead bias risk and how to structure the lagged features.

### 5. Walk-Forward Validation

Design a walk-forward validation approach for this quarterly time-series forecasting problem. I want to avoid random train/test splits and make the evaluation closer to a real forecasting setup.

### 6. Modeling Plan Review

Review this modeling plan: convert FRED monthly data to quarterly, calculate year-over-year growth for both series, create lagged FRED features, compare against naive baselines, and evaluate using MAE/RMSE in a walk-forward test. What assumptions or failure modes should I call out?

### 7. Model Complexity

Given the small number of quarterly observations, what model complexity is appropriate? Compare linear regression, ridge regression, and more flexible models such as random forest in terms of interpretability, overfitting risk, and usefulness for this specific question.

### 8. Result Interpretation

Help me interpret this result for a portfolio-manager audience: the best naive baseline MAE is 0.0185, while the FRED linear model MAE is 0.0280. How should I state the conclusion without overstating it?

### 9. Robustness Checks

What robustness checks would strengthen the analysis without turning the take-home into an overly complicated modeling exercise? Consider pandemic sensitivity, alternate lags, and alternate baselines.

### 10. Memo Review

Review my memo for clarity and technical accuracy. Make sure it answers whether FRED beats the baseline, by how much, what the main concerns are, and what evidence would change the conclusion.

## Short Note

I used the assistant to help frame the forecasting problem, identify evaluation risks, and pressure-test the modeling choices. The most useful help was around avoiding look-ahead bias, choosing realistic baselines, and structuring the walk-forward validation.

I verified the analysis by inspecting the intermediate data tables, checking that the FRED features were lagged, comparing the model only on out-of-sample predictions, and making sure the memo matched the actual error metrics. I did not treat the assistant's answer as the result; the final recommendation came from the notebook outputs.
