# Traffic Flow Prediction Using Machine Learning

A machine learning project to predict hourly traffic volume on Interstate 94 (I-94) using historical traffic data and weather conditions.

## Project Overview

This project analyzes traffic patterns and applies machine learning and ensemble learning techniques to predict hourly vehicle volume. It includes data cleaning, exploratory data analysis, feature engineering, model training, evaluation, and a 24-hour traffic forecast.

## Dataset

- **Dataset:** Metro Interstate Traffic Volume
- **Source:** UCI Machine Learning Repository
- **Location:** Interstate 94 (I-94), USA
- **Time Period:** October 2012 – September 2018
- **Original Records:** 48,204
- **Records After Cleaning:** 40,575
- **Target Variable:** `traffic_volume`

## Models Implemented

- Linear Regression
- Decision Tree Regressor
- K-Nearest Neighbors (KNN)
- Random Forest Regressor
- AdaBoost Regressor
- Gradient Boosting Regressor
- Naive Previous-Hour Baseline

## Results

Models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Decision Tree | 209.86 | 343.43 | 0.9696 |
| Random Forest (150 trees) | 179.93 | 284.06 | 0.9792 |
| Gradient Boosting | 236.46 | 362.89 | 0.9661 |

The 150-tree Random Forest achieved the lowest RMSE among the reported results. The Decision Tree was identified as the best model in the final comparison using the lighter 50-tree Random Forest configuration.

## Key Features

- Traffic pattern analysis by hour and day.
- Weather-based data exploration.
- Feature engineering using rush-hour, weekend, and historical traffic indicators.
- Time-based training and testing split.
- Comparison of regression and ensemble learning models.
- Feature importance analysis.
- Forecasting traffic volume for the next 24 hours.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Project Structure

```text
Traffic-Flow-Prediction/
│
├── README.md
├── Traffic_Flow_Prediction.ipynb
├── Traffic_Flow_Prediction_Project_Report.pdf
└── requirements.txt
```

## Google Colab Notebook

[Open Project in Google Colab](https://colab.research.google.com/drive/18Vzsqkn-BkfiSrexpaIS1z4Qt3TD3aXh)

## Dataset Reference

Hogue, J. (2019). *Metro Interstate Traffic Volume Dataset*. UCI Machine Learning Repository.

https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume

## Project Information

- **Course:** Data Mining and Machine Learning
- **Course Code:** UDSC-502
- **Programme:** B.S. Computer Science
- **Institution:** Sri Sathya Sai Institute of Higher Learning

---

*This project demonstrates the application of machine learning and ensemble techniques to real-world traffic volume prediction.*
