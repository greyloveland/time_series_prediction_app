### Time Series Forecasting App
This interactive Streamlit app enables users to perform time series forecasting using a wide range of models including Naive, ETS, ARIMA, Random Forest, RNN, LSTM, and XGBoost. It supports flexible data input, model configuration, and performance comparison through automated metrics and visualizations.
### Project Goals
This project was built to compare classical and machine learning models in time series forecasting and learn which model is best a predicting these stocks. I chose stock data because they are know to be hard to predict and I wanted something difficult so we can see how the models perform. I will try and include some images so you can see what I was trying to do and you don't have to run it unless you want a further look into the project look for a image folder. The instructions on how to run it are listed below should be pretty easy. 
### Features
- Upload CSVs, use built-in datasets, or pull stock data from Yahoo Finance
- Supports multiple forecasting models with adjustable hyperparameters
- Visualizes training, testing, and forecast results
- Computes MAE, RMSE, and MAPE for model evaluation
- Interactive UI built using Streamlit
### Supported Models
- Naive (Baseline)
- ETS (Exponential Smoothing)
- ARIMA
- Random Forest
- RNN
- LSTM
- XGBoost
### Tech Stack
- Python (pandas, matplotlib, scikit-learn, statsmodels, etc.)
- Streamlit (UI)
- Yahoo Finance API (for live stock data)
### How to Run
- Clone the repository
- git clone https://github.com/your-username/time-forecasting-app.git
- Install dependencies
- pip install -r requirements.txt
- Run the app
- streamlit run app.py
