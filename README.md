# 🏠 Airbnb NYC: Short-term Rental Market Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-ff69b4?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-008bb9?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/ashishjangra27/airbnb-dataset)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=flat&logo=matplotlib&logoColor=black)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-444444?style=flat&logo=python&logoColor=white)](https://seaborn.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)](https://plotly.com/)

## 1. Project Title
**Problem Statement: Airbnb Hotel Booking Analysis**

The hospitality industry has undergone a significant transformation with the rise of online platforms facilitating short-term lodging and tourism. This research analysis delves into the New York City Airbnb dataset to extract meaningful insights. Through rigorous data cleaning, exploratory analysis, and visualization techniques, the study aims to illuminate the dynamics of the city's lodging market.

---

## 2. Project Objectives
* **Market Dynamics:** Understand the factors influencing listing availability and pricing strategies.
* **Customer Satisfaction:** Analyze overall customer satisfaction trends.
* **Stakeholder Value:** Provide insights for enthusiasts seeking to navigate the evolving landscape of short-term accommodation.
* **Geographic Trends:** Compare performance across different New York City neighborhood groups.

---

## 3. Dataset Used
* **Source:** [Airbnb Hotel Dataset (Kaggle)](https://www.kaggle.com/datasets/ashishjangra27/airbnb-dataset)
* **Dataset Includes:**
    * Property types and construction year.
    * Neighborhood groups and specific neighborhoods.
    * Pricing, service fees, and availability.
    * Host details and verification status.
    * Review rates and listing counts.

---

## 4. Key Analytical Questions (KPIs)
1. What are the different property types in the Dataset?
2. Which neighborhood group has the highest number of listings?
3. Which neighborhoods group have the highest average prices for Airbnb listings?
4. Is there a relationship between the construction year of property and price?
5. Who are the top 10 hosts by calculated host listing count?
6. Are hosts with verified identities more likely to receive positive reviews?
7. Is there a correlation between the price of a listing and its service fee?
8. What is the average review rate number (e.g., stars) for listings, and does it vary based on the neighborhood group and room type?
9. Are hosts with a higher calculated host listings count more likely to maintain higher availability throughout the year?

---

## 5. Process Followed

### DATA WRANGLING (Data Cleaning)
Effective data wrangling ensures that the data is reliable and ready for exploration.
* **Duplicate Management:** Dropped duplicated records.
* **Feature Selection:** Dropped `house_rules` and `license` columns with insufficient data.
* **Currency Formatting:** * Removed all dollar signs ($) and commas from the `price` and `service fee` columns.
    * Renamed the columns to include dollar signs for clarity.
* **Handling Missing Data:** Dropped all records with missing values.
* **Data Integrity:** * Changed mismatched data types to the appropriate ones.
    * Corrected the spelling of **'brookin'** to **'Brooklyn'**.
* **Outlier Removal:** Cleaned the `availability 365` column data to remove statistical outliers.

### EXPLORATORY DATA ANALYSIS (EDA)
EDA involves examining and visualizing data to uncover patterns and trends.
* **Summary Statistics:** Generated descriptive statistics for numerical columns.
* **Correlation Analysis:** Investigated relationships between pricing and service fees.
* **Grouped Analysis:** Compared review rates and availability across neighborhood groups.

---

## 6. Visualizations Include:
* **Property Distribution:** Breakdown of different property types.
* **Pricing Heatmaps:** Average price by neighborhood group.
* **Host Rankings:** Visualization of the Top 10 hosts by listing count.
* **Verification Impact:** Charts showing review rates for verified vs. unverified hosts.
* **Trend Analysis:** Scatter plots for construction year vs. price.

---

## 7. Dashboard Images

| | |
| :--- | :--- |
| ![Property Type Analysis](https://github.com/rishicode12/VOIS_AICTE_Oct2025_Rishijeet_Sinha/blob/main/images/1.Property%20types.png) | ![Average Property Price](https://github.com/rishicode12/VOIS_AICTE_Oct2025_Rishijeet_Sinha/blob/main/images/3.Average%20Price%20per%20listings.png) |
| ![Average Review Propert Type](https://github.com/rishicode12/VOIS_AICTE_Oct2025_Rishijeet_Sinha/blob/main/images/8.average%20review%20rate%20for%20property.png) | ![Service Fee and Price Correlation](https://github.com/rishicode12/VOIS_AICTE_Oct2025_Rishijeet_Sinha/blob/main/images/7.Correlation%20of%20price%20and%20fee.png) |

---

## 📌 Project Outcome
This project contributes to a deeper understanding of Airbnb's operations in one of the world's most dynamic urban environments. By transforming raw data into clear visualizations, the research successfully identifies pricing trends, host performance metrics, and geographic hotspots in the NYC short-term rental market.
