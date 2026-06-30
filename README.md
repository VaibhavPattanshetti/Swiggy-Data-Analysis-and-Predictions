# 🍔 Swiggy Data Analysis and Price Prediction

An end-to-end data analysis and machine learning project on Swiggy restaurant data — exploring patterns in pricing, ratings, and delivery time, and building regression models to **predict food price** and **delivery time**.

---

## 📌 About the Project

Swiggy is one of India's largest food delivery platforms, with thousands of restaurants listed across multiple cities. This project analyzes a real-world Swiggy restaurant dataset to uncover trends in pricing, customer ratings, and delivery performance, and then uses that data to build predictive models.

The project covers the complete data science workflow:
1. Data cleaning and preprocessing
2. Outlier detection and removal
3. Exploratory Data Analysis (EDA) — univariate, bivariate, and correlation analysis
4. Predictive modeling using Linear Regression

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn (Linear Regression) |
| Environment | Jupyter Notebook |

---

## 📂 Repository Structure

```
Swiggy-Data-Analysis-and-Predictions/
│
├── 1.DataSet Used/         # Raw Swiggy restaurant dataset
├── 2.Code Implementation/  # Jupyter notebook with full analysis & modeling
└── 3.Conclusions/          # Key findings and final insights
```

---

## 🔍 Work Done

### 1. Data Cleaning
- Removed irrelevant columns (`Food type`, `ID`)
- Handled missing values smartly using statistical measures:
  - **Price** → filled with mean
  - **Avg ratings** → filled with median
  - **Total ratings** → filled with mode
  - Rows with missing **City** / **Restaurant** values were dropped
- Verified the dataset was clean with zero null values before analysis

### 2. Outlier Detection
- Used the **IQR (Interquartile Range)** method to detect and remove outliers from key numerical columns: `Delivery time`, `Price`, `Avg ratings`, and `Total ratings`
- This ensured the regression models weren't skewed by extreme/unusual values

### 3. Exploratory Data Analysis (EDA)
**Univariate Analysis**
- Distribution of orders across cities (bar & pie charts)
- Frequency distribution of average ratings, total ratings, price, and delivery time (histograms, KDE plots)

**Bivariate Analysis**
- Average price and average delivery time compared across cities
- Relationship between price, delivery time, and ratings (scatter plots, box plots)

**Correlation Analysis**
- Correlation matrix and heatmap to study relationships between numerical features
- Pairplot for a quick visual overview of feature relationships

### 4. Predictive Modeling (Linear Regression)
Two separate regression models were built:

**🔹 Model 1: Price Prediction**
- Features used: `Avg ratings`, `Delivery time`, `Total ratings`
- Target: `Price`

**🔹 Model 2: Delivery Time Prediction**
- Features used: `Avg ratings`, `Price`, `Total ratings`
- Target: `Delivery time`

---

## 📊 Results

| Model | RMSE | R² Score |
|---|---|---|
| **Price Prediction** | 29.18 | 0.878 |
| **Delivery Time Prediction** | 11.24 | 0.341 |

- The **Price Prediction model** performed strongly, explaining about **87.8%** of the variance in restaurant prices — meaning price could be reasonably well predicted from ratings, total ratings, and delivery time.
- The **Delivery Time Prediction model** performed moderately, explaining only about **34.1%** of the variance — suggesting delivery time depends on factors beyond what's available in this dataset (e.g., distance, traffic, restaurant load), which a simple linear model can't fully capture.

---

## 💡 Key Insights

- As the **price of food increases, average rating tends to increase slightly** — but there's no clear relationship between **delivery time and average rating**.
- Order frequency, average price, and delivery time **vary noticeably across cities**, indicating regional differences in demand and operational efficiency.
- Most restaurants cluster around an average rating of ~2.9–3, and a large share of orders fall in the ₹500–₹600 price range, with delivery typically completed within 35–65 minutes.

---

## 🧾 Conclusion

This project demonstrates how raw, messy real-world data can be cleaned, explored, and turned into actionable insights and predictive models. While price could be predicted with high accuracy using simple features, delivery time prediction highlighted the limitations of linear models on complex, real-world logistics data — opening the door for future improvement using more advanced models and additional features (like distance, weather, or order volume).

---

## 🚀 Future Improvements

- Try advanced models (Random Forest, XGBoost, Gradient Boosting) to improve delivery time prediction accuracy
- Add more features such as distance, restaurant category, and time of day
- Perform hyperparameter tuning and cross-validation
- Deploy the price prediction model as a simple web app

---

## 👤 Author

**Vaibhav Pattanshetti**
🔗 [GitHub Profile](https://github.com/VaibhavPattanshetti)
