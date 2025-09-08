# 🍽️ Exploratory Data Analysis (EDA) on Food Service Data  

## 📌 Project Overview  
This project analyzes a **Food Service dataset** to explore patterns in operations and food waste management.  
The analysis includes data cleaning, summary statistics, visualizations, correlation analysis, and hypothesis testing.  
The goal is to derive **actionable insights** to improve operational efficiency, optimize staffing, and reduce food waste.  

---

## 📂 Dataset Overview  
The dataset contains the following columns:  

- `ID`: Unique identifier for each record  
- `date`: Date of observation  
- `meals_served`: Number of meals served  
- `kitchen_staff`: Number of kitchen staff on duty  
- `temperature_C`: Temperature (°C)  
- `humidity_percent`: Humidity percentage  
- `day_of_week`: Day of the week (0 = Sunday … 6 = Saturday)  
- `special_event`: Binary (1 = special event, 0 = no event)  
- `past_waste_kg`: Food waste (kg) from previous days  
- `sta_experience`: Staff experience level (Beginner, Intermediate, Expert)  
- `waste_category`: Category of waste (dairy, meat, etc.)  

---

## ⚙️ Project Workflow  

### 1. Data Cleaning  
- Handle missing values (imputation / removal)  
- Remove duplicate rows  
- Correct data types (especially `date`)  
- Encode categorical variables as needed  

### 2. Exploratory Data Analysis (EDA)  
- Summary statistics of key variables  
- Histograms & boxplots for distributions and outliers  
- Bar plots for categorical features  
- Correlation heatmap between numerical variables  

### 3. Hypothesis Testing  
- **Staffing vs. Food Waste** (ANOVA)  
- **Special Events vs. Food Waste** (t-test)  

### 4. Insights & Recommendations  
- Staffing optimization strategies  
- Environmental impact (temperature, humidity) on waste  
- Event management strategies to minimize waste  

---

## 📊 Key Visualizations  
- Distribution plots of meals served, temperature, humidity, and waste  
- Boxplots for outlier detection  
- Bar plots of staff experience and waste categories  
- Correlation heatmap  

---

## 🧪 LeetCode-style Practice Functions  
Included in the repo for hands-on Python practice:  
1. Find day with maximum waste  
2. Group days by staff experience  
3. Temperature outlier detection  
4. Pearson correlation calculation  
5. Compare event vs. non-event waste  
6. Encode staff experience levels  

---

## 📁 Repository Structure  
