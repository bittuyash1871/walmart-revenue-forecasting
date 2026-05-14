# Memo: FRED Retail Sales and Walmart Revenue

## Bottom Line

I tested whether the FRED monthly retail-sales series helps predict Walmart's quarterly revenue better than a simple baseline. Based on this analysis, I would not use it as a standalone leading indicator.

The best baseline was very simple: use last quarter's Walmart year-over-year revenue growth as the prediction for the next quarter. That baseline had a mean absolute error of **0.0185**. The FRED linear model had a mean absolute error of **0.0280**, meaning its error was **51.6% higher** than the baseline.

So in this setup, adding the FRED retail-sales signal made the forecast worse, not better.

## What I Did

I started by converting the monthly FRED data into quarterly data so it could be compared with Walmart's quarterly revenue. I then calculated year-over-year growth for both series, rather than comparing raw values, since FRED retail sales and Walmart revenue are on very different scales.

For the forecast test, I used lagged FRED retail-sales growth to predict Walmart revenue growth. I used the lag because the customer is asking about a leading indicator, and I wanted to avoid using information that would not have been available at the time of prediction.

I evaluated the model with a walk-forward test. At each step, the model was trained only on earlier quarters and then used to predict the next quarter. This is closer to how the signal would be used in practice than fitting one model on the full history.

## Results

| Model | Mean Absolute Error |
|---|---:|
| Baseline: last quarter Walmart growth | 0.0185 |
| FRED linear model | 0.0280 |

Lower error is better. The FRED model did not beat the baseline.

## How I Read This

I do not think this proves that retail-sales data is useless for Walmart. It only says that this particular FRED series, used by itself in this simple setup, did not improve the forecast.

That is still important. If the signal cannot beat a basic Walmart-only baseline, I would be careful about putting weight on it.

## Concerns

A few things make me cautious about the result:

- FRED retail sales are broad U.S. retail data, not Walmart-specific data.
- Walmart's mix is different from overall retail, especially because of grocery and essential goods.
- There are not many observations because Walmart reports quarterly.
- The pandemic period likely made the relationship less stable.
- In a production setting, I would want to check exact FRED release dates and data revisions more carefully.

## What Would Change My Mind

I would be more willing to use the signal if it beat simple baselines consistently in future out-of-sample tests. I would also want to test more targeted retail series, inflation-adjusted retail sales, multiple lags, and Walmart-specific signals such as store traffic, grocery trends, or competitor data.

## Recommendation

I would not use this FRED retail-sales series alone to forecast Walmart revenue. It may still be useful as one feature in a larger model, but this analysis does not give enough evidence to rely on it by itself.
