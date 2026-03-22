# Kaggle-Predicting-Future-Sales

[![Makes people smile](https://forthebadge.com/images/badges/makes-people-smile.svg)]()

[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg)]()

## Kaggle-Predicting-Future-Sales

[![Generic badge](https://img.shields.io/badge/Datascience-Beginners-Red.svg?style=for-the-badge)]() 
[![Generic badge](https://img.shields.io/badge/LinkedIn-Connect-blue.svg?style=for-the-badge&logo=linkedin&logoColor=white)]() 
[![Generic badge](https://img.shields.io/badge/Python-Language-blue.svg?style=for-the-badge)]() 
[![ForTheBadge uses-git](http://ForTheBadge.com/images/badges/uses-git.svg)]()

#### The goal of this project is to Predict the Future Sales #DataScience for a challenging time-series dataset consisting of daily sales data.

[![GitHub repo size](https://img.shields.io/github/repo-size/yourusername/Kaggle-Predicting-Future-Sales.svg?logo=github&style=social)]() 
[![GitHub code size](https://img.shields.io/github/languages/code-size/yourusername/Kaggle-Predicting-Future-Sales.svg?logo=git&style=social)]() 
[![Top language](https://img.shields.io/github/languages/top/yourusername/Kaggle-Predicting-Future-Sales.svg?logo=python&style=social)]()

---

## 🎯 Motivation

This project focuses on solving a real-world time-series forecasting problem using daily sales data provided by **1C Company**.

The objective is to predict total monthly sales for every product and store. This project helped improve practical data science skills such as feature engineering, model tuning, and handling sparse datasets.

---

## 📊 Data Description

You are provided with daily historical sales data. The task is to forecast total product sales in every shop for the test set.

### Files
sales_train.csv
test.csv
sample_submission.csv
items.csv
item_categories.csv
shops.csv


### Fields
ID
shop_id
item_id
item_category_id
item_cnt_day
item_price
date
date_block_num
item_name
shop_name
item_category_name


---

## I. Summary

- Best model: **LightGBM**
- Other models tried: XGBoost, Stacking
- Key features:
  - `target_lag_1`, `target_lag_2`
  - `item_block_target_mean_lag_1`
- Tools used:
  - NumPy, Pandas, Scikit-learn
  - LightGBM, XGBoost

---

## II. Exploratory Data Analysis

Key insights:

- Sales decline over time  
- Peaks during November  
- Seasonal patterns mid-year  
- No missing values  

---

## III. Feature Engineering

### 1. Monthly Aggregation

- Shop-level, item-level, and category-level features  
- Converted daily → monthly data  

### 2. Lag Features

- Created lag features for:
  - 1, 2, 3, 5, 12 months  
- Most important features  

### 3. Holiday Features

- December  
- New Year  
- Valentine’s  
- Women’s Day  
- Easter  

---
**⚙️ Installation**
pip install numpy pandas matplotlib seaborn scipy scikit-learn

**▶️ How to Run**
git clone https://github.com/yourusername/Kaggle-Predicting-Future-Sales.git
cd Kaggle-Predicting-Future-Sales
