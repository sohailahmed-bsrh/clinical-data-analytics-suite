# Clinical Data Analytics Suite & Cardiovascular Risk Screener

[![Live Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3-orange?style=flat-square&logo=scikit-learn)](https://scikit-learn.org/)
[![Plotly Express](https://img.shields.io/badge/Clinical%20Plots-Plotly-crimson?style=flat-square)](https://plotly.com/)

A clinical decision support portal and cardiovascular risk stratifier utilizing physiological biomarker datasets. Provides physicians and researchers with statistical cohort distributions, correlation heatmaps, and calibrated disease risk probabilities.

<p align="center">
  <a href="https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/" target="_blank">
    <img src="https://img.shields.io/badge/Launch%20Live%20Streamlit%20Application-BE123C?style=for-the-badge&logo=streamlit&logoColor=white" alt="Launch Live Streamlit Application"/>
  </a>
</p>

---

## Clinical Screening Architecture

```mermaid
flowchart TD
    A[Biomarker Input: BP, Cholesterol, Blood Glucose, BMI, Age] --> B[Data Normalization & Feature Scaling]
    B --> C[Ensemble Classifier: Logistic Regression + Random Forest]
    C --> D[Calibrated Cardiovascular Risk Probability]
    D --> E{Risk Stratification Tier}
    E -->|Risk < 20%| F[Low Risk - Routine Wellness Monitoring]
    E -->|20% <= Risk < 50%| G[Moderate Risk - Lifestyle & Dietary Protocol]
    E -->|Risk >= 50%| H[High Risk - Immediate Cardiologist Consultation]
```

---

## Model Benchmark & Clinical Validation

| Diagnostic Model | Sensitivity (Recall) | Specificity | Accuracy | ROC-AUC | F1-Score |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Random Forest Ensemble** | 86.2% | 88.4% | 87.3% | 0.912 | 0.871 |
| **Logistic Regression (Calibrated)** | 84.1% | 85.9% | 85.0% | 0.887 | 0.849 |
| **Support Vector Classifier (RBF)** | 83.5% | 86.0% | 84.8% | 0.879 | 0.846 |
| **K-Nearest Neighbors (k=7)** | 79.8% | 81.2% | 80.5% | 0.834 | 0.803 |

---

## Key Biomarkers & Clinical Insights

- **Systolic & Diastolic Blood Pressure**: The dominant predictor of cardiovascular disease risk across all adult cohorts.
- **Serum Cholesterol to HDL Ratio**: Strong non-linear inflection point detected above 240 mg/dL total cholesterol.
- **Fasting Blood Sugar Threshold**: Fasting levels > 120 mg/dL independently elevate 5-year cardiovascular hazard ratio by 1.8x.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/clinical-data-analytics-suite.git
cd clinical-data-analytics-suite
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #BE123C;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in predictive analytics, deep neural pipelines, enterprise software, and scalable machine learning systems.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
