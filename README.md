Stock Risk Classifier
This project uses an LSTM neural network to classify stock market risk levels (Low, Medium, High) based on the past 30 days of stock price and technical indicator data.

Project Overview
- Predicts whether a stock’s 30-day forward return falls into a Low, Medium, or High risk category.
- Data source: Yahoo Finance (yfinance).
- Features: RSI, MACD, ATR, Bollinger Bands, moving averages, momentum, volatility, OBV.
- Model: Multi-layer LSTM with Dropout and Dense softmax output.

Results:
Training accuracy: ~88%
Test accuracy: ~83%

Note: In this first version, data was shuffled before splitting. This means test accuracy reflects random holdout performance, not strict time series forecasting. Future iterations will use a chronological split.
