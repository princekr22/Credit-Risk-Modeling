# Smart Credit Risk Modeling System

# 💳 Credit Risk Modeling using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-orange?logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-success)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-red?logo=streamlit)

---

# 📌 Project Overview

Credit Risk Modeling is an end-to-end Machine Learning project that predicts the probability of loan default using customer, loan, and credit bureau information. The project also generates a **Credit Score (300–900)** and assigns a **Credit Rating** (Poor, Average, Good, Excellent), enabling financial institutions to make informed lending decisions.

The solution includes a complete ML pipeline—from data preprocessing and feature engineering to model training, evaluation, and deployment through an interactive **Streamlit** web application.

---

# 🎯 Business Problem

Financial institutions process thousands of loan applications every day. Incorrect lending decisions can lead to significant financial losses due to customer defaults.

This project helps lenders:

- Predict the probability of loan default.
- Assess customer creditworthiness.
- Generate credit scores and ratings.
- Improve risk assessment and loan approval decisions.

---

# 🚀 Key Features

- End-to-End Machine Learning Pipeline
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Selection (VIF, WOE & IV)
- Handling Imbalanced Dataset
- Multiple Machine Learning Models
- Hyperparameter Optimization
- Credit Score Generation (300–900)
- Credit Rating Classification
- Interactive Streamlit Web Application
- Real-Time Prediction System

---

# 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn, XGBoost |
| Hyperparameter Tuning | RandomizedSearchCV, Optuna |
| Model Deployment | Streamlit |
| Model Storage | Joblib |

---

# 📂 Dataset

The project combines three datasets containing customer, loan, and credit bureau information.

### Customer Data
- Age
- Income
- Residence Type
- Bank Balance
- Number of Dependents
- Address History

### Loan Data
- Loan Amount
- Loan Tenure
- Loan Type
- Loan Purpose
- Processing Fee
- Principal Outstanding

### Credit Bureau Data
- Credit Utilization Ratio
- Delinquency Information
- Number of Open Accounts
- DPD (Days Past Due)
- Enquiry Count
- Previous Credit History

---

# 🏗️ Project Workflow

```text
Customer Data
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
Feature Selection
      │
      ▼
Handle Class Imbalance
      │
      ▼
Model Training
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Model Evaluation
      │
      ▼
Save Model
      │
      ▼
Streamlit Web Application
      │
      ▼
Default Probability
      │
      ▼
Credit Score & Rating
```

---

# 📊 Data Preprocessing

The dataset was cleaned and prepared before model training using the following steps:

- Handling Missing Values
- Removing Duplicate Records
- Data Type Validation
- Outlier Detection & Treatment
- Train-Test Split
- Feature Scaling
- Categorical Feature Encoding

---

# 📈 Exploratory Data Analysis (EDA)

EDA was performed to better understand the data and identify important trends.

The analysis included:

- Missing Value Analysis
- Feature Distribution
- Outlier Analysis
- Correlation Analysis
- Categorical Feature Analysis
- Target Variable Distribution
- Multicollinearity Detection

---

# ⚙️ Feature Engineering

Several domain-specific features were created to improve model performance.

| Feature | Description |
|---------|-------------|
| Loan-to-Income Ratio | Loan Amount / Annual Income |
| Delinquency Ratio | Measures repayment delays |
| Average DPD per Delinquency | Average Days Past Due for delayed payments |

These engineered features capture customer repayment behavior more effectively than the original variables.

---

# 🔍 Feature Selection

Feature selection was performed using statistical and business-driven techniques.

- Variance Inflation Factor (VIF)
- Weight of Evidence (WOE)
- Information Value (IV)

These techniques helped remove redundant features, reduce multicollinearity, and improve model interpretability.

---

# ⚖️ Handling Class Imbalance

Since loan default datasets are naturally imbalanced, multiple balancing strategies were evaluated.

- Original Dataset
- Random Under Sampling
- SMOTE + Tomek Links

Different models were trained using these approaches and compared to select the best-performing solution.

---

