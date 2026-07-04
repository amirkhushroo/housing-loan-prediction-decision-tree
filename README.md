# 🏠 Housing Loan Prediction using Decision Tree

## 📖 Project Overview

This project uses the **Decision Tree Classifier** to predict whether a bank customer has a housing loan based on demographic and banking-related information.

The project follows the complete Machine Learning workflow, including data preprocessing, feature selection, categorical encoding, model training, prediction, and evaluation.

---

## 🎯 Objective

To build a classification model that predicts whether a customer has a **housing loan**.

Target Variable:

```
housing
```

Prediction:

- Yes → Customer has a housing loan
- No → Customer does not have a housing loan

---

## 📊 Dataset

The project uses the Bank Marketing dataset.

### Features Used

- Age
- Job
- Marital Status
- Education
- Balance
- Contact
- Day
- Month
- Duration
- Campaign
- Previous Contacts
- Previous Outcome
- Other customer-related information

### Removed Columns

- housing (Target Variable)
- loan
- default
- y

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Algorithm

**Decision Tree Classifier**

Decision Trees classify data by learning decision rules from the training dataset. 
They are easy to understand, require little data preprocessing, and can handle both numerical and categorical features.

---

## ⚙️ Workflow

1. Import libraries
2. Load dataset
3. Data preprocessing
4. Feature selection
5. Encode categorical variables
6. Train-Test Split
7. Train the Decision Tree model
8. Make predictions
9. Evaluate model performance

---

## 📈 Evaluation Metric

- Accuracy Score

---

## 📁 Project Structure

```
housing-loan-prediction-decision-tree/
│
├── Housing_Loan_Prediction_Model.ipynb
├── bank.csv
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

```bash
git clone https://github.com/your-username/housing-loan-prediction-decision-tree.git
```

```bash
cd housing-loan-prediction-decision-tree
```

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook
```

---

## 📦 Required Libraries

- pandas
- numpy
- scikit-learn
- jupyter

---

## 🔮 Future Improvements

- Random Forest Classifier
- XGBoost
- AdaBoost
- Hyperparameter Tuning
- Cross Validation
- Streamlit Deployment

---

## 👨‍💻 Author

**Amir Khushroo**

B.Tech (Computer Science & Engineering – Data Science & AI)

Aspiring Data Analyst | Machine Learning Enthusiast

---

⭐ If you found this project useful, consider giving it a Star.
