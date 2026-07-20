## 📊 Results

The model was evaluated on both a held-out test set and completely unseen future data to assess its ability to generalize.

| Metric | Value |
|---------|------:|
| Training Period | 2015 – 2024 |
| Future Evaluation Period | 2025 – 2026 |
| Input Window Size | 60 Trading Days |
| Test RMSE | **4.00** |
| Future RMSE | **8.72** |

### Prediction Performance

The LSTM successfully learned the overall trend of Apple's stock price and produced smooth predictions that closely followed the actual market movement.

Key observations:

- ✅ Accurately captures long-term upward and downward trends.
- ✅ Generalizes well to completely unseen future data.
- ✅ Produces stable predictions with relatively low error.
- ⚠️ Tends to smooth sharp price movements and reacts with a slight lag during periods of high market volatility.

### Prediction Visualization

![Prediction Graph](images/predictions.png)

*Comparison of actual closing prices (blue) and LSTM predictions (orange) on unseen future data.*