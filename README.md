# Electricity load froecasting {CSPDCL}
Electricity Load & Bill Forecasting (CSPDCL)

A solo machine learning and time-series forecasting pipeline developed during industrial training at Chhattisgarh State Power Distribution Company Limited (CSPDCL) to predict daily 'Residential' electricity consumption patterns and billing estimates from historical utility data.

Overview

Accurate load and billing forecasting helps power distribution utilities anticipate peak demand, optimize grid distribution, and reduce billing anomalies. This project explores end-to-end preprocessing, temporal feature engineering, and predictive modeling on real-world electricity consumption records.

Key Features & Workflow

• Data Preprocessing & Cleaning: Handled missing consumption readings, normalized tariff/billing features, and removed sensor/meter outliers.
• Temporal Feature Engineering: Extracted cyclical time indicators (hour, day of week, month, seasonal trends) and rolling consumption windows to capture demand periodicity.
• Predictive Modeling: Trained and benchmarked regression and time-series forecasting models (e.g., [Insert models used: Linear Regression / Random Forest / XGBoost / ARIMA / LSTM]) in Python.
• Evaluation & Visualization: Evaluated prediction accuracy using standard regression metrics (MAE, RMSE, R²) and plotted actual vs. forecasted load curves.

Tech Stack

• Language: Python 3
• Data Manipulation: pandas, numpy
• Machine Learning & Modeling: scikit-learn (add xgboost, statsmodels, or tensorflow if used)
• Visualization: matplotlib, seaborn
• Environment: Google Colab / Jupyter Notebook

Repository Structure

text
Electricity-Load-Forecasting/
├── electricity_load_forecasting.ipynb   # Complete EDA, feature engineering, training & evaluation
└── README.md                            # Project documentation


Author

Vaishnavi Majumdar
GitHub: @VaishnaviMajumdar0928
