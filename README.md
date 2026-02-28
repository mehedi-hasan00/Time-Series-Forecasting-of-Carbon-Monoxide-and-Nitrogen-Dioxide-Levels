# Time-Series Forecasting of Carbon Monoxide and Nitrogen Dioxide Levels

## 📊 Project Overview
This project focuses on building predictive models to forecast the daily concentrations of **Carbon Monoxide (CO)** and **Nitrogen Dioxide (NO₂)** in the air based on historical environmental data. Accurate forecasting of these pollutants is crucial for public health, environmental monitoring, and urban planning.

## 🗂️ Dataset
* **Source:** The dataset contains hourly responses from a gas multisensor device deployed in an Italian city. 
* **Key Features:** `CO(GT)`, `NO2(GT)`, Temperature (`T`), Relative Humidity (`RH`), and Absolute Humidity (`AH`).
* **Preprocessing:** * Replaced invalid `-200` values with `NaN` and applied linear interpolation to maintain the time-series sequence.
  * Extracted `Datetime` by combining Date and Time columns and set it as the index.
  * Resampled the hourly data into daily averages to observe broader trends.
  * Handled extreme outliers using the Interquartile Range (IQR) method.

## 🛠️ Technologies Used
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn, Plotly
* **Machine Learning:** Scikit-Learn (Random Forest Regressor, MinMaxScaler)
* **Deep Learning:** TensorFlow / Keras (GRU, Dropout, Dense)
* **Time-Series Statistical Modeling:** Statsmodels (SARIMAX), pmdarima (Auto-ARIMA)

## 🚀 Project Workflow

### 1. Exploratory Data Analysis (EDA)
* **Trend Analysis:** Visualized long-term trends for both gases.
* **Seasonality:** Identified weekly and monthly fluctuations.
* **Correlation:** Analyzed the relationship between the target gases and exogenous variables like Temperature and Humidity.

### 2. Feature Engineering
* Created lag features (`CO_lag1`, `NO2_lag1`) to incorporate immediate historical values.
* Extracted time-based features (`Month`, `Day_of_Week`) to help Machine Learning and Deep Learning models capture seasonality.

### 3. Forecasting Models
Three distinct modeling approaches were trained and evaluated:
1. **Statistical Model:** SARIMAX (Seasonal Auto-Regressive Integrated Moving Average with eXogenous factors).
2. **Machine Learning Model:** Random Forest Regressor.
3. **Deep Learning Model:** GRU (Gated Recurrent Unit) network tailored for sequential data.

## 📈 Model Performance & Evaluation

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and Mean Absolute Percentage Error (MAPE). 

**CO(GT) Forecasting Performance:**
| Model | MAE | RMSE | MAPE (%) |
| :--- | :--- | :--- | :--- |
| **Random Forest** | 0.579 | 0.722 | 49.12 |
| **ARIMA (SARIMAX)** | 0.716 | 0.882 | 65.63 |
| **GRU** | 0.583 | 0.735 | **35.53** |

**NO₂(GT) Forecasting Performance:**
| Model | MAE | RMSE | MAPE (%) |
| :--- | :--- | :--- | :--- |
| **Random Forest** | **18.63** | **23.47** | **13.27** |
| **ARIMA (SARIMAX)** | 22.90 | 27.30 | 16.54 |
| **GRU** | 20.75 | 25.33 | 24.19 |

*Highlight:* Random Forest provided the most accurate predictions for NO₂, while the GRU model performed best in capturing the proportional variance (MAPE) for CO.

## 💡 Key Insights
* **Weekly Patterns:** Pollution levels are notably lower on weekends (Friday–Sunday) compared to weekdays (Monday–Thursday) due to reduced traffic and industrial activity.
* **Daily Peak Times:** The highest concentrations of harmful gases occur during the morning (7 AM – 10 AM) and evening (5 PM – 8 PM), directly correlating with rush hour traffic.
* **Periods of Concern:** Weekdays during rush hours pose the highest risk to public health, occasionally exceeding safe breathable thresholds.

## 🎯 Actionable Recommendations
1. **Traffic Management:** Implement traffic control measures (like odd-even rules or incentivizing public transport) during the critical windows of 7–10 AM and 5–8 PM.
2. **Public Alert System:** Utilize the forecasting models to send mobile or SMS warnings to citizens when NO₂ is predicted to exceed 100 μg/m³ or CO exceeds 5 ppm.
3. **Urban Planning:** Establish low-emission zones in heavily trafficked areas and increase green coverage near busy intersections.
4. **Data Quality & Monitoring:** Deploy more reliable real-time sensors to reduce missing data anomalies and improve future forecasting accuracy.

## 💻 How to Run
1. Clone the repository.
2. Install the required dependencies (`pip install pandas numpy scikit-learn tensorflow pmdarima statsmodels matplotlib seaborn`).
3. Open the Jupyter Notebook (`Time-Series Forecasting of Carbon Monoxide and Nitrogen Dioxide Levels.ipynb`).
4. Run the cells sequentially to reproduce the preprocessing, modeling, and visualizations.


---

## 👤 Author
**Mehedi Hasan**
* 🔗 LinkedIn: [https://www.linkedin.com/in/mehedi-hasan-094855388/](https://www.linkedin.com/in/mehedi-hasan-094855388/)
* 🔗 Kaggle: [https://www.kaggle.com/mehedi71](https://www.kaggle.com/mehedi71)
