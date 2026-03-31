# 🌦️ Weather Temperature Prediction using SimpleRNN

## 📌 Objective
The goal of this project is to build a Recurrent Neural Network (SimpleRNN) model to predict the next day's temperature based on historical weather data.

---

## 📊 Dataset
- Daily Weather Dataset
- Features used:
  - Temperature (C)
  - Humidity
  - Wind Speed (km/h)

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Handled missing values using forward fill
- Normalized data using MinMaxScaler
- Created time sequences (past 10 days → next day prediction)

### 2. Model Development
- SimpleRNN layer with 50 units
- Dropout layer to prevent overfitting
- Dense output layer for regression

### 3. Training
- Loss Function: Mean Squared Error (MSE)
- Optimizer: Adam
- Metric: Mean Absolute Error (MAE)

---

## 📈 Results

- Model successfully learned temporal patterns
- Training and validation loss decreased steadily
- Predictions closely matched actual temperature values

---

## 📉 Evaluation Metrics

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

---

## 🔮 Forecasting
The model predicts the next **7 days of temperature** using the most recent data sequence.

---

## 🛠️ Tools & Technologies

- Python
- TensorFlow / Keras
- Pandas
- Scikit-learn
- Matplotlib

---

## 📷 Outputs

- Training vs Validation Loss Graph
- Actual vs Predicted Temperature Plot
- Future 7-day Forecast Graph

---

## ✅ Conclusion
The SimpleRNN model effectively captures time-series dependencies in weather data and provides reasonably accurate temperature predictions. It demonstrates the usefulness of RNNs in forecasting tasks.
