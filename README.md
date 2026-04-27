# MNC Employee Salary Prediction

This project uses **Linear Regression** to predict the annual salary of employees in a global multi-national corporation based on their professional background and performance.

## 📊 Project Overview
The model analyzes several key factors to estimate compensation:
* **Features:** Department, Education Level (Diploma to PhD), Job Level, and Performance Score.
* **Target:** `Annual_Salary(USD)`.
* **Dataset:** Global MNC Employee Dataset (5,000 records).

## 🛠️ Machine Learning Workflow
1. **Data Encoding:** Used `pd.get_dummies` to handle categorical text data (Job Level, Department, etc.).
2. **Preprocessing:** Handled missing values and blank spaces.
3. **Scaling:** Applied `StandardScaler` to normalize features for the regression algorithm.
4. **Training:** Split the data into 80% training and 20% testing sets.

## 📈 Results & Analysis
The model achieved the following metrics on the test set:
* **R-squared (R2):** 0.93
* **Mean Absolute Error (MAE):** ~$10,011.42
* **Mean Squared Error (MSE):** 169,473,323.69

### **Critical Insight**
An R-squared of **0.93** is exceptionally high for human-related data. This indicates that the features explain 93% of the variance in salary, suggesting the dataset is likely synthetic or follows a very strict, formula-based corporate compensation structure where education and job level directly dictate pay.

## 🚀 Installation
1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the Jupyter Notebook in the `notebooks/` folder.