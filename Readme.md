# Stock Prediction using Sentiment Analysis

This project predicts stock price trends using an LSTM (Long Short-Term Memory) neural network combined with sentiment analysis of recent financial news articles. The model leverages historical stock data from **Yahoo Finance** and sentiment data from **NewsAPI** to provide a data-driven view of market movements.

---

## Features

- **Stock Price Visualization** — Historical price charts, 100-day and 200-day moving averages.
- **LSTM-Based Prediction** — Predicts future stock trends using deep learning.
- **Sentiment Analysis** — Uses VADER and NewsAPI to gauge market sentiment.
- **Real-Time Insights** — Fetches current stock prices and daily performance.
- **Dark-Themed Visualization** — Custom Matplotlib styling for a polished look.
- **Interactive Interface** — Built with Streamlit for ease of use.

---

## Model Overview

The LSTM model was trained on time-series stock price data to capture temporal dependencies. The sentiment analysis layer adds a qualitative factor by interpreting recent news tone.

**Architecture**:
- LSTM layers for sequential data learning
- Dense layers for output regression
- MinMax scaling for normalization

**Output**:
Predicted closing prices vs actual prices displayed visually.

---

## Tech Stack

- **Python**
- **Streamlit**
- **TensorFlow / Keras**
- **yFinance**
- **VADER Sentiment Analyzer**
- **NewsAPI**

---

## Setup and Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Stock-Prediction-using-Sentimental-Analysis.git
   cd "Stock Prediction using Sentimental Analysis"

## Install dependencies

pip install -r requirements.txt


Add your NewsAPI key

Open senti.py and replace the placeholder:

NEWS_API_KEY = "YOUR_NEWS_API_KEY"


Run the Streamlit app

streamlit run senti.py


## Interact

Enter a stock ticker (e.g., AAPL)

Adjust training size

Click Analyze News Sentiment to view combined predictions