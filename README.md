# Medical Insurance Cost Prediction

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas\&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

### Predicting individual medical insurance charges using machine learning

An end-to-end regression project that analyses demographic and lifestyle factors associated with medical insurance costs.

</div>

---

## Project Overview

Medical insurance charges vary significantly based on personal, demographic, and lifestyle-related factors. Age, body mass index, smoking status, number of dependents, gender, and residential region can all influence the expected medical cost of an individual.

This project analyses a medical insurance dataset and develops machine-learning regression models to estimate insurance charges. It covers the complete data-science workflow, including data inspection, exploratory data analysis, preprocessing, model training, prediction, and performance evaluation.

---

## Problem Statement

Insurance providers need reliable methods to estimate future medical costs for policyholders. Manual estimation can be inconsistent and may fail to capture complex relationships between health-related factors and insurance charges.

The objective of this project is to build a regression model that predicts medical insurance charges based on the following features:

* Age
* Gender
* Body mass index
* Number of children
* Smoking status
* Residential region

---

## Project Objectives

* Inspect the quality and structure of the insurance dataset.
* Identify missing values, duplicates, and potential outliers.
* Analyse the distribution of medical insurance charges.
* Study the relationship between customer attributes and charges.
* Encode categorical variables for machine-learning models.
* Scale or transform numerical features when required.
* Train regression models to estimate medical costs.
* Compare model performance using standard regression metrics.
* Save the final trained model for future predictions.

---

## Key Features

* Data loading and validation
* Missing-value analysis
* Duplicate detection
* Statistical summary
* Exploratory data analysis
* Distribution visualisation
* Correlation analysis
* Categorical feature encoding
* Numerical feature preprocessing
* Train-test splitting
* Regression model training
* Model comparison
* Prediction evaluation
* Model serialization using Joblib

---

## Technologies Used

| Category                | Technology          |
| ----------------------- | ------------------- |
| Programming language    | Python              |
| Development environment | Jupyter Notebook    |
| Data manipulation       | Pandas, NumPy       |
| Data visualisation      | Matplotlib, Seaborn |
| Machine learning        | Scikit-learn        |
| Model persistence       | Joblib              |
| Version control         | Git and GitHub      |

---

## Dataset

The project uses a medical insurance dataset containing personal and insurance-related information.

### Dataset Features

| Column     | Description                  |
| ---------- | ---------------------------- |
| `age`      | Age of the insured person    |
| `sex`      | Gender of the insured person |
| `bmi`      | Body mass index              |
| `children` | Number of dependent children |
| `smoker`   | Smoking status               |
| `region`   | Residential region           |
| `charges`  | Medical insurance cost       |

### Target Variable

The target variable is:

```text
charges
```

It represents the medical insurance cost associated with an insured individual.

---

## Project Structure

```text
MEDICAL_INSURANCE_COST_PREDICTION/
│
├── 15_5_medical_insurance_cost_pred.ipynb
├── insurance.csv
├── requirements.txt
├── README.md
├── .gitignore
│
├── images/
│   ├── charges_distribution.png
│   ├── smoker_vs_charges.png
│   ├── actual_vs_predicted.png
│   └── correlation_heatmap.png
│
└── models/
    └── medical_insurance_cost_model.pkl
```

> The exact dataset filename may vary. Update the notebook and README if your CSV file uses a different name.

---

## Machine-Learning Workflow

```text
Medical Insurance Dataset
            │
            ▼
      Data Inspection
            │
            ▼
      Data Cleaning
            │
            ▼
Exploratory Data Analysis
            │
            ▼
Categorical Feature Encoding
            │
            ▼
Numerical Feature Processing
            │
            ▼
      Train-Test Split
            │
            ▼
      Model Training
            │
            ▼
      Model Prediction
            │
            ▼
   Performance Evaluation
            │
            ▼
      Model Serialization
```

---

## Data Preprocessing

The project may use a Scikit-learn preprocessing pipeline containing:

* `OneHotEncoder` for categorical features
* `StandardScaler` for numerical features when required
* `ColumnTransformer` for applying different transformations to different columns
* `Pipeline` for combining preprocessing and model training

Example categorical features:

```text
sex
smoker
region
```

Example numerical features:

```text
age
bmi
children
```

---

## Exploratory Data Analysis

The notebook investigates:

* Distribution of insurance charges
* Distribution of age and BMI
* Smoking-status distribution
* Regional distribution
* Relationship between smoking and insurance charges
* Relationship between age and charges
* Relationship between BMI and charges
* Effect of the number of children on charges
* Correlation between numerical variables
* Potential outliers in BMI and insurance charges

---

## Machine-Learning Models

The project may compare regression algorithms such as:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

