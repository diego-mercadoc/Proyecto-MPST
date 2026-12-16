# PJM electricity · Forecasting prices and classifying changes

[Portfolio](https://github.com/diego-mercadoc) / Time series · [Main notebook](Proyecto_v2.ipynb) · [PJM data](Zenodo-electricity-MPST/PJM.csv)

**Did tuning improve the forecast?** In the saved univariate comparison, the original multilayer perceptron achieved an RMSE of **2.024**. The Optuna version scored **2.120**. Lower is better, so the original model remained the stronger candidate on that split.

![Recorded RMSE for MLP 2.024, tuned MLP 2.120, ConvLSTM 2.197, LSTM 2.453 and CNN 2.647](forecast-errors.svg)

## Notebook guide

| Sections | Question | Methods |
|---|---|---|
| 2–8 | How does the series change over time? | STL, stationarity tests, autocorrelation and train/test split |
| 9–28 | Which models track prices? | SARIMA, MLP, CNN, LSTM and ConvLSTM |
| 29–30 | Does tuning reduce forecast error? | Optuna and regression metrics |
| 31–41 | Can models distinguish price movements? | Feature engineering, classical classifiers and neural networks |

The chart reproduces the saved outputs in section 30 of [Proyecto_v2.ipynb](Proyecto_v2.ipynb). It covers the univariate neural models. The classification task uses separate labels and metrics. Results are specific to the notebook split. Rolling evaluation across seasons would test how well the ranking holds up.

## Files

The [electricity data directory](Zenodo-electricity-MPST) includes multiple markets. This walkthrough follows PJM. The repository also contains Keras checkpoints, scalers and a label encoder. Review local data paths before rerunning the Spanish-language notebook.

## License

MIT, as stated in the original project README.
