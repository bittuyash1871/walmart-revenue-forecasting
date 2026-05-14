# Walmart Revenue Forecasting with FRED Retail Sales

This project analyzes whether broad U.S. retail-sales data from FRED can help forecast Walmart's quarterly revenue better than a simple Walmart-only baseline.

The core question is practical: if retail sales across the U.S. are rising or falling, does that information help us make a better prediction about Walmart's future revenue?

I completed this project as part of a take-home assessment for an AI Engineer role at YipitData. The emphasis was on analytical judgment: setting up the forecasting problem correctly, avoiding look-ahead bias, comparing against reasonable baselines, and communicating the result in a way a business stakeholder could use.

## Project Summary

FRED publishes monthly U.S. retail-sales data, while Walmart reports revenue quarterly. To compare the two, I converted the monthly FRED series into quarterly values and then compared both series using year-over-year growth.

The main test was whether lagged FRED retail-sales growth could predict Walmart revenue growth better than a naive baseline. I used lagged FRED data because a leading indicator should use information that would have been available before the target quarter is known.

The result was negative: the FRED-based model did **not** beat the best naive baseline in out-of-sample testing.

The best baseline was simple: use last quarter's Walmart year-over-year revenue growth as the prediction for the next quarter. That baseline had a mean absolute error of **0.0185**. The FRED linear model had a mean absolute error of **0.0280**, so the FRED model's error was **51.6% higher** than the baseline.

In short, this specific FRED retail-sales series was not strong enough on its own to improve the Walmart revenue forecast.

## Business Question

The analysis is built around one question:

**Does FRED retail-sales growth add predictive value for Walmart revenue growth beyond what we already know from Walmart's own recent revenue history?**

This framing matters because a signal is only useful if it improves the forecast relative to a simple alternative. A model can look reasonable on its own, but if it does not beat a basic baseline, it is not adding much practical value.

## What I Did

The workflow was:

1. Loaded the FRED retail-sales data and Walmart revenue data.
2. Checked date ranges, missing values, and basic structure of both files.
3. Converted FRED monthly retail sales into quarterly values so the frequency matched Walmart's quarterly reporting.
4. Calculated year-over-year growth for both series to make the comparison scale-independent and reduce seasonality issues.
5. Created lagged FRED features to test whether earlier retail-sales growth could predict later Walmart revenue growth.
6. Built naive baselines, including a baseline based on last quarter's Walmart revenue growth.
7. Trained a simple FRED-based linear regression model.
8. Evaluated the model with walk-forward validation, training only on past data at each step.
9. Compared out-of-sample prediction errors using MAE and RMSE.
10. Ran simple robustness checks around lag choice, model choice, and pandemic sensitivity.
11. Wrote a short memo summarizing the result, caveats, and recommendation.

## Why I Used This Approach

This is a time-series forecasting problem, so the order of the data matters. I avoided random train/test splits because they can mix past and future observations, which would make the evaluation unrealistic.

Instead, I used walk-forward validation. At each step, the model only saw earlier quarters and then predicted the next quarter. This better matches the real forecasting situation: we only get to use information that would have been known at the time.

I also used year-over-year growth instead of raw values. Walmart revenue and FRED retail sales are measured on different scales, so raw values are not directly comparable. Year-over-year growth also helps reduce seasonal patterns, which are important in retail.

## Model Choice

I used linear regression as the main model because the dataset is small and the goal is interpretability. Walmart reports quarterly, so there are only a limited number of observations from 2010 onward. With a dataset this small, more flexible models can easily overfit the past without improving real future predictions.

The purpose of the model was not to maximize complexity. It was to test whether the FRED signal adds value. A simple model is useful here because if the signal is strong, it should show up even in a transparent setup.

I also treated more flexible models as robustness checks rather than the main result. This kept the analysis focused on the business question instead of turning it into a model-selection exercise.

## Key Result

| Model | Mean Absolute Error |
|---|---:|
| Baseline: last quarter Walmart growth | 0.0185 |
| FRED linear model | 0.0280 |

Lower error is better. The FRED model did not beat the baseline.

The FRED model's error was **51.6% higher** than the best naive baseline, meaning the FRED signal made the forecast worse in this setup.

## Interpretation

This result does not prove that retail-sales data is unrelated to Walmart revenue. It only says that this particular FRED series, used by itself with this setup, did not improve the forecast compared with a simple Walmart-only baseline.

That distinction is important. Broad retail-sales data may still contain useful information, but it may be too general to explain Walmart's quarterly revenue movements on its own. Walmart's revenue is affected by company-specific factors, category mix, pricing, grocery exposure, market share, and other signals that are not captured by the broad FRED retail-sales series.

## Main Caveats

A few limitations are worth calling out:

- FRED retail sales measure broad U.S. retail activity, not Walmart-specific sales.
- Walmart's revenue mix differs from the overall retail market, especially because of grocery and essential goods.
- The sample size is small because Walmart reports revenue quarterly.
- The pandemic period likely made the relationship between broad retail activity and company revenue less stable.
- A live forecasting setup would need careful treatment of exact FRED release dates and data revisions.
- The analysis uses a limited set of features, so the result should not be read as a rejection of all macro or retail indicators.

## What Could Improve The Signal

I would be more interested in this type of signal if it consistently beat naive baselines in future out-of-sample quarters.

I would also test:

- more targeted FRED retail categories
- inflation-adjusted retail-sales measures
- multiple lag structures
- Walmart-specific data such as store traffic, grocery trends, e-commerce activity, or market-share indicators
- competitor signals from retailers with similar customer exposure
- separate models for normal periods versus unusual periods such as 2020-2021

## Files

```text
.
├── analysis.ipynb
├── memo.md
├── prompts.md
├── requirements.txt
└── data/
    ├── retail_sales_fred.csv
    └── walmart_revenue.csv
```

- `analysis.ipynb` contains the full workflow: data loading, cleaning, quarterly alignment, feature creation, baselines, modeling, validation, charts, and final result.
- `memo.md` is the short business memo summarizing the answer, evidence, caveats, and recommendation.
- `prompts.md` documents how I used an LLM assistant during the project.
- `requirements.txt` lists the Python packages needed to run the notebook.
- `data/` contains the input CSV files used in the analysis.

## How To Run

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Then open and run:

```text
analysis.ipynb
```

The notebook should run end to end and reproduce the reported results.

## Tools Used

- Python
- pandas
- NumPy
- matplotlib
- scikit-learn
- Jupyter Notebook
