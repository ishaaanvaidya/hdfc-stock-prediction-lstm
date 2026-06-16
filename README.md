# HDFC Bank Stock Price Prediction using BiLSTM

## Overview

This project predicts HDFC Bank stock prices using a Bidirectional LSTM (BiLSTM) neural network.

The workflow includes:

- Data preprocessing
- Feature engineering
- Technical indicators (RSI, MACD, Bollinger Bands)
- Sequence generation
- Deep learning with TensorFlow/Keras
- Future stock price prediction

## Technologies Used

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-Learn
- Statsmodels
- Plotly
- yfinance

## Project Structure

```text
hdfc-stock-prediction-lstm/
├── data/
├── images/
├── notebooks/
│   └── LSTM_HDFC.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Model

Bidirectional LSTM Network

Features used include:

- Open
- High
- Low
- Close
- Volume
- Moving Averages
- RSI
- MACD
- Bollinger Bands
- Lag Features

## Results

The model was evaluated using:

- RMSE
- MAE
- R² Score

## Data Source

Historical stock data was obtained using Yahoo Finance through the yfinance Python library.