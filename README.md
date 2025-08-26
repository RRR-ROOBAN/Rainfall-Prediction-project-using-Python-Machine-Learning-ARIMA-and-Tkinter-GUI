🌧️ Rainfall Prediction using Machine Learning & Time Series
📌 Project Overview

This project predicts future rainfall by analyzing historical weather data using Machine Learning & ARIMA time-series models. It helps in agriculture planning, water resource management, and disaster preparedness by providing accurate short-term and multi-day rainfall forecasts.

🚀 Key Features

✅ Data Preprocessing & EDA → handled missing values (MICE imputation), label encoding, outlier removal

✅ Feature Selection → Chi-square & Random Forest for better accuracy

✅ Time Series Forecasting → ARIMA model with optimized (p,d,q) parameters & ADF stationarity check

✅ Evaluation → RMSE-based validation

✅ Interactive GUI → Tkinter-based application with calendar date selection for real-time predictions

✅ Visualization → Graphs and results plotted for interpretability

🛠️ Tech Stack & Libraries

Languages: Python

Libraries: pandas, numpy, seaborn, matplotlib, scikit-learn, statsmodels, pmdarima, tkinter, tkcalendar, PIL

Techniques: ARIMA, Feature Selection, Data Imputation, Outlier Removal

📂 Dataset

Source: Rainfall Dataset - Kaggle

Features: 23 input features + Target column (RainTomorrow)

⚙️ How to Run

Clone this repository

git clone https://github.com/yourusername/rainfall-prediction.git
cd rainfall-prediction


Install dependencies

pip install -r requirements.txt


Run the GUI

python rainfall_gui.py

📊 Results

Optimized ARIMA (1,0,3) achieved ~95% accuracy with RMSE < 2.5

GUI allows easy calendar-based rainfall forecasting

🌍 Use Cases

Agriculture & irrigation planning

Disaster management (flood/drought risk)

Weather-based decision making

👨‍💻 Author

Rooban Raj R
Data Engineer | AI/ML Enthusiast
