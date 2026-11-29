# Clinical Data Analytics Suite & Cardiovascular Risk Screener

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-F7931E.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Status: Production](https://img.shields.io/badge/Status-Production%20Live-brightgreen.svg)](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)

## Executive Overview
The **Clinical Data Analytics Suite** is an enterprise-grade clinical decision support and epidemiological intelligence platform. Designed for healthcare practitioners, clinical researchers, and hospital administrators, it bridges raw patient electronic health records (EHR) with predictive machine learning algorithms to screen for cardiovascular disease risks, hemodynamic anomalies, and diagnostic biomarker correlations.

> **Live Production Application:** [Launch Clinical Analytics App](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)

---

## Architectural Workflow & ML Pipeline

```mermaid
flowchart LR
    A[Patient Biomarkers & EHR] --> B[Data Normalization & Imputation]
    B --> C[Statistical Risk Scoring Engine]
    C --> D[Supervised Ensemble Classifier]
    D --> E[Clinical Decision Stratification]
    E --> F[Interactive Streamlit Dashboard]
```

---

## Core Analytics & Interactive Capabilities

1. **Epidemiological Risk Screening**:
   - Multi-variate patient assessment incorporating resting blood pressure, total serum cholesterol, fasting blood sugar, and exercise-induced angina.
   - Dynamic Framingham and clinical risk scoring with stratified risk tiers: Low Risk (<15%), Moderate Risk (15-30%), High Risk (>30%).

2. **Diagnostic Biomarker Correlation**:
   - Real-time scatter plots and correlation matrices evaluating ST segment depression (`Oldpeak`), slope of peak exercise ST segment, and max heart rate achieved (`Thalach`).
   - Distribution curves by age brackets (20-39, 40-59, 60+) and gender.

3. **Interactive Simulation & Sensitivity Analysis**:
   - Allows clinicians to adjust modifiable biomarkers (systolic BP, cholesterol) in real-time to visualize projected cardiovascular risk reduction.

---

## Clinical Feature Matrix & Data Dictionary

| Variable | Type | Clinical Description | Reference Range / Units |
|---|---|---|---|
| `Age` | Integer | Chronological age of the patient | 29 - 77 years |
| `Sex` | Binary | Biological sex | 1 = Male, 0 = Female |
| `Chest Pain Type (cp)` | Categorical | Angina symptoms classification | Typical Angina, Atypical, Non-anginal, Asymptomatic |
| `Resting BP (trestbps)` | Float | Resting blood pressure at admission | 94 - 200 mmHg |
| `Cholesterol (chol)` | Float | Total serum cholesterol level | 126 - 564 mg/dL |
| `Fasting BS (fbs)` | Binary | Fasting blood sugar level > 120 mg/dL | 1 = True, 0 = False |
| `Resting ECG (restecg)`| Categorical | Resting electrocardiographic findings | Normal, ST-T wave anomaly, LV hypertrophy |
| `Max Heart Rate (thalach)`| Integer | Maximum heart rate achieved during exercise | 71 - 202 bpm |
| `Exercise Angina (exang)` | Binary | Exercise induced angina symptoms | 1 = Yes, 0 = No |
| `ST Depression (oldpeak)` | Float | ST depression induced by exercise vs rest | 0.0 - 6.2 mm |

---

## Model Benchmark & Validation

| Classifier Model | Accuracy | Precision (Cardio Positive) | Recall / Sensitivity | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest Classifier** | **88.52%** | **0.87** | **0.91** | **0.89** | **0.941** |
| Gradient Boosting (XGBoost) | 86.89% | 0.85 | 0.89 | 0.87 | 0.928 |
| Logistic Regression (L2 Penalty) | 85.25% | 0.84 | 0.88 | 0.86 | 0.915 |
| Support Vector Classifier (RBF) | 83.61% | 0.82 | 0.86 | 0.84 | 0.897 |

---

## Local Deployment & Execution

```bash
# 1. Clone repository
git clone https://github.com/sohailahmed-bsrh/clinical-data-analytics-suite.git
cd clinical-data-analytics-suite

# 2. Configure virtual environment
python -m venv venv
venv\Scripts\activate  # On Linux/macOS: source venv/bin/activate

# 3. Install production dependencies
pip install -r requirements.txt

# 4. Launch interactive dashboard
streamlit run app.py
```

---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="120" height="120" style="border-radius: 50%; border: 3px solid #4F46E5; box-shadow: 0 4px 14px rgba(0,0,0,0.25);" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><b>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</b></p>
  <p><i>Building enterprise machine learning pipelines, predictive healthcare systems, and scalable full-stack AI applications.</i></p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=for-the-badge&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-FF4B4B?style=for-the-badge&logo=streamlit" alt="Portfolio"/>
    </a>
    <a href="https://linkedin.com" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-Sohail%20Ahmed-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"/>
    </a>
    <a href="https://kaggle.com" target="_blank">
      <img src="https://img.shields.io/badge/Kaggle-sohailahmed-20BEFF?style=for-the-badge&logo=kaggle" alt="Kaggle"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=for-the-badge&logo=gmail" alt="Email"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=for-the-badge&logo=whatsapp" alt="WhatsApp"/>
    </a>
  </p>
</div>

---

### License
This project is open-source under the [MIT License](LICENSE). Built for academic, industrial research, and clinical analytics benchmarks.
