### Time Series Forecasting App
This interactive Streamlit app enables users to perform time series forecasting using a wide range of models including Naive, ETS, ARIMA, Random Forest, RNN, LSTM, and XGBoost. It supports flexible data input, model configuration, and performance comparison through automated metrics and visualizations.
### Features
- Upload CSVs, use built-in datasets, or pull stock data from Yahoo Finance
- Supports multiple forecasting models with adjustable hyperparameters
- Visualizes training, testing, and forecast results
- Computes MAE, RMSE, and MAPE for model evaluation
- Interactive UI built using Streamlit
### Supported Models
- Naive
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
### Project Goals
This project was built to compare classical and machine learning models in time series forecasting. You can see the forcasting differences between the different machine learning models. 
