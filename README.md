# Risk Management Bayesian Networks – Mini Capstone 1
**Risk Management - Bayesian Networks for Crude Oil Price Forecasting, based on probabilistic graphical models.**  

First part of a three-project mini-capstone focused on **Bayesian Networks for Crude Oil Price Forecasting**, based on probabilistic graphical models.

---

## Project Objectives

- Problem formulation inspired by real thesis research
- Comprehensive data collection and cleaning
- Exploratory Data Analysis (EDA) on oil price drivers
- Preparation for Bayesian Network modeling in later GWPs

---

## Key Tasks Completed

### Issue 1–2: Problem Formulation
- Analysis of the target paper (Alvi, 2018)
- Discussion of why Bayesian Networks are suitable for oil price forecasting

### Issue 3–6: Data Collection & Cleaning
- Macroeconomic / Geopolitical data 
- Microeconomic data 
- Financial market data
- Extreme outlier, bad data, and missing value handling
- Creation of "sterilized" dataset

### Issue 7–8: Exploratory Data Analysis
- Distributional, time series, and multivariate plots
- Stylized facts about oil prices (spikes, volatility clustering, etc.)

### Step 9–10: Theoretical Foundations
- Overview of Probabilistic Graphical Models, Markov Chains, and learning types
- Pseudocode for Inferred Causality algorithm

---

## Technical Implementation

- Data sourcing from FRED, Yahoo Finance, EIA, etc.
- Data cleaning and imputation
- EDA visualizations (histograms, time series, correlation plots)
- Python-based data processing pipeline

**Libraries:**
- `pandas`
- `numpy`
- `matplotlib` / `seaborn`
- `yfinance`

---

## Repository Contents

- `MScFE_660_GWP1_Bayesian_Oil_Forecasting.ipynb` ← Main executable notebook
- `report.pdf` ← Cohesive introduction-style write-up
- `requirements.txt`
- `data/` ← Raw & cleaned datasets
- `figures/` ← All EDA plots
- `README.md`

---

## How to Run

```bash
git clone https://github.com/yourusername/MScFE-660-Risk-Management-Bayesian-GWP1.git
cd MScFE-660-Risk-Management-Bayesian-GWP1
pip install -r requirements.txt
jupyter notebook MScFE_660_GWP1_Bayesian_Oil_Forecasting.ipynb
