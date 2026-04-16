# Stock Price Prediction with Facebook Prophet

Time series forecasting for multiple stock tickers using Facebook Prophet with seasonality and trend decomposition.

## Model

```
y(t) = g(t) + s(t) + h(t) + e(t)
```

- g(t): Piecewise linear trend
- s(t): Daily, weekly, yearly seasonality
- h(t): Holiday effects
- e(t): Error term

## Tickers Analyzed

| Ticker | Period | Trading Days |
|--------|--------|-------------|
| TSLA | 2010-2023 | ~2,683 |
| TCS | 2004-2023 | ~4,070 |
| S&P 500 (GSPC) | 1927-2023 | ~23,398 |
| BTC-USD | 2014-2023 | ~2,349 |

Forecast horizon: 365 days with uncertainty intervals.

## How to Run

```bash
pip install prophet pandas matplotlib yfinance
jupyter notebook predicting-stock-prices-using-facebook-s-prophet.ipynb
```
