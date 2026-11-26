# Bike Demand Forecast

An interactive **Streamlit** web application for forecasting **daily** (next 6 days) and **hourly** (next 6 hours) bike-sharing rental demand using pre-trained **Scikit-learn / XGBoost** regression models and **Plotly** visualizations.

---

## Problem Statement & Objectives

Urban bike-sharing operators need short-term demand visibility across changing weather, calendar, and commuter patterns to manage fleet availability and station rebalancing. This application provides an interactive interface to:

1. **Forecast Daily Demand (6-Day Horizon):** Predicts total daily bike rentals using calendar, weather, and rolling 7-day lag features (`cnt_lag1`, `cnt_lag7`, `rolling_mean_7`, `rolling_std_7`).
2. **Forecast Hourly Demand (6-Hour Horizon):** Predicts short-term hourly rentals across consecutive hours based on time-of-day, working day/holiday status, and weather conditions.
3. **Visualize Demand Trends:** Presents KPI summary cards (average demand, temperature sensitivity, peak day/hour) alongside interactive Plotly line and bar charts.

---

## Key Features

- **Dual Forecast Modes:** Switch between **Daily Forecast** (6-day horizon) and **Hourly Forecast** (6-hour horizon) from the sidebar.
- **Feature Engineering in App (`app.py`):** Maps selected date, hour, season, weekday, holiday/working-day flags, and weather attributes (`temp`, `atemp`, `hum`, `windspeed`, `weathersit`) into the exact feature order expected by `daily_model.pkl` and `hourly_model.pkl`.
- **Interactive Visualizations:** Displays KPI metric cards and Plotly demand trend charts (`px.line` for daily forecasts, `px.bar` for hourly forecasts).

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend UI** | Streamlit |
| **Data Processing** | Pandas, NumPy |
| **Machine Learning** | Scikit-learn, XGBoost, Joblib |
| **Visualization** | Plotly |

---

## Folder Structure

```text
.
├── app.py               # Streamlit application, feature builder, and Plotly charts
├── daily_model.pkl      # Pre-trained daily bike demand regression model
├── hourly_model.pkl     # Pre-trained hourly bike demand regression model
├── image.png            # Header banner image rendered in the app
└── requirements.txt     # Python environment dependencies
```

---

## Installation & Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/AbHaq24/bike-prediction.git
cd bike-prediction
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Run the Streamlit app

```bash
streamlit run app.py
```

---

## Notes & Future Improvements

- **Daily Lag History:** For demonstration purposes, the daily forecast initializes the prior 7-day demand history (`cnt_history`) with placeholder values in `app.py` and rolls predictions forward day by day. Connecting a live historical demand database would enable real-time lag initialization.
- **Dependency Hygiene:** `requirements.txt` currently captures a full environment export (`pip freeze`); trimming it to direct runtime dependencies (`streamlit`, `pandas`, `numpy`, `joblib`, `plotly`, `scikit-learn`, `xgboost`) would speed up fresh installations.
- **Model Training Pipeline:** Adding the model training notebooks/scripts and evaluation metrics (RMSE, MAE, R²) would improve reproducibility.
