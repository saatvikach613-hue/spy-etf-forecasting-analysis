# 📈 SPY ETF Forecasting: Predictive Modeling & Analysis

[![R](https://img.shields.io/badge/R-%23276DC3.svg?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![Tidyverse](https://img.shields.io/badge/tidyverse-%231a162d.svg?style=flat)](https://www.tidyverse.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A comparative econometrics study of the **SPY ETF (S&P 500)** using three distinct time-series forecasting models to predict price movements and evaluate model performance for the year 2024.

---

## 📌 Project Overview

This project analyzes 252 daily trading observations of the SPY ETF from January 2, 2024, to December 31, 2024. The goal was to identify the most accurate model for capturing the strong upward bull market trend while filtering out short-term noise.

### Objectives:
- **Analyze** the 2024 performance of the S&P 500 through the SPY ETF.
- **Compare** three competitive forecasting models: Double Moving Average (DMA), Holt’s Double Exponential Smoothing, and a Linear Trend Model.
- **Identify** the best-performing model based on Mean Squared Error (MSE).
- **Generate** a validated 5-day forward-looking forecast.

---

## 🔬 Methodology & Models

We implemented and tested three models to find the optimal balance between trend capture and noise reduction:

### 1. Double Moving Average (DMA)
- **Short-term Window**: 5 days (captures immediate momentum)
- **Long-term Window**: 20 days (captures baseline trend)
- **Insight**: Effectively balances the "goldilocks" zone of tracking the upward 2024 trend without overreacting to daily volatility.

### 2. Holt’s Double Exponential Smoothing
- **Features**: Jointly models **level** (current price) and **trend** (rate of growth).
- **Optimization**: Uses smoothing parameters (α and β) to weight recent observations against historical performance.

---

## 🏆 Performance & Analysis

Model performance was evaluated using **Mean Squared Error (MSE)**.

| Model | MSE | Result |
| :--- | :--- | :--- |
| **Double Moving Average (DMA)** | **7.73** | **🏆 Best Fit** |
| Holt’s Double Exp. Smoothing | 18.44 | Competitive |
| Linear Trend Model | 93.76 | Baseline |

### 🔮 5-Day Forward Forecast (DMA)

Using our best-performing model (DMA), we generated a short-term forecast indicating market stabilization at the year-end mark:

| Day | Forecasted SPY Price ($) |
| :--- | :--- |
| **t+1** | **599.54** |
| **t+2** | **599.54** |
| **t+3** | **599.54** |
| **t+4** | **599.54** |
| **t+5** | **599.54** |

---

## 🛠 Tech Stack
- **Language**: R
- **Key Libraries**: `tidyverse`, `forecast`, `ggplot2`, `zoo`.

---

## 🎓 Academic Credit
This project was developed for the **Applied Econometrics & Time Series Analysis** course at **The University of Texas at Dallas (UTD)**.

---

## 👤 Author
**Saatvika Chokkapu**  
🎓 MS Business Analytics & AI @ UT Dallas  
🔗 [LinkedIn](https://www.linkedin.com/in/saatvika-chokkapu/) | [GitHub](https://github.com/saatvikach613-hue)
