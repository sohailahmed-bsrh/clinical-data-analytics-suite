# Clinical Data Analytics Suite & Cardiovascular Risk Screener

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Status: Production](https://img.shields.io/badge/Status-Production%20Live-brightgreen.svg)](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)

## Executive Overview
An enterprise clinical decision support and epidemiological intelligence system for evaluating cardiovascular risk factors, hemodynamic biomarkers, and patient risk profiles.

🔗 **Live Public Application:** [https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)

---

## Key Features & Analytics Capabilities
- **Diagnostic**: Diagnostic Epidemiological Dashboard with cohort segmentation by age and gender.
- **Biomarkers**: Biomarkers & Hemodynamics correlation analysis across blood pressure and cholesterol tiers.
- **Interactive**: Interactive Cardiovascular Risk Screener for real-time patient parameter evaluation.
- **Model**: Model Diagnostics featuring ROC curves, feature importances, and classification metrics.
- **Clinical**: Clinical Documentation and risk management recommendations.

---

## Dataset & Model Specifications

- **Dataset Description:** UCI Heart Disease Repository (920 patient records, 16 clinical biomarkers including resting blood pressure, cholesterol, resting ECG, and fluoroscopy).
- **Model Architecture & Methodology:** Pre-trained ensemble pipeline combining Random Forest and Gradient Boosting classifiers, serialized and validated with ROC-AUC evaluation.
- **Interface & Framework:** Built with Python, Streamlit, Plotly Express, and Scikit-Learn / Ultralytics.

---

## Local Setup & Installation

To run this application locally on your workstation:

```bash
# 1. Clone repository
git clone https://github.com/sohailahmed-bsrh/clinical-data-analytics-suite.git
cd clinical-data-analytics-suite

# 2. Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Streamlit application
streamlit run app.py
```

The application will launch in your browser at `http://localhost:8501`.

---

## Cloud Deployment

This repository is optimized for deployment on **Streamlit Community Cloud**:
- **Main file path:** `app.py`
- **Branch:** `main`
- **Python version:** 3.10+
- **Live Deployment URL:** [https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/](https://sohailahmed-bsrh-clinical-data-analytics-suite-app-z1qlhy.streamlit.app/)

---

## Author & Engineering Attribution

**Sohail Ahmed**  
AI & Data Science Engineer  
- **GitHub:** [@sohailahmed-bsrh](https://github.com/sohailahmed-bsrh)  
- **Portfolio:** [sohailahmed.devsil.com](https://sohailahmed.devsil.com)  
- **LinkedIn:** [sohail-ahmed-bsrh](https://linkedin.com/in/sohail-ahmed-bsrh)
