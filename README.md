# Smart-Energy-Consumption-Prediction
This project focuses on predicting power consumption across three zones (Zone 1, Zone 2, and Zone 3) using environmental and temporal features such as temperature, humidity, wind speed, and solar radiation.

# ⚡ Smart Energy Consumption & Solar Power Forecasting using Machine Learning

## 🔍 Project Overview
This project focuses on predicting **energy consumption across three industrial zones** and integrating **solar power generation forecasting** to calculate the **net grid load**.  
It aims to support **energy optimization** and reduce dependency on non-renewable energy sources by efficiently managing the power generated from solar systems.

The model uses environmental and temporal parameters to predict:
1. **Zone-wise Power Consumption** (Zone 1, Zone 2, Zone 3)  
2. **Solar Power Generation**  
3. **Net Load = Predicted Consumption − Predicted Solar Generation**

---

## 🎯 Objectives
- Predict **power consumption** for multiple zones using weather and time data.  
- Predict **solar power generation** using the same environmental features.  
- Calculate **net power load**, i.e., the actual energy required from the electrical grid.  
- Analyze energy flow to optimize non-renewable power usage.  
- Visualize and interpret the relationship between weather, solar energy, and consumption.

---

## ⚙️ Tech Stack
- **Language:** Python 3  
- **Environment:** Jupyter Notebook  
- **Libraries Used:**
  - `pandas`, `numpy` – data processing and cleaning  
  - `matplotlib`, `seaborn` – visualizations and insights  
  - `scikit-learn` – machine learning and evaluation  
  - `warnings`, `datetime` – utility and time handling  

---

## 📁 Dataset Description
The project uses **two datasets**, both obtained from **Kaggle** in CSV format:

### 🧾 `power.csv`
Contains zone-wise power consumption readings.

| Feature | Description |
|----------|--------------|
| `DateTime` | Timestamp of data record |
| `Temperature` | Ambient temperature (°C) |
| `Humidity` | Relative humidity (%) |
| `Wind Speed` | Wind speed (m/s) |
| `general diffuse flows`, `diffuse flows` | Solar radiation levels |
| `Zone 1 Power Consumption` | Power usage in Zone 1 |
| `Zone 2 Power Consumption` | Power usage in Zone 2 |
| `Zone 3 Power Consumption` | Power usage in Zone 3 |

### ☀️ `solar_weather.csv`
Contains environmental parameters used to train the solar power generation model.

| Feature | Description |
|----------|-------------|
| `DateTime` | Timestamp of data record |
| `Temperature` | Ambient temperature (°C) |
| `Humidity` | Relative humidity (%) |
| `Wind Speed` | Wind speed (m/s) |
| `Solar Radiation` | Incident solar energy (W/m²) |
| `Solar Power Generation` | Actual generated solar power (kW) |

---

## 🧮 Methodology

### 1. Data Preprocessing
- Converted timestamps into proper `DateTime` objects.  
- Extracted **hour, day, month, weekday** features.  
- Merged datasets where necessary.  
- Handled missing data and scaled numerical values.

### 2. Exploratory Data Analysis (EDA)
- Correlation heatmaps and pair plots to find key influencing factors.  
- Temporal plots showing energy consumption patterns per zone.  
- Distribution plots of solar radiation and consumption levels.

### 3. Zone Power Prediction
- Trained regression models (Linear Regression, Random Forest) for each zone.  
- Compared **R²**, **RMSE**, and **MAE** scores to evaluate performance.  
- Found **Zone 3** to have the **highest R² score**, indicating best model performance.

### 4. Solar Power Prediction
- Trained another regression model using `solar_weather.csv` to forecast **solar power generation** based on environmental inputs.

### 5. Net Load Calculation
After both predictions:

Net Load = Predicted Power Consumption (Zone 3) − Predicted Solar Power Generation


## 📈 Key Insights

- **Temperature** and **solar radiation** are strong predictors of both energy usage and solar output.  
- **Zone 3** model achieved the **best performance**, making it ideal for solar-load balancing.  
- Calculated **Net Load** helps in identifying when renewable sources can fully meet the demand.  
- Enables **smart energy management**, preventing excess non-renewable power generation.

---

## 📊 Example Results

| Model | Target | R² Score | RMSE |
|--------|---------|-----------|------|
| Random Forest | Zone 3 Consumption | 0.98 | 462.65 |
| Random Forest | Solar Power Generation | 0.93 | 110.81 |
| — | **Net Load** | Derived | — |

---

## 🧩 Future Enhancements

- Use **Multi-Output Regression** to predict all zones simultaneously.  
- Deploy as a **Streamlit** or **Flask dashboard** for real-time monitoring.  
- Integrate **IoT or live weather API** for continuous updates.  
- Extend the system for **renewable energy forecasting** in hybrid grids.

---

## 🗂️ Project Structure

📦 Smart-Energy-ML
- ┣ 📜 main.ipynb # Main notebook with all models and results.
- ┣ 📊 power.csv # Zone-wise consumption dataset (from Kaggle),
- ┣ ☀️ solar_weather.csv # Solar generation dataset (from Kaggle).
- ┣ 📄 README.md # Project documentation (this file).
- ┗ 📁 All models gets saved in the same directory.
- 
---

👤 Author

Saurabh Khodke
📧 saurabhkhodke999@gmail.com
💼 www.linkedin.com/in/saurabh-khodke-235074290

---

## 🚀 How to Run
```bash
# Clone this repository
git clone https://github.com/<your-username>/Smart-Energy-ML.git
cd Smart-Energy-ML

# Open the notebook
jupyter notebook main.ipynb


