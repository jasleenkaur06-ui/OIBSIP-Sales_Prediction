# AICTE OIBSIP – Task 5: Sales Prediction Using Python

## 📌 Project Overview

This project is submitted as **Task 5** of the **AICTE Oasis Infobyte (OIBSIP) Internship Program**.

The objective of this project is to build a **Machine Learning Regression Model** that predicts product sales based on advertising expenditure across different media channels: **TV, Radio, and Newspaper**.

The project follows a complete machine learning workflow, including data exploration, visualization, model training, evaluation, and interpretation of feature importance.

---

# 🎯 Objectives

* Load and explore the advertising dataset.
* Perform Exploratory Data Analysis (EDA).
* Visualize relationships between advertising channels and sales.
* Train regression models to predict product sales.
* Compare model performance using evaluation metrics.
* Interpret which advertising channel has the greatest impact on sales.

---

# 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📂 Dataset

**Dataset:** Advertising Dataset

The dataset contains advertising budgets for three different media channels:

* TV
* Radio
* Newspaper

Target Variable:

* Sales

---

# 📋 Project Workflow

## 1. Data Loading

* Imported the dataset using Pandas.
* Displayed dataset information.
* Checked dataset dimensions.

---

## 2. Exploratory Data Analysis (EDA)

Performed:

* Null value check
* Duplicate value check
* Descriptive statistics
* Pairplot of all features
* Individual scatter plots
* Correlation heatmap

---

## 3. Data Visualization

The following visualizations were created:

* Pairplot
* Sales vs TV Scatter Plot
* Sales vs Radio Scatter Plot
* Sales vs Newspaper Scatter Plot
* Correlation Matrix Heatmap

---

## 4. Data Preparation

* Selected input features (TV, Radio, Newspaper)
* Selected target variable (Sales)
* Split the dataset into:

  * 80% Training Data
  * 20% Testing Data

---

## 5. Machine Learning Models

Two regression models were trained:

### Linear Regression

* Used as the baseline regression model.
* Predicts sales using a linear relationship between advertising expenditure and sales.

### Random Forest Regressor

* Ensemble learning algorithm.
* Captures more complex relationships between features and sales.

---

# 📊 Model Evaluation

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score (Coefficient of Determination)

A comparison table was created to identify the better-performing model.

---

# 📈 Visualizations Included

* Pairplot
* Scatter Plot: Sales vs TV
* Scatter Plot: Sales vs Radio
* Scatter Plot: Sales vs Newspaper
* Correlation Matrix Heatmap
* Residual Plot
* Feature Importance Graph
* Model Comparison Table

---

# 🔍 Feature Importance

The importance of each advertising channel was analyzed using:

* Linear Regression Coefficients
* Random Forest Feature Importance

The analysis indicates that **TV advertising has the highest impact on product sales**, followed by **Radio**, while **Newspaper advertising has the least influence**.

---

# 📌 Results

The regression models successfully predicted product sales based on advertising budgets.

By comparing MAE, RMSE, and R² Score, the best-performing model was identified. The residual plot confirmed whether prediction errors were randomly distributed, indicating the quality of the regression model.

---

# 🚀 Future Improvements

* Train additional regression models such as:

  * Decision Tree Regressor
  * Gradient Boosting Regressor
  * XGBoost Regressor
* Perform hyperparameter tuning.
* Use larger real-world marketing datasets.
* Build an interactive sales prediction web application using Streamlit or Flask.

---

# 📁 Project Structure

```text
AICTE-OIBSIP-Task5-Sales-Prediction/
│
├── Sales_Prediction.ipynb
├── Advertising.csv
├── README.md
├── requirements.txt
└── images/
```

---

# 📚 Libraries Used

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

---

# ▶️ How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run all cells in sequence.
5. View the model evaluation metrics and visualizations.

---

# 🏆 Conclusion

This project demonstrates how machine learning regression techniques can be used to predict product sales from advertising expenditure. Exploratory Data Analysis helped identify relationships between advertising channels and sales, while Linear Regression and Random Forest Regressor provided accurate sales predictions. The evaluation metrics and feature importance analysis showed that **TV advertising contributes the most to sales**, making it the most influential advertising channel in this dataset.

---

# 👩‍💻 Author

**Jasleen Kaur**

**AICTE Oasis Infobyte (OIBSIP) Internship – Task 5**

