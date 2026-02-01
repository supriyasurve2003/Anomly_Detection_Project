# Building Energy Anomaly Detection using Machine Learning

## Major Project – Advanced Analytics Internship  
**Organization:** Evoastra Ventures (OPC) Pvt Ltd  
**Project Type:** Industry-Grade Machine Learning Project  
**Domain:** Time-Series Analysis & Anomaly Detection  
**Difficulty Level:** Advanced  
**Dataset:** Building Data Genome Project 2 (BDG2)  
**Source:** Nature Scientific Data (2020)

---

## 📌 Project Overview
Commercial buildings account for nearly **30% of global energy consumption**, leading to massive operational costs. Unexpected energy anomalies—caused by equipment faults, operational inefficiencies, or abnormal usage patterns—can increase energy costs by **10–25%**.

This project focuses on building an **end-to-end machine learning pipeline** to **detect, analyze, and interpret energy consumption anomalies** using real-world, large-scale building energy data.

The project simulates a **production-ready ML workflow**, covering:
- Data preprocessing
- Feature engineering
- Anomaly detection modeling
- Evaluation & visualization
- Business insight generation

---
## Dataset

This project uses the **Building Data Genome Project 2 electricity dataset**.  
You can download the dataset from the official repository: [electricity_cleaned.csv](https://github.com/buds-lab/building-data-genome-project-2/raw/master/data/meters/cleaned/electricity_cleaned.csv)

## 📊 Dataset Information
- **Dataset Name:** Building Data Genome Project 2 (BDG2)
- **Published By:** BUDS Lab (Building & Urban Data Systems)
- **Journal:** Nature Scientific Data (2020)
- **Buildings:** 1,636
- **Records:** 53.6 million hourly readings
- **Countries:** 19
- **Time Period:** 2016–2017
- **File Size:** ~595 MB




### Key Features
- Timestamp (hourly)
- Electricity consumption (kWh)
- Heating & cooling metrics
- Gas & water usage
- Outdoor temperature
- Humidity

🔗 **DOI:** https://doi.org/10.1038/s41597-020-00712-x

---

## 🔄 Project Workflow

### 1. Data Cleaning & Preprocessing
- Converted timestamps to datetime format
- Handled missing values using time-series–appropriate methods
- Removed duplicates and inconsistent records
- Scaled numerical features for ML compatibility
- Ensured chronological ordering of data

### 2. Feature Engineering
- Rolling statistics (mean & standard deviation)
- Deviation from baseline consumption
- Time-based features (hour, day, month, weekday/weekend)
- Lag features (previous hour, previous day)
- Seasonal and trend-aware variables

These engineered features help models capture **temporal patterns and abnormal behavior**.

### 3. Model Building – Anomaly Detection
Implemented multiple unsupervised anomaly detection models:
- Isolation Forest
- Local Outlier Factor (LOF)
- Robust Covariance (Elliptic Envelope)

An **ensemble voting mechanism** was used to improve detection robustness.

### 4. Model Evaluation & Visualization
- Anomaly distribution analysis
- Feature importance interpretation
- Time-series plots highlighting anomaly periods
- Skillful visualization of trends and abnormal spikes

### 5. Business Insights & Impact
- Identified high-risk periods and abnormal usage patterns
- Estimated potential cost impact of anomalies
- Highlighted seasonal and operational inefficiencies
- Converted ML outputs into **actionable energy optimization insights**

---

## 📈 Key Outcomes
- Successfully detected energy anomalies across buildings
- Identified consumption patterns linked to inefficiencies
- Demonstrated how ML can reduce energy waste by **8–15%**
- Built a scalable and reusable ML pipeline

---

## ⚠️ Limitations
- No labeled anomalies (unsupervised learning)
- Results depend on feature quality and time resolution
- Dataset reflects historical conditions (2016–2017)
- External factors like occupancy behavior not directly available

---

## 🛠️ Tools & Technologies
- Python 3.9+
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- statsmodels
- Jupyter Notebook / Google Colab
- Git & GitHub

---

## 📁 Project Structure

```text
building-energy-anomaly-detection/
│
├── README.md                     # Project documentation
├── requirements.txt              # Python dependencies
├── .gitignore                    # Excludes large/raw files
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── feature_engineering.ipynb
│   ├── anomaly_detection.ipynb
│
├── data/
│   ├── raw/                      # Raw dataset (not uploaded)
│   └── processed/
│       └── cleaned_energy_data.csv
│
├── models/
│   ├── isolation_forest.pkl
│   └── scaler.pkl
│
├── visualizations/
│   ├── anomaly_trends.png
│   ├── feature_importance.png
│   └── consumption_patterns.png
│
└── reports/
    └── analysis_report.pdf