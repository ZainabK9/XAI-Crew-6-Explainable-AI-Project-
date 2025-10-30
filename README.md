# XAI-Crew-6-Explainable-AI-Project-
This project explores **Explainable Artificial Intelligence (XAI)** techniques applied to the **COMPAS recidivism dataset**, focusing on **fairness, interpretability, and ethical implications** in criminal sentencing predictions.  Developed as part of the ExAI course project (Crew 6) at Maastricht University.

The COMPAS dataset predicts the likelihood of violent recidivism.  
Our goal was to examine how transparent AI explanations (like **PDP** and **SHAP**) can influence **judges’ trust** in model predictions and to identify **bias or fairness issues** in risk assessments.

**Models used:**
- Decision Tree (for interpretability)
- Logistic Regression (for baseline comparison)
- Random Forest (bonus experiment)
  
**XAI methods applied:**
- **PDP (Partial Dependence Plots)** – global explanations  
- **SHAP (SHapley Additive Explanations)** – local explanations  

---

## Ethical Scenario

- **Dataset:** COMPAS (recidivism prediction)  
- **Audience:** Judges responsible for criminal sentencing  
- **Scenario type:** *Black Mirror* (risk of overreliance and manipulation of AI explanations)  
- **Main principle:** *Justice & fairness — avoiding disparate impact between groups*

---

## Analysis Pipeline

1. **EDA (Exploratory Data Analysis)** – identifying bias, missing data, and class imbalance  
2. **Data Preprocessing** – handling missing values, normalization  
3. **Model Training** – Decision Tree and Logistic Regression  
4. **Explainability Methods** – PDP and SHAP for feature-level interpretation  
5. **User Study Proposal** – testing how explanations affect judges’ trust in model outputs  

---

## Repository Contents

| File / Notebook | Description |
|-----------------|--------------|
| `EDA & Data Processing.ipynb` | Exploratory data analysis and dataset preparation |
| `Data_PreProcessing+ imputing.ipynb` | Imputation and cleaning |
| `Decision Tree with PDP-v2.ipynb` | Decision tree model and PDP visualizations |
| `Logistic Regression Model.ipynb` | Logistic regression and SHAP explanations |
| `random-forest-pyxai.ipynb` | Random forest model using PyXAI (Linux/Colab only) |
| `Crew 6 Final slides (ExAI Group).pdf` | Final presentation slides |
| `README.md` | Project documentation |

---

## Installation

```bash
pip install -r requirements.txt
