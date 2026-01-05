🏠 House Price Analysis using Data Science Techniques

📌 Project Overview

This project focuses on analyzing residential house price data using data science techniques to understand the key factors that influence property prices. The goal of the project is not just prediction, but data understanding, pattern discovery, and insight generation through systematic analysis.

The project follows a structured data science workflow, including data preprocessing, exploratory data analysis (EDA), feature understanding, and result interpretation.

This project was developed as part of the BSc IT – Data Science (Mini Project).

🎯 Objectives

To analyze house price data and identify important price-influencing factors

To clean and preprocess real-world real estate data

To perform Exploratory Data Analysis (EDA) using visual and statistical methods

To understand relationships between house features such as size, location, and condition

To present meaningful insights for real estate price analysis

📂 Dataset Information

Source: Kaggle – King County House Price Dataset

Dataset Name: kc_house_data.csv

Total Records: ~21,600

Target Variable: price (House Sale Price)

Key Features:

bedrooms – Number of bedrooms

bathrooms – Number of bathrooms

sqft_living – Living area in square feet

sqft_lot – Lot area

floors – Number of floors

waterfront – Waterfront view indicator

view – View rating

condition – Overall condition of the house

grade – Construction quality grade

yr_built – Year built

yr_renovated – Renovation year

zipcode – Location

lat, long – Geographic coordinates

🧹 Data Preprocessing

The following preprocessing steps were performed:

Removal of duplicate records

Conversion of date fields into proper datetime format

Handling missing values using appropriate methods

Removal of invalid or inconsistent data entries

Feature transformation and scaling where required

Encoding of categorical features such as location

📊 Exploratory Data Analysis (EDA)

EDA was conducted to understand the data distribution and relationships between variables.

Analysis Techniques Used:

Distribution analysis of prices and numerical features

Box plots to study the effect of bedrooms, bathrooms, and floors on price

Scatter plots to analyze relationships such as living area vs price

Correlation heatmaps to identify strong feature relationships

Location-based price comparison using zipcode analysis

Key Observations:

House price strongly increases with living area size

Waterfront properties have significantly higher prices

Renovated houses generally have higher value

Location (zipcode) is one of the strongest price influencers

Bedrooms alone do not determine price — quality and size matter more

🧠 Models / Analysis Approach

Multiple statistical and data analysis techniques were applied to understand pricing behavior.
Different regression and ensemble-based approaches were evaluated to compare performance and insights.

Model evaluation was done using:

RMSE (Root Mean Square Error)

R² Score

The analysis showed that ensemble-based approaches handled complex feature relationships more effectively.

📈 Results & Insights

House size, construction grade, and location play a major role in pricing

Renovation history adds noticeable value to properties

Simple feature count (like bedrooms) is less effective without contextual features

Data preprocessing and EDA significantly improve understanding and results

🏁 Conclusion

This project demonstrates the complete data science lifecycle for analyzing house prices. Through proper data cleaning, preprocessing, and exploratory analysis, meaningful insights were extracted from real-world real estate data.

The project highlights how data-driven analysis can assist buyers, sellers, and analysts in understanding property valuation trends and making informed decisions.
