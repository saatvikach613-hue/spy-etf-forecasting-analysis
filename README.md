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

### 3. Linear Trend Model
- **Logic**: A baseline OLS regression of Closing Price against a Time Index.
- **Limitation**: While it captures the overall bull run, it lacks the flexibility to adapt to changing market cycles.

---

## 🏆 Performance & Analysis

Model performance was evaluated using **Mean Squared Error (MSE)**. A lower MSE indicates a better historical fit.

| Model | MSE | Result |
| :--- | :--- | :--- |
| **Double Moving Average (DMA)** | **7.73** | **🏆 Best Fit** |
| Holt’s Double Exp. Smoothing | 18.44 | Competitive |
| Linear Trend Model | 93.76 | Baseline |

### Key Observations:
- **Bull Run Performance**: The SPY ETF grew by ~29% in 2024, a significant deviation from linear growth that the DMA captured most effectively.
- **Stationarity**: Financial time series required careful handling of non-stationarity, favoring the DMA and Holt’s methods.

---

## 🔮 5-Day Forward Forecast (DMA)

Using our best-performing model (DMA), we generated a short-term forecast indicating market stabilization at the year-end mark:

| Day | Forecasted SPY Price ($) |
| :--- | :--- |
| **t+1** | **599.54** |
| **t+2** | **599.54** |
| **t+3** | **599.54** |
| **t+4** | **599.54** |
| **t+5** | **599.54** |

*Note: The flat forecast suggests a short-term equilibrium following the December 2024 rally.*

---

## 🛠 Tech Stack & Requirements

- **Language**: R
- **Key Libraries**: 
  - `tidyverse`: Data manipulation & cleaning
  - `forecast`: Time series modeling (Holt's Method)
  - `ggplot2`: Professional-grade visualization
  - `zoo`: Optimized rolling window calculations

---

## 🚀 How to Use

1. **Clone the Repo**:
   ```bash
   git clone https://github.com/saatvikach613-hue/SPY-ETF-Forecasting.git
   cd SPY-ETF-Forecasting
   ```
2. **Setup R**: Ensure you have R and RStudio installed.
3. **Install Dependencies**:
   ```r
   install.packages(c("tidyverse", "forecast", "ggplot2", "zoo"))
   ```
4. **Run Analysis**: Execute `spy_etf_forecasting.R`. All plots and MSE summaries will generate automatically.

---

## 🎓 Academic Credit

This project was developed for the **Applied Econometrics & Time Series Analysis** course at **The University of Texas at Dallas (UTD)** as part of the MS in Business Analytics & AI curriculum.

---

## 👤 Author

**Saatvika Chokkapu**  
🎓 MS Business Analytics & AI @ UT Dallas  
🔗 [LinkedIn](https://www.linkedin.com/in/saatvika-chokkapu/) | [Portfolio & GitHub](https://github.com/saatvikach613-hue)
