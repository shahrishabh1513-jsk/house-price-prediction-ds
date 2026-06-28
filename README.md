# 🏠 House Price Analysis using Data Science Techniques

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>
</p>

<h3 align="center">
An end-to-end Data Science project exploring residential property prices using data preprocessing, exploratory data analysis, feature engineering, and machine learning techniques.
</h3>

---

# 📌 Project Overview

House prices are influenced by several factors such as location, living area, construction quality, property condition, and neighborhood characteristics. Understanding these relationships is essential for buyers, sellers, investors, and real estate professionals.

This project applies a complete Data Science workflow to analyze residential housing data. The project focuses on data cleaning, exploratory data analysis (EDA), feature engineering, statistical insights, and regression modeling to identify the most significant factors affecting house prices.

Developed as part of the **BSc IT – Data Science Mini Project**, this repository demonstrates practical data analysis and machine learning techniques using real-world housing data.

---

# 🎯 Project Objectives

- Analyze residential property prices using real-world housing data
- Identify the most important price-influencing features
- Clean and preprocess raw datasets
- Perform comprehensive Exploratory Data Analysis (EDA)
- Build and compare multiple regression models
- Evaluate model performance using standard metrics
- Generate meaningful insights for real estate analysis

---

# 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python 3.10 |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Development Environment | Jupyter Notebook, VS Code |

---

# 📂 Project Structure

```text
House-Price-Analysis/
│
├── dataset/
│   └── kc_house_data.csv
│
├── notebooks/
│   └── House_Price_Analysis.ipynb
│
├── reports/
│   └── House_Price_Analysis_Report.pdf
│
├── models/
│   └── trained_model.pkl
│
├── images/
│   └── visualizations/
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

# ⚙️ Data Science Workflow

```text
Raw Dataset
     │
     ▼
Data Cleaning
     │
     ▼
Data Preprocessing
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Feature Engineering
     │
     ▼
Model Training
     │
     ▼
Model Evaluation
     │
     ▼
House Price Prediction
```

---

# 📂 Dataset Information

| Attribute | Details |
|------------|---------|
| Dataset | King County House Sales Dataset |
| Source | Kaggle |
| File Name | `kc_house_data.csv` |
| Total Records | ~21,600 |
| Target Variable | `price` |

### Key Features

| Feature | Description |
|---------|-------------|
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| sqft_living | Living area (square feet) |
| sqft_lot | Lot area |
| floors | Number of floors |
| waterfront | Waterfront property indicator |
| view | Property view rating |
| condition | Overall condition |
| grade | Construction quality grade |
| yr_built | Construction year |
| yr_renovated | Renovation year |
| zipcode | Geographic location |
| lat, long | Latitude & Longitude |

---

# 🧹 Data Preprocessing

Several preprocessing techniques were applied to improve data quality before analysis.

### Data Cleaning Steps

- Removed duplicate records
- Converted date fields into proper datetime format
- Handled missing values
- Removed inconsistent records
- Detected and handled outliers
- Encoded categorical variables
- Scaled numerical features where required
- Created additional derived features

---

# 📊 Exploratory Data Analysis (EDA)

EDA was performed to understand feature distributions, identify hidden trends, and analyze relationships between variables.

### Analysis Performed

- Distribution plots
- Histograms
- Box plots
- Scatter plots
- Correlation heatmaps
- Pair plots
- Zipcode-wise price comparison
- Geographic analysis
- Feature correlation analysis

---

# 📈 Key Insights

### 🏡 Living Area

House prices increase significantly with larger living areas.

### 📍 Location

Location (zipcode) is one of the strongest predictors of property prices.

### 🌊 Waterfront

Waterfront properties command considerably higher prices.

### ⭐ Construction Grade

Higher construction grades strongly influence market value.

### 🔨 Renovation

Renovated houses generally have higher selling prices.

### 🛏 Bedrooms

The number of bedrooms alone does not determine house prices. Overall quality and living space contribute more significantly.

---

# 🔧 Feature Engineering

The following engineered features were used:

- House Age
- Renovation Age
- Total Living Area
- Location Encoding
- Property Quality Indicators
- Feature Scaling
- Train-Test Split

---

# 🤖 Machine Learning Models

The following regression algorithms were evaluated.

| Model | Performance |
|--------|-------------|
| Linear Regression | Baseline Model |
| Decision Tree Regressor | Moderate Accuracy |
| Random Forest Regressor | ⭐ Best Performance |

---

# 🏆 Selected Model

## Random Forest Regressor

The Random Forest model delivered the best performance because it:

- Captures nonlinear feature relationships
- Reduces overfitting through ensemble learning
- Produces stable predictions
- Achieved the highest prediction accuracy

---

# 📈 Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

# 📊 Major Findings

- Living area is the strongest predictor of house prices.
- Construction quality has a significant impact on pricing.
- Geographic location greatly affects market value.
- Waterfront properties are consistently more expensive.
- Renovated homes command premium prices.
- Data preprocessing significantly improves analytical performance.
- Ensemble learning models outperform basic regression algorithms.

---

# 🚀 Features

- ✔ Data Cleaning
- ✔ Data Preprocessing
- ✔ Exploratory Data Analysis
- ✔ Feature Engineering
- ✔ Statistical Analysis
- ✔ Correlation Analysis
- ✔ Machine Learning Models
- ✔ Model Comparison
- ✔ Performance Evaluation
- ✔ Price Prediction

---

# 📷 Workflow Summary

```text
House Features

Bedrooms
Bathrooms
Living Area
Location
Condition
Grade
Year Built

        │

        ▼

Machine Learning Pipeline

        │

        ▼

Predicted House Price
```

---

# 📁 Repository Resources

| Resource | Description |
|-----------|-------------|
| 📄 Project Report | Detailed methodology and analysis |
| 📒 Jupyter Notebook | Complete source code |
| 📊 Dataset | Housing dataset |
| 🤖 Trained Model | Saved Machine Learning model |

---

# 💻 Installation

Clone the repository

```bash
git clone https://github.com/shahrishabh1513-jsk/House-Price-Analysis.git
```

Navigate to the project directory

```bash
cd House-Price-Analysis
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📚 Learning Outcomes

This project demonstrates practical applications of:

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Regression Analysis
- Machine Learning
- Data Visualization
- Model Evaluation
- End-to-End Data Science Workflow

---

# 🚀 Future Improvements

- Deploy the project using Streamlit
- Build a Flask REST API
- Hyperparameter tuning
- XGBoost implementation
- LightGBM implementation
- Interactive dashboards
- Real-time housing market integration
- Cloud deployment

---

# 🏁 Conclusion

This project demonstrates the complete Data Science lifecycle for analyzing residential property prices. Through systematic preprocessing, exploratory analysis, feature engineering, and regression modeling, meaningful insights were extracted from real-world housing data.

The findings reveal that factors such as **living area, construction quality, location, waterfront access, and renovation history** play a significant role in determining property values. The project highlights how data-driven analysis can support buyers, sellers, investors, and real estate analysts in making informed decisions.

---

# 🤝 Connect With Me

<p align="center">
  <a href="https://github.com/shahrishabh1513-jsk">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>

  <a href="https://www.linkedin.com/in/rishabh-alpeshabhai-shah-91b9072a6/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

---

# ⭐ Support

If you found this project helpful:

- ⭐ Star this repository
- 🍴 Fork the project
- 🤝 Contribute improvements
- 💡 Share your feedback

---

<p align="center">

### 🏠 Data Science • Machine Learning • Real Estate Analytics

**Made with ❤️ by Rishabh A. Shah**

</p>
