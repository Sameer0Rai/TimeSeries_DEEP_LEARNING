# Time Series Forecasting using Custom GRU (UCS761)

## Overview
This project implements a time-series forecasting pipeline from scratch, focusing on understanding how sequence models learn from temporal data.

## Dataset
Electricity Production dataset (time series data)

## Models Implemented
- MLP (baseline, no sequence awareness)
- Custom GRU (implemented from scratch)
- LSTM (for comparison)
- Transformer (for comparison)

## Key Concepts
- Sliding window sequence generation
- Temporal dependency learning
- Multi-step forecasting (horizon = 2)
- Chronological train-test split

## Evaluation Metrics
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Ablation Study

| Window Size | Observation |
|------------|------------|
| 7 | Underfitting due to insufficient context |
| 14 | Best performance (balanced context) |
| 28 | Increased complexity, harder to learn |

## Key Observations
- GRU outperforms MLP by capturing temporal dependencies
- Smaller window size leads to loss of important patterns
- Larger window size introduces noise and learning difficulty
- Model struggles with amplitude and multi-step predictions

## Conclusion
An optimal window size is critical for time-series forecasting. Sequence models like GRU effectively capture temporal dependencies but still face challenges in modeling complex variations.
