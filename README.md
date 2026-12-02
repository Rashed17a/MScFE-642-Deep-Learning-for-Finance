# MScFE 642 — Deep Learning for Finance

**WorldQuant University | Master of Science in Financial Engineering**

**Course:** 25/07 MScFE 642 Deep Learning for Finance | **Cohort:** July 2025

---

## 📘 Course Overview

This repository contains all Group Work Projects (GWPs) for the **MScFE 642: Deep Learning for Finance** course at WorldQuant University. The course covers deep learning methods for financial time series: data representations (levels, stationary and fractionally differenced series), multi-layer perceptrons, convolutional networks on Gramian Angular Field images, recurrent networks (LSTM/GRU) for multi-asset prediction, and leakage-aware validation and walk-forward backtesting.

---

## 🗂️ Repository Structure

```
MScFE-642-Deep-Learning-for-Finance/
│
├── Project_1/
│   ├── DL_GWP1.ipynb
│   ├── MScFE642_Deep_Learning_for_Finance_GWP1_Report.pdf
│   └── MScFE_642_Deep_Learning_for_Finance_GWP1_Assignment.pdf
│
├── Project_2/
│   ├── DL_GWP2.ipynb
│   ├── MScFE642_Deep_Learning_for_Finance_GWP2_Report.pdf
│   └── MScFE_642_Deep_Learning_for_Finance_GWP2_Assignment.pdf
│
├── Project_3/
│   ├── DL_GWP3.ipynb
│   ├── MScFE642_Deep_Learning_for_Finance_GWP3_Report.pdf
│   └── MScFE_642_Deep_Learning_for_Finance_GWP3_Assignment.pdf
│
└── README.md
```

---

## 📂 Projects

### [Project 1 — Time-Series Representations: MLP & GAF-CNN](./Project_1/)

**Topic:** Comparing price levels, stationary and fractionally differenced series as inputs to deep learning models.

**Key Topics:**
- Summary statistics, persistence and ADF stationarity tests
- Fractional differencing that keeps memory while reaching stationarity
- MLP forecasts on each representation of the series
- Gramian Angular Field (GAF) images with CNN classifiers
- Comparing predictive performance across representations

---

### [Project 2 — Multi-Asset Trend Prediction with RNNs](./Project_2/)

**Topic:** Recurrent networks predicting short-term trends across five asset-class ETFs (SPY, TLT, SHY, GLD, DBO) and trading on the predictions.

**Key Topics:**
- Data gathering and exploratory analysis with yfinance
- One recurrent model per asset class: in-sample and out-of-sample evaluation
- Long/short tactical asset-allocation strategy from model signals
- Multi-output network predicting all assets jointly
- Backtesting and comparing allocation strategies

---

### [Project 3 — Leakage, Walk-Forward Backtesting & Model Comparison](./Project_3/)

**Topic:** Forecasting a security's returns with an MLP, an LSTM and a GAF-based CNN, with information leakage handled explicitly.

**Key Topics:**
- Label construction showing train/test information leakage
- MLP, LSTM and GAF-CNN models on a single train/test split
- Non-anchored and anchored walk-forward backtests
- Purging/embargo to control leakage
- Backtest results of the trading strategies from each model

---

## 🛠️ Technologies Used

- **Python** (NumPy, pandas, Matplotlib, seaborn, statsmodels, scikit-learn)
- **TensorFlow / Keras** — MLP, CNN and LSTM models
- **pyts** — Gramian Angular Field images
- **yfinance** — market data
- **Google Colab / Jupyter** — interactive notebooks

---

## 👤 Author

**MD RASHEDUL ISLAM RASEL** | WorldQuant University MScFE Student

[![GitHub](https://img.shields.io/badge/GitHub-Rashed17a-181717?logo=github)](https://github.com/Rashed17a)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rashedul--islam--427813190-0077B5?logo=linkedin)](https://www.linkedin.com/in/rashedul-islam-427813190)
