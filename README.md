<div align="center">

# 🏠 Task 1: Build & Evaluate a Linear Regression Model
## **House Price Predictor — California Housing Dataset**

### 🚀 *Maincrafts Technology — Machine Learning Project*

<br>

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)]()

[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)]()
[![R² Score](https://img.shields.io/badge/R%C2%B2_Score-0.5758-blueviolet?style=flat-square)]()
[![MAE](https://img.shields.io/badge/MAE-%2453%2C320-ff69b4?style=flat-square)]()
[![Model Size](https://img.shields.io/badge/Model-0.71_KB-lightgrey?style=flat-square)]()

</div>

---

## 📋 Table of Contents

- [✨ Project Overview](#-project-overview)
- [📊 Key Results](#-key-results)
- [🗂️ Project Structure](#-project-structure)
- [🚀 Quick Start Guide](#-quick-start-guide)
- [📖 Feature Descriptions](#-feature-descriptions)
- [⚙️ Model Details](#-model-details)
- [🔮 Making Predictions](#-making-predictions)
- [🔍 Key Insights](#-key-insights)
- [💡 Improvement Opportunities](#-improvement-opportunities)
- [📦 Libraries Used](#-libraries-used)
- [🔧 Installation & Setup](#-installation--setup)
- [💰 Example Predictions](#-example-predictions)
- [🌐 Deployment](#-deployment)
- [🐛 Troubleshooting](#-troubleshooting)
- [🏆 Professional Standards](#-professional-standards)

---

## ✨ Project Overview

> **A complete end-to-end Machine Learning project that builds, evaluates, and deploys a Linear Regression model for predicting house prices using the California Housing dataset from scikit-learn.**

<details>
<summary><b>🎯 Click to expand — What this project demonstrates</b></summary>
<br>

| Stage | Description |
|:------|:------------|
| 🔍 **Exploratory Data Analysis** | Statistical summaries, distributions, correlations, visual insights |
| 🧹 **Data Preprocessing** | Train-test split, feature scaling with StandardScaler |
| 🤖 **Model Training** | Linear Regression (Ordinary Least Squares) via scikit-learn |
| 📈 **Model Evaluation** | MAE, RMSE, R² Score, residual analysis, overfitting check |
| 📝 **Model Interpretation** | Coefficients, feature importance, directional effects |
| 🚀 **Deployment Ready** | Pickle serialization, scaler persistence, prediction UI |

</details>

<br>

<p align="center">
  <img src="02_correlation_heatmap.png" alt="Correlation Heatmap" width="400"/>
  <img src="06_feature_importance.png" alt="Feature Importance" width="400"/>
</p>

---

## 📊 Key Results

<div align="center">

### 🏆 Model Performance at a Glance

| Metric | Value | Meaning |
|:-------|:-----:|:--------|
| **R² Score** | **0.5758** | Explains **57.58%** of price variance |
| **RMSE** | **0.7456** | Root mean squared error = **$74,558** |
| **MAE** | **0.5332** | Average error = **$53,320** |
| **Overfitting** | ✅ **Minimal** | Train/Test R² diff: **0.0368** |

### 🏅 Top 3 Most Important Features

```
┌───────────┬────────────┬─────────────────────────────────┐
│   Rank    │  Feature   │  Absolute Coefficient           │
├───────────┼────────────┼─────────────────────────────────┤
│    🥇     │  Latitude  │  0.8969  — Geographic location  │
│    🥈     │  Longitude │  0.8698  — Geographic location  │
│    🥉     │  MedInc    │  0.8544  — Median household income │
└───────────┴────────────┴─────────────────────────────────┘
```

### 📦 Dataset Snapshot

| Property | Value |
|:---------|:------|
| Total Samples | **20,640** |
| Features | **8** (numerical) |
| Missing Values | **None** ✅ |
| Price Range | **$14,999 – $500,001** |
| Data Period | 1990 Census |
| Train/Test Split | **80% / 20%** |

</div>

---

## 🗂️ Project Structure

```
📁 task-1/
│
├── 📓 NOTEBOOKS & SCRIPTS
│   ├── 📓 task1_ml_linear_regression.ipynb       # Main Jupyter Notebook
│   ├── 🐍 run_analysis.py                         # Run complete analysis
│   ├── 🐍 predict_house_price.py                  # Interactive prediction tool
│   └── 🐍 generate_pdf_report.py                  # PDF report generator
│
├── 📄 DOCUMENTATION
│   ├── 📄 House_Price_Predictor_Report.pdf        # Professional PDF report
│   ├── 📖 README.md                               # You are here!
│   └── 📋 RESULTS_SUMMARY.txt                     # Quick reference
│
├── 📊 VISUALIZATIONS
│   ├── 📸 01_feature_distributions.png
│   ├── 📸 02_correlation_heatmap.png
│   ├── 📸 03_feature_vs_target_scatter.png
│   ├── 📸 04_model_evaluation.png
│   ├── 📸 05_residuals_distribution.png
│   └── 📸 06_feature_importance.png
│
└── 💾 MODEL ARTIFACTS
    └── 📁 model_artifacts/
        ├── 📦 linear_regression_model.pkl         # Trained model
        └── 📦 scaler.pkl                          # Feature scaler
```

---

## 🚀 Quick Start Guide

### 🅰️ View the Analysis in Jupyter Notebook

```bash
jupyter notebook task1_ml_linear_regression.ipynb
```

<details>
<summary><b>👀 What's inside the notebook?</b></summary>

- ✅ All code with detailed beginner-friendly comments
- ✅ Interactive exploratory visualizations
- ✅ Model training & evaluation walkthrough
- ✅ Feature interpretation & insights
- ✅ Professional documentation throughout

</details>

<br>

### 🅱️ Run the Complete Analysis

```bash
python run_analysis.py
```

| Step | Action |
|:----:|:-------|
| 1️⃣ | Loads the California Housing dataset |
| 2️⃣ | Performs exploratory data analysis |
| 3️⃣ | Creates **6** high-quality PNG visualizations |
| 4️⃣ | Trains the Linear Regression model |
| 5️⃣ | Calculates performance metrics (MAE, RMSE, R²) |
| 6️⃣ | Saves model & scaler as pickle files |

> **🕐 Takes ~30 seconds** — Console output + 6 visualizations + model artifacts

<br>

### 🅲 Use the Interactive Prediction Tool

```bash
python predict_house_price.py
```

```
╔══════════════════════════════════════════════╗
║   CALIFORNIA HOUSING PRICE PREDICTOR         ║
╚══════════════════════════════════════════════╝

Select mode:
  1. 🎯 Interactive mode (enter features manually)
  2. 📊 Example predictions
  3. 📁 Batch prediction from CSV
  4. 🚪 Exit

Enter your choice: 1
```

| Mode | Description |
|:-----|:------------|
| **🎯 Interactive** | Enter house features manually to get instant predictions |
| **📊 Examples** | View 4 pre-defined scenarios (Budget → Luxury) |
| **📁 Batch CSV** | Upload a CSV file with multiple houses |

<br>

### 🅳 Read the PDF Report

| Details |
|:--------|
| **File:** `House_Price_Predictor_Report.pdf` |
| **Pages:** 4 professional pages |
| **Contents:** Objective, Dataset overview, EDA findings, Model training, Evaluation metrics, Key insights, Improvement ideas |

---

## 📖 Feature Descriptions

<div align="center">

| # | Feature | Description | Type |
|:-:|:--------|:------------|:----:|
| 1 | `MedInc` | 💰 Median income in block group ($10,000s) | Numerical |
| 2 | `HouseAge` | 🏚️ Median house age (years) | Numerical |
| 3 | `AveRooms` | 🚪 Average rooms per household | Numerical |
| 4 | `AveBedrms` | 🛏️ Average bedrooms per household | Numerical |
| 5 | `Population` | 👥 Block group population | Numerical |
| 6 | `AveOccup` | 🏠 Average household occupancy | Numerical |
| 7 | `Latitude` | 🌍 Geographic latitude | Numerical |
| 8 | `Longitude` | 🌍 Geographic longitude | Numerical |
| 🎯 | **`MedHouseValue`** | **🏷️ Median house value ($100,000s) [TARGET]** | **Numerical** |

</div>

---

## ⚙️ Model Details

### 🔧 Algorithm

| Property | Value |
|:---------|:-------|
| **Type** | Linear Regression |
| **Method** | Ordinary Least Squares (OLS) |
| **Framework** | scikit-learn (`sklearn.linear_model.LinearRegression`) |
| **Objective** | Minimize sum of squared residuals |

### 🎛️ Training Configuration

```yaml
Training Set:  16,512 samples (80%)
Test Set:       4,128 samples (20%)
Scaling:       StandardScaler (Z-score normalization)
Random State:  42 (reproducibility)
```

### 📐 Model Equation

```
🏠 Price = 2.0719
    + 0.8544(MedInc)   - 0.2944(AveRooms)
    + 0.1225(HouseAge) + 0.3393(AveBedrms)
    - 0.0408(AveOccup) - 0.0023(Population)
    - 0.8969(Latitude) - 0.8698(Longitude)
```

> **Note:** Coefficients are for *scaled* features. The intercept represents the base price when all features are at their mean.

---

## 🔮 Making Predictions

### 🐍 Python Code

```python
import pickle
import pandas as pd

# 1️⃣ Load model and scaler
model  = pickle.load(open('./model_artifacts/linear_regression_model.pkl', 'rb'))
scaler = pickle.load(open('./model_artifacts/scaler.pkl', 'rb'))

# 2️⃣ Create feature values for a house
features = pd.DataFrame([{
    'MedInc': 8.5,     # $85,000 median income
    'HouseAge': 30,    # 30 years old
    'AveRooms': 6.5,   # 6.5 rooms avg
    'AveBedrms': 3.0,  # 3 bedrooms avg
    'Population': 1200, 
    'AveOccup': 2.5,   # 2.5 occupants avg
    'Latitude': 37.5,  # Northern CA
    'Longitude': -122.2 # Bay Area
}])

# 3️⃣ Scale features and predict
price = model.predict(scaler.transform(features))[0]
print(f"Predicted Price: ${price * 100000:,.2f}")
# Output: Predicted Price: $539,061.00
```

### 📁 Batch Prediction from CSV

```bash
# Prepare a CSV with these columns:
# MedInc,HouseAge,AveRooms,AveBedrms,Population,AveOccup,Latitude,Longitude

python predict_house_price.py
# → Select option 3 (Batch CSV mode)
# → Enter path to your CSV file
# → Results saved as input_predictions.csv
```

---

## 🔍 Key Insights

<div align="center">

### 💎 What the Data Tells Us

</div>

### ✅ Data Quality

| Finding | Status |
|:--------|:------:|
| Clean dataset with no missing values | ✅ |
| Well-distributed features | ✅ |
| No extreme outliers requiring special treatment | ✅ |

### 🌍 Geographic Importance

> **"Location, location, location!"** — Latitude & Longitude are the **#1 and #2 most important features**. This confirms that where a house is located is the strongest predictor of its price.

### 💰 Income Effect

```
MedInc correlation with price:  r = 0.688  (STRONG)
↓
1 standard deviation ↑ in income  →  0.85 unit ↑ in price
                                  →  ~$85,000 increase
```

### ⚠️ Model Limitations

| Limitation | Impact |
|:-----------|:-------|
| Explains **57.58%** of variance | ✅ Good baseline, room for growth |
| 1990s data may not reflect current market | 🟡 Historical context only |
| Unmeasured factors matter (schools, crime, amenities) | 🟡 Add more features |
| Linear assumption may miss non-linear patterns | 🟡 Try ensemble methods |

---

## 💡 Improvement Opportunities

```mermaid
graph LR
    A[Current Model<br>R² = 0.576] --> B[Feature Engineering<br>→ R² ~0.65]
    A --> C[Regularization<br>→ R² ~0.60]
    A --> D[Advanced Models<br>→ R² ~0.80]
    A --> E[More Data<br>→ R² ~0.85+]
```

### 🟢 Short-term Wins

| Technique | Description | Expected Gain |
|:----------|:------------|:-------------:|
| 🔷 **Feature Engineering** | Interaction terms, polynomial features, geographic clusters | 📈 +0.05–0.10 R² |
| 🔷 **Regularization** | Ridge (L2), Lasso (L1), Elastic Net | 📈 +0.02–0.05 R² |
| 🔷 **Cross-validation** | k-fold CV for robust evaluation | 📈 Better estimates |

### 🔵 Long-term Improvements

| Technique | Description | Expected Gain |
|:----------|:------------|:-------------:|
| 🌲 **Random Forest** | Captures non-linear relationships | 📈 +0.10–0.15 R² |
| ⚡ **Gradient Boosting** | XGBoost, LightGBM, CatBoost | 📈 +0.15–0.25 R² |
| 🧠 **Neural Networks** | Deep learning for complex patterns | 📈 +0.20–0.30 R² |
| 📡 **Enhanced Data** | Recent data, external features (schools, transit, crime) | 📈 +0.10–0.20 R² |

---

## 📦 Libraries Used

<div align="center">

| Library | Purpose | Badge |
|:--------|:--------|:-----:|
| 🐼 **pandas** | Data manipulation & analysis | ![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas) |
| 🔢 **numpy** | Numerical computing | ![NumPy](https://img.shields.io/badge/NumPy-2.0+-013243?logo=numpy) |
| 🤖 **scikit-learn** | Machine learning | ![sklearn](https://img.shields.io/badge/scikit--learn-1.0+-F7931E?logo=scikit-learn) |
| 📊 **matplotlib** | Static visualizations | ![Matplotlib](https://img.shields.io/badge/Matplotlib-3.0+-11557c?logo=python) |
| 🌊 **seaborn** | Statistical visualizations | ![Seaborn](https://img.shields.io/badge/Seaborn-0.13+-3776AB?logo=python) |
| 📦 **pickle** | Model serialization | — |
| 📄 **reportlab** | PDF report generation | — |
| 📓 **Jupyter** | Interactive notebook | ![Jupyter](https://img.shields.io/badge/Jupyter--F37626?logo=jupyter) |

</div>

---

## 🔧 Installation & Setup

### 📋 Requirements

<details>
<summary><b>Python 3.7+ with the following packages</b></summary>

```txt
pandas>=2.0
numpy>=2.0
scikit-learn>=1.0
matplotlib>=3.0
seaborn>=0.13
reportlab>=4.0
jupyter>=1.0
```

</details>

### 🛠️ One-Command Install

```bash
pip install pandas numpy scikit-learn matplotlib seaborn reportlab jupyter
```

### ▶️ Running the Project

```bash
# Option 1: Quick analysis (all outputs generated automatically)
python run_analysis.py

# Option 2: Interactive Jupyter exploration
jupyter notebook task1_ml_linear_regression.ipynb

# Option 3: Make real-time predictions
python predict_house_price.py
```

---

## 💰 Example Predictions

<div align="center">

| 🏠 House Type | 💵 Income | 🏚️ Age | 🚪 Rooms | 💲 Predicted Price |
|:-------------:|:--------:|:------:|:--------:|:------------------:|
| 🟢 **Budget** | $20,000 | 50 yrs | 4.0 | **$109,326** |
| 🟡 **Average** | $39,000 | 28 yrs | 5.4 | **$207,195** |
| 🟠 **Premium** | $80,000 | 20 yrs | 7.0 | **$539,061** |
| 🔴 **Luxury** | $150,000 | 15 yrs | 8.0 | **$939,063** |

---

```
💰 Price Range: $109,326 — $939,063 (Difference: $829,737)
```

</div>

---

## 🌐 Deployment

### 📦 Load for Production

```python
import pickle

# One-liner to load the model
model = pickle.load(open('./model_artifacts/linear_regression_model.pkl', 'rb'))

# Ready to predict!
```

### 🚢 Deployment Options

| Platform | Type | Ease |
|:---------|:-----|:----:|
| 🌐 **Flask / FastAPI** | REST API | 🟢 Easy |
| 🖥️ **Streamlit / Gradio** | Web UI | 🟢 Very Easy |
| ☁️ **AWS Lambda** | Serverless | 🟡 Moderate |
| 📱 **Mobile App** | Embedded | 🟠 Advanced |

---

## 🐛 Troubleshooting

| Issue | Solution |
|:------|:---------|
| 🪟 **UTF-8 errors on Windows** | Run `chcp 65001` before scripts |
| 📁 **"Model file not found"** | Run `python run_analysis.py` first to generate artifacts |
| 📦 **"Module not found"** | `pip install pandas numpy scikit-learn matplotlib seaborn reportlab jupyter` |
| 🐍 **Python version issues** | Ensure Python 3.7+ with `python --version` |

---

## 🏆 Professional Standards

<div align="center">

| Standard | Status |
|:---------|:------:|
| ✅ Clean, readable, beginner-friendly code | ✅ **Achieved** |
| ✅ Comprehensive comments & documentation | ✅ **Achieved** |
| ✅ Professional visualizations (6 PNG files) | ✅ **Achieved** |
| ✅ Industry best practices (train-test split, scaling) | ✅ **Achieved** |
| ✅ Reproducible results (fixed random state) | ✅ **Achieved** |
| ✅ Model persistence (pickle serialization) | ✅ **Achieved** |
| ✅ Professional PDF report | ✅ **Achieved** |
| ✅ Interactive prediction interface | ✅ **Achieved** |

</div>

---

<div align="center">

## 🏁 Project Metrics Summary

| Metric | Value |
|:-------|:-----:|
| R² Score | **0.5758** |
| RMSE | **0.7456** ($74,558) |
| MAE | **0.5332** ($53,320) |
| Training Time | **< 5 seconds** |
| Model Size | **0.71 KB** |
| Scaler Size | **0.77 KB** |
| Data Samples | **20,640** |
| Feature Count | **8** |
| Visualization Count | **6** |
| Python Scripts | **3** |
| Total Project Size | **~7 MB** |

</div>

---

<div align="center">

## 🎓 Suitable For

| ✅ Portfolio | ✅ Education | ✅ Production Baseline | ✅ Interview Prep |
|:-----------:|:-----------:|:---------------------:|:----------------:|

---

### 📬 Questions?

Refer to code comments and notebook documentation for detailed explanations.

---

```
📅 Created: January 2024
⚙️ Framework: scikit-learn
📊 Dataset: California Housing (20,640 samples, 1990 Census)
🤖 Model: Linear Regression
✅ Status: Complete & Production-Ready
```

### ⭐ **Maincrafts Technology — Task 1 Complete** ⭐

</div>
