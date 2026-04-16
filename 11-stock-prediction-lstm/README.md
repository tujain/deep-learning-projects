# Stock Price Prediction with LSTM

Multi-day stock price forecasting using a stacked LSTM neural network. Trained on GOOGL historical data to predict 1, 2, and 3 days ahead using a sliding window approach.

## Architecture

```
LSTM(60, return_sequences=True) -> Dropout(0.3) -> LSTM(120) -> Dropout(0.3) -> Dense(20) -> Dense(1)
```

## Details

| Parameter | Value |
|-----------|-------|
| Ticker | GOOGL |
| Window Size | 7 days |
| Prediction Steps | 1, 2, 3 days ahead |
| Epochs | 80 |
| Batch Size | 8 |
| Train/Test Split | 70/30 |
| Scaling | MinMaxScaler (0-1) |

## Sample Predictions (GOOGL)

| Day | Predicted Price |
|-----|----------------|
| Day 1 | $133.61 |
| Day 2 | $131.41 |
| Day 3 | $131.05 |

## How to Run

```bash
pip install tensorflow numpy pandas matplotlib yahoo_fin
jupyter notebook lstm_stock_prediction.ipynb
```
