# Apple Stock Price Prediction using LSTM
 
A small deep learning project that predicts Apple's next-day closing price from the previous 60 trading days, using an LSTM built in TensorFlow/Keras.
 
I built this to actually learn how time-series forecasting works end to end — not just to run a tutorial, but to understand *why* each step matters: why scaling comes before sequencing, why a random train/test split would be cheating, and why a model can look great on paper while still being useless for real trading.
 
---
 
## Why LSTMs for this
 
Stock prices are a sequence — today's price depends on a *pattern* of recent days, not just yesterday's number in isolation. LSTMs are built to hold onto that kind of context over a window of time steps, which makes them a natural (if imperfect) fit for this kind of data.
 
The setup: look at the last **60 trading days** of closing prices, predict the next day's close.
 
---
 
## What's in here
 
- Pulling historical price data with `yfinance`
- Exploratory data analysis on the price series
- Scaling and building sliding-window sequences
- An LSTM model, trained and validated
- Evaluation on a held-out test set
- A harder test: predicting on 2025–2026 data the model never saw during training

 
---
 
## Dataset
 
- **Source:** Yahoo Finance via `yfinance`
- **Stock:** Apple Inc. (AAPL)
- **Training period:** 2015–2024
- **Held-out future test:** 2025–2026
---
 
## Model
 
```
Input (60 days of closing prices)
        │
        ▼
   LSTM (50 units)
        │
        ▼
    Dense (25)
        │
        ▼
    Dense (1)
```
 
- **Loss:** Mean Squared Error
- **Optimizer:** Adam
---
 
## Preprocessing
 
- Used closing price as the sole input feature
- Applied Min-Max scaling
- Built sliding windows of 60 previous days per sample
- Split chronologically (80/20) — no shuffling, since shuffling a time series leaks future information into training
---
 
## Results
 
| | RMSE |
|---|---|
| Test set (2015–2024 split) | ≈ 4.00 |
| Unseen future data (2025–2026) | ≈ 8.72 |
 
The model tracks the overall trend reasonably well, but lags during sharp moves — it reacts to volatility rather than anticipating it. That gap between test-set RMSE and future RMSE is expected and, honestly, the most important number in this whole project: it's a reminder that a model trained on the past doesn't automatically generalize to genuinely new market conditions.
 
![Prediction vs Actual](images/predictions.png)
 
---
 
## What I learned
 
- Why time-series data needs sequential (not random) train/test splits
- Building sliding-window datasets for sequence models
- Feature scaling and why it matters for LSTMs specifically
- How to structure and train an LSTM in TensorFlow/Keras
- Evaluating with RMSE, and what that number does and doesn't tell you
- The real difference between a model that fits history and one that generalizes
---
 
## Where this could go next

### Next upcoming task -- take more features to increase the accuracy
 
- Bring in technical indicators (RSI, MACD, SMA/EMA)
- Try a stacked LSTM or GRU
- Proper hyperparameter tuning instead of hand-picked defaults
- Compare against a Transformer-based approach


---
 
## Running it locally
 
```bash
git clone https://github.com/yourusername/Stock-Price-Predictor.git
cd Stock-Price-Predictor
pip install -r requirements.txt
jupyter notebook
```
 
---
 
## Acknowledgements
 
Built with Yahoo Finance data, TensorFlow/Keras, and scikit-learn.
 
---
 
## License
 
MIT