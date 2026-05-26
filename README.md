# 📊 Customer Churn Analysis & Prediction Dashboard

An end-to-end Data Analytics and Machine Learning project focused on analyzing customer churn behavior and predicting potential churners using a Random Forest Classifier.

The project combines:

- SQL Server for data cleaning and transformation
- Power BI for interactive dashboards
- Python Machine Learning for churn prediction

---

# 🚀 Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses.  
This project analyzes customer behavior patterns, identifies churn trends, and predicts customers who are likely to leave the service.

The complete workflow includes:

1. Raw customer data imported into SQL Server
2. Data cleaning and transformation using SQL queries
3. Data visualization using Power BI
4. Exporting processed data for Machine Learning
5. Building a Random Forest prediction model in Python
6. Visualizing predicted churners in Power BI

---

# 🛠️ Tech Stack

| Tool / Technology | Purpose |
|-------------------|---------|
| SQL Server Management Studio | Data Cleaning & Transformation |
| Power BI | Dashboard & Visualization |
| Python | Machine Learning |
| Pandas & NumPy | Data Processing |
| Scikit-learn | Random Forest Model |
| Matplotlib & Seaborn | Data Visualization |
| Jupyter Notebook | ML Development |

---

# 📈 Summary Dashboard

The Summary Dashboard provides detailed insights into customer churn patterns.

### Dashboard Features

- Total Customers
- Total Churn
- Churn Rate
- New Joiners
- Churn by Gender
- Churn by Age Group
- Churn by Contract Type
- Churn by Internet Type
- Churn by Payment Method
- Churn by State
- Churn by Services
- Churn by Tenure Group

### Key Metrics

| Metric | Value |
|--------|-------|
| Total Customers | 6.4K+ |
| Total Churn | 2K |
| Churn Rate | 27% |

---

## 📷 Summary Dashboard Preview

![Summary Dashboard](Images/Summary.png)

---

# 🤖 Churn Prediction Dashboard

The Prediction Dashboard visualizes customers predicted to churn using a Machine Learning model.

### Dashboard Features

- Predicted Churners Count
- Customer Risk Profiles
- State-wise Churn Prediction
- Prediction by:
  - Age Group
  - Contract Type
  - Payment Method
  - Marital Status
  - Tenure Group

### Prediction Result

| Metric | Value |
|--------|-------|
| Predicted Churners | 378 Customers |

---

## 📷 Prediction Dashboard Preview

![Prediction Dashboard](Images/Prediction.png)

---

# 🧠 Machine Learning Model

A Random Forest Classifier was used to predict customer churn.

### ML Workflow

- Data preprocessing
- Feature encoding
- Train-test split
- Model training
- Prediction generation
- Feature importance analysis

### Libraries Used

```python
pandas
numpy
scikit-learn
matplotlib
seaborn
```

---

# 📌 Key Business Insights

- Customers with Month-to-Month contracts had the highest churn rate
- Fiber Optic users showed significantly higher churn
- Customers using Mailed Check payment methods were more likely to churn
- Lower tenure customers had higher churn probability
- Certain states showed noticeably higher churn trends

---

# 🎯 Future Improvements

- Deploy the ML model using Streamlit
- Add real-time churn prediction
- Compare multiple ML algorithms
- Improve dashboard interactivity
- Automate the data pipeline
