**📦 Sales Forecasting using Prophet**
**📌 Overview**

This project focuses on forecasting retail store sales using Prophet, a powerful time-series forecasting model. It analyzes historical sales data to predict future trends and helps businesses make data-driven decisions.

**🎯 Problem Statement**

Retail businesses need accurate demand forecasting to:

Avoid stockouts
Reduce excess inventory
Plan promotions effectively

This project aims to:

Predict future sales
Capture seasonality and trends
Improve operational efficiency
**📊 Dataset**
Rossmann Store Sales Dataset
Files used:
train.csv → Historical sales
store.csv → Store metadata
**🏗️ Project Architecture**
Raw Data (train.csv + store.csv)
        ↓
Data Merging
(Store + Sales Data)
        ↓
Data Preprocessing
(Missing Values, Filtering Open Stores)
        ↓
Feature Engineering
(Date → ds, Sales → y)
        ↓
Model Training
(Prophet Model)
        ↓
Forecast Generation
(Future Dates Prediction)
        ↓
Visualization
(Trend, Seasonality, Forecast)
**⚙️ Approach**
1. Data Loading
import pandas as pd

train = pd.read_csv("train.csv")
store = pd.read_csv("store.csv")

**👉 Why?**
Load sales + store metadata

2. Data Merging
df = pd.merge(train, store, on='Store')

**👉 Why?**
Combine store info with sales data

3. Data Preprocessing
df = df[df['Open'] == 1]
df['Date'] = pd.to_datetime(df['Date'])

**👉 Why?**

Remove closed days
Convert date format
4. Prepare Prophet Format
prophet_df = df[['Date', 'Sales']]
prophet_df = prophet_df.rename(columns={
    'Date': 'ds',
    'Sales': 'y'
})

**👉 Why?**
Prophet requires:

ds → date
y → target
5. Model Training
from prophet import Prophet

model = Prophet()
model.fit(prophet_df)

**👉 Why Prophet?**

Handles seasonality automatically
Works well for business time series
6. Future Prediction
future = model.make_future_dataframe(periods=30)
forecast = model.predict(future)

**👉 Predict next 30 days**

7. Visualization
model.plot(forecast)
model.plot_components(forecast)

**👉 Shows:**

Trend
Weekly seasonality
Yearly patterns
**📈 Results**
Successfully forecasted future sales trends
Captured seasonality and demand patterns
Provided insights for better planning
**🚀 Features**
Time-series forecasting using Prophet
Automatic trend & seasonality detection
Real-world retail dataset
Visualization of forecast components
**🛠️ Tech Stack**
Python
Pandas, NumPy
Prophet
Matplotlib
▶️ How to Run
pip install prophet pandas matplotlib
python main.py
