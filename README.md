# 🔬 STEEL INDUSTRY ENERGY CONSUMPTION

*This repository contains a Jupyter Notebook analysing **energy consumption in the steel industry** using machine learning. The dataset includes electrical energy usage and related features that can be used for exploratory data analysis and predictive modeling.*

![Python](https://img.shields.io/badge/python-3.10-3670A0?logo=python&logoColor=ffdd54)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📊 Dataset Overview

The dataset contains **time‑series energy consumption records** from a steel manufacturing facility, sampled at 15‑minute intervals. It includes measurements of energy usage and other related operational variables. It is suitable for tasks such as energy forecasting, load analysis, and machine learning regression. 

**Typical features in the dataset include:**

- `date`: Timestamp of observation.  
- `Usage_kWh`: Energy consumption (continuous, kWh).  
- `Lagging_Current_Reactive.Power_kVarh`: Reactive power (lagging). 
- `Leading_Current_Reactive_Power_kVarh`: Reactive power (leading). 
- `CO2(tCO2)`: CO₂ emissions.   
- `Lagging_Current_Power_Factor` / `Leading_Current_Power_Factor`: Power factor measurements.  
- `NSM`: Number of seconds from midnight.   
- `WeekStatus`: Indicator of weekday or weekend.  
- `Day_of_week`: Day of the week.  
- `Load_Type`: Categorical load classification (Light, Medium, Maximum). 

The dataset typically contains ~35,000 records covering a full year. 

---

## 🗂️ Repository Structure

```bash
steel-industry-energy-consumption/
├── .gitignore
├── README.md                 # This file
├── requirements.txt          # Python dependencies
├── data/
│   └── Steel_industry_data.csv  # Dataset used in the notebook
├── notebooks/
│   └── steel_industry_data_analysis.ipynb  # Main notebook 
└── outputs/
    ├── predicted_result.csv  # Predicted results
    ├── figures/
    │   └── Usage_kWh.png     # Regression plot
    └── models/
        └── KNeighboursRegressor  # Trained model (joblib)
```
---

## 🧠 What’s Included

- **`data/Steel_industry_data.csv`** – The main dataset from Kaggle used for both EDA and modeling.  
- **Notebook (`.ipynb`)** – Contains data analysis, preprocessing, model training, evaluation, and prediction steps.  
- **Model file (`outputs/models/`)** – A trained model saved using `joblib`.  
- **Predicted results (`outputs/predicted_result.csv`)** – Model predictions exported from the notebook.  
- **Figures (`outputs/figures/`)** – Plots generated during analysis (e.g., consumption trends, model performance).

---

## 📦 Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

Requirements include typical data science and ML libraries used in the notebook.

---

## 🚀 Usage

1. Clone the repository:

```bash
git clone https://github.com/ledinhtan/steel-industry-energy-consumption.git
cd steel-industry-energy-consumption
```

2. Open the Jupyter Notebook:

```bash
jupyter notebook notebooks/steel_industry_data_analysis.ipynb
```

## 📝 Notes

The dataset is publicly available on Kaggle. If you want to download updates or view more details, you can find it here:
https://www.kaggle.com/datasets/csafrit2/steel-industry-energy-consumption
 <– dataset source on Kaggle.

The notebook uses a trained model saved in `outputs/models/`. You can retrain models locally if desired.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! 
Feel free to check [issues page](https://github.com/ledinhtan/steel-industry-energy-consumption/issues).

---

## 👨‍💻 Author

Tan LE DINH

- GitHub: [@ledinhtan](https://github.com/ledinhtan)
- LinkedIn: [Lê Đình Tấn](https://www.linkedin.com/in/tan-le-dinh-25a863254/)

---

## 📜 License

- **Code**: MIT License (see [LICENSE](LICENSE) file)
- **Dataset**: [Steel Industry Energy Consumption](https://www.kaggle.com/datasets/csafrit2/steel-industry-energy-consumption) on Kaggle - please refer to Kaggle's [terms of use](https://www.kaggle.com/terms)
- **Trained model**: MIT License (as part of this project's code)