The final model should be selected based on its performance on unseen test data.

Update this section according to the models actually used in the notebook.

---

## Evaluation Metrics

The regression models are evaluated using:

### Mean Absolute Error

Mean Absolute Error measures the average absolute difference between actual and predicted insurance charges.

A lower value indicates better predictive performance.

### Mean Squared Error

Mean Squared Error gives greater weight to large prediction errors.

A lower value indicates better model performance.

### Root Mean Squared Error

Root Mean Squared Error expresses prediction error in the same unit as the target variable.

A lower value indicates more accurate predictions.

### R-squared Score

The R-squared score measures how much of the variation in insurance charges is explained by the model.

A value closer to `1` generally indicates stronger model performance.

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Mousam098/MEDICAL_INSURANCE_COST_PREDICTION.git
```

### 2. Move into the project directory

```bash
cd MEDICAL_INSURANCE_COST_PREDICTION
```

### 3. Create a virtual environment

```bash
python -m venv insuranceenv
```

### 4. Activate the environment

#### Windows

```bash
insuranceenv\Scripts\activate
```

#### Linux or macOS

```bash
source insuranceenv/bin/activate
```

### 5. Install project dependencies

```bash
pip install -r requirements.txt
```

### 6. Start Jupyter Notebook

```bash
python -m notebook
```

### 7. Open the notebook

Open:

```text
15_5_medical_insurance_cost_pred.ipynb
```

Select the correct Python kernel and run all cells.

---

## Dataset Placement

Place the dataset in the project root directory:

```text
MEDICAL_INSURANCE_COST_PREDICTION/
├── insurance.csv
└── 15_5_medical_insurance_cost_pred.ipynb
```

The notebook should load the dataset using a relative path:

```python
import pandas as pd

df = pd.read_csv("insurance.csv")
```

Avoid using a computer-specific path such as:

```python
pd.read_csv(
    r"C:\Users\username\Desktop\project\insurance.csv"
)
```

Relative paths allow the project to work after it is cloned from GitHub.

---

## Running the Project

After activating the environment, run:

```bash
python -m notebook
```

Inside Jupyter Notebook:

1. Open `15_5_medical_insurance_cost_pred.ipynb`.
2. Select the `Python Medical Insurance` kernel.
3. Choose **Restart Kernel and Run All Cells**.
4. Review the generated graphs and model results.
5. Save the completed notebook.

---

## Saving the Model

The trained model can be saved using Joblib:

```python
import joblib

joblib.dump(
    model,
    "models/medical_insurance_cost_model.pkl"
)
```

Load the saved model using:

```python
model = joblib.load(
    "models/medical_insurance_cost_model.pkl"
)
```

---

## Example Prediction

An example input may contain:

```python
sample_customer = {
    "age": 30,
    "sex": "male",
    "bmi": 27.5,
    "children": 1,
    "smoker": "no",
    "region": "southeast"
}
```

The trained model processes these values and generates an estimated insurance charge.

The exact prediction depends on the model, preprocessing pipeline, and training data.

---

## Expected Outputs

The notebook may generate:

* Dataset preview
* Dataset information
* Missing-value report
* Duplicate-value report
* Descriptive statistics
* Distribution plots
* Correlation heatmap
* Feature comparison graphs
* Model performance metrics
* Actual-versus-predicted graph
* Saved machine-learning model

---

## Project Limitations

* The dataset may not represent every country, insurer, or healthcare system.
* Predictions depend on the quality and size of the training data.
* Important medical and socioeconomic variables may not be available.
* The model should not be used as the sole basis for real insurance pricing decisions.
* Predictions are intended for educational and analytical purposes.

---

## Future Improvements

* Add additional regression models
* Compare XGBoost and LightGBM
* Perform hyperparameter tuning
* Add cross-validation
* Use SHAP for model explainability
* Build a Gradio or Streamlit user interface
* Create a Flask or FastAPI prediction API
* Add Docker support
* Deploy the application online
* Add automated testing
* Add a model performance dashboard

---

## GitHub Workflow

After making changes, use:

```bash
git add .
git commit -m "Update medical insurance cost prediction project"
git push
```

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/improvement
```

3. Commit your changes.

```bash
git commit -m "Add project improvement"
```

4. Push the branch.

```bash
git push origin feature/improvement
```

5. Open a pull request.

---

## Author

**Mousom Koley**

GitHub: [Mousam098](https://github.com/Mousam098)

---

## Disclaimer

This project is intended for educational and portfolio purposes. It does not provide medical, financial, actuarial, or insurance advice. The model output should not be used as the sole basis for real-world insurance decisions.

---

## Support

If this project is useful, consider starring the repository.