# 🤖 Machine Learning Models

The following algorithms were trained and evaluated:

- Logistic Regression (Baseline Model)
- Random Forest
- XGBoost

The final model was selected based on business and statistical evaluation metrics rather than accuracy alone.

# 🎯 Hyperparameter Tuning

To improve model performance and reduce overfitting, hyperparameter optimization was performed using:

- **RandomizedSearchCV** – Efficiently searches the parameter space with lower computational cost.
- **Optuna** – Performs intelligent optimization to identify the best-performing hyperparameters.

The optimized model demonstrated better predictive performance than the baseline models.

---

# 📈 Model Evaluation

Multiple evaluation metrics were used to assess the model's performance.

| Metric | Purpose |
|--------|---------|
| ROC-AUC | Measures the model's ability to distinguish between default and non-default customers. |
| KS Statistic | Evaluates the separation between good and bad borrowers. |
| Gini Coefficient | Measures the overall predictive power of the model. |
| Rank Ordering | Validates whether high-risk customers receive lower credit scores. |
| Feature Importance | Identifies the most influential features for prediction. |

These metrics provide a comprehensive evaluation of the model beyond simple accuracy.

---

# 💳 Credit Score Generation

The model predicts the **probability of default**, which is then converted into a **Credit Score (300–900)** and a corresponding **Credit Rating**.

### Workflow

```text
Customer Details
       │
       ▼
Model Prediction
       │
       ▼
Default Probability
       │
       ▼
Credit Score (300–900)
       │
       ▼
Credit Rating
```

### Credit Rating

| Credit Score | Rating |
|--------------|---------|
| 300 – 499 | Poor |
| 500 – 649 | Average |
| 650 – 749 | Good |
| 750 – 900 | Excellent |

---

# 🌐 Streamlit Web Application

A user-friendly **Streamlit** application was developed for real-time credit risk prediction.

### User Inputs

- Age
- Annual Income
- Loan Amount
- Loan Tenure
- Average DPD
- Delinquency Ratio
- Credit Utilization Ratio
- Number of Open Accounts
- Residence Type
- Loan Purpose
- Loan Type

### Output

- Default Probability
- Credit Score
- Credit Rating

---

# 📁 Project Structure

```text
Credit-Risk-Modeling/
│
├── artifacts/
│   └── model_data.joblib
├── data/
│   ├── customers.csv
│   ├── loans.csv
│   └── bureau_data.csv
├── credit_risk_model_codebasics.ipynb
├── main.py
├── prediction_helper.py
├── requirements.txt
└── README.md
```

---

# ▶️ Installation & Usage

Clone the repository:

```bash
git clone https://github.com/princekr22/Credit-Risk-Modeling.git
```

Navigate to the project directory:

```bash
cd Credit-Risk-Modeling
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run main.py
```

---

# 📷 Application Preview

Add screenshots of:

- Home Page
- Input Form
- Prediction Result
- ROC Curve
- Feature Importance

---

# 💼 Business Impact

This project demonstrates how Machine Learning can support financial institutions by:

- Predicting loan default risk.
- Improving credit assessment.
- Generating interpretable credit scores.
- Supporting data-driven lending decisions.

---

# 🏆 Skills Demonstrated

- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Selection (VIF, WOE, IV)
- Machine Learning
- Hyperparameter Tuning
- Credit Risk Analytics
- Model Evaluation
- Streamlit Deployment

---

# 📚 Libraries Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Optuna
- Matplotlib
- Seaborn
- Streamlit
- Joblib

---

# 🔮 Future Improvements

- Deploy on Streamlit Cloud or AWS
- Build REST APIs using FastAPI
- Integrate Explainable AI (SHAP/LIME)
- Containerize using Docker
- Implement CI/CD for automated deployment

---

# 👨‍💻 Author

**Prince Kumar**

If you found this project useful, consider giving it a ⭐ on GitHub.

---

# 📄 License

This project is developed for educational and portfolio purposes. Feel free to explore, modify, and extend it for learning or research.
