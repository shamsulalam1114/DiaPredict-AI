# 🩺 DiaPredict AI — Diabetes Risk Prediction System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-1.x-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-1.5.0-F7931E?logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-Enabled-green" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

> **DiaPredict AI** is a clinical decision-support web application that predicts diabetes risk using a pre-trained stacking ensemble model. It provides WHO-aligned rule-based explanations and generates downloadable PDF reports for healthcare professionals.

---

## 🌐 Live Demo

> Deploy on [Streamlit Cloud](https://streamlit.io/cloud) by connecting this repo and setting `app.py` as the entry point.

---

## 📸 Screenshots

| Prediction Tab | Clinical Interpretation Tab |
|---|---|
| Patient form → Risk card → Risk indicator table | WHO-sourced feature explanations per category |

---

## ✨ Features

- 🔮 **Real-time diabetes risk prediction** using a trained stacking ensemble (scikit-learn + XGBoost)
- 📊 **Risk stratification** into Low / Moderate / High categories
- 🧠 **WHO-aligned rule-based explanations** — flags clinically significant feature values
- 📄 **Downloadable PDF Report** — includes patient inputs, prediction result, and clinical interpretation table
- 🏥 **Clinical Reference Tab** — detailed WHO-sourced explanations for all 10 input features
- 🎨 **Clean white medical UI** — optimized for clinical settings

---

## 🩻 Input Features

| Feature | Type | Description |
|---|---|---|
| Age (years) | Numeric | Patient age — risk increases after 45 |
| Pulse Rate (per min) | Numeric | Heart rate |
| Systolic BP (mmHg) | Numeric | Upper blood pressure reading |
| Diastolic BP (mmHg) | Numeric | Lower blood pressure reading |
| Glucose Level (mg/dL) | Numeric | Fasting plasma glucose |
| Height (cm) | Numeric | Used to compute BMI |
| Weight (kg) | Numeric | Used to compute BMI |
| Body Mass Index (kg/m²) | Numeric | WHO: ≥30 = Obese, 25–29.9 = Overweight |
| Patient is Hypertensive? | Categorical (Yes/No) | Prior hypertension diagnosis |
| Diagnostic Label | Categorical (Normal / Prediabetes / Diabetes) | Previous diagnostic status |

---

## 🤖 Model Architecture

The prediction model (`best_global_stacking_model.pkl`) is a **global stacking ensemble** trained using `scikit-learn`:

```
Base Estimators (Layer 1)
├── Logistic Regression
├── Random Forest Classifier
└── XGBoost Classifier
          ↓
Meta Estimator (Layer 2)
└── Logistic Regression (stacking final estimator)
```

**Risk Thresholds (probability of diabetes):**

| Probability | Risk Label |
|---|---|
| < 0.40 | 🟢 Low Risk |
| 0.40 – 0.70 | 🟡 Moderate Risk |
| ≥ 0.70 | 🔴 High Risk |

---

## 🏥 WHO-Aligned Clinical Rules

The rule-based explanation engine flags features exceeding WHO-defined thresholds:

| Feature | WHO Threshold | Condition |
|---|---|---|
| Age | > 45 years | Increased T2D risk |
| Fasting Glucose | ≥ 126 mg/dL | Diabetes range |
| Fasting Glucose | 100–125 mg/dL | Prediabetes (IFG) |
| BMI | ≥ 30 kg/m² | Obese |
| BMI | 25–29.9 kg/m² | Overweight |
| Systolic BP | ≥ 140 mmHg | Hypertension Stage 2 |
| Diastolic BP | ≥ 90 mmHg | Hypertension Stage 2 |
| Hypertension flag | = Yes | Established hypertension |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher (tested on Python 3.12)
- `pip` package manager

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/shamsulalam1114/DiaPredict-AI.git
cd DiaPredict-AI

# 2. Create and activate a virtual environment (recommended)
python -m venv .venv

# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Running the App

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501` in your browser.

---

## 📂 Project Structure

```
DiaPredict-AI/
├── app.py                          # Main Streamlit application (643 lines)
├── best_global_stacking_model.pkl  # Pre-trained stacking ensemble model (~10 MB)
├── requirements.txt                # Python dependencies
├── .gitignore                      # Git ignore rules
└── README.md                       # Project documentation
```

---

## 📦 Dependencies

```
scikit-learn==1.5.0
streamlit
pandas
fpdf2
numpy
joblib
xgboost
```

> **Note:** This project requires `pandas >= 2.2`. The `pd.to_numeric(errors='ignore')` API was removed in pandas 2.2+ and has been replaced with a `try/except` pattern in this codebase.

---

## 📄 PDF Report

After clicking **Predict**, a downloadable PDF report is generated containing:
1. **Patient Input Values** — all 10 features with display-friendly labels
2. **Prediction Result** — risk label and percentage (color-coded)
3. **High-Risk Indicators & Clinical Interpretation** — flagged features with WHO-sourced explanations

---

## ⚠️ Disclaimer

> **DiaPredict AI is intended for clinical decision support only.**
> It is NOT a substitute for professional medical diagnosis, treatment, or advice.
> All predictions should be interpreted by a qualified healthcare professional.
> The model's predictions are probabilistic and may not apply to all individuals.

---

## 🔬 Clinical References

- [WHO — Diabetes Fact Sheet](https://www.who.int/news-room/fact-sheets/detail/diabetes)
- [WHO — Hypertension Fact Sheet](https://www.who.int/news-room/fact-sheets/detail/hypertension)
- [WHO — Obesity and Overweight](https://www.who.int/news-room/fact-sheets/detail/obesity-and-overweight)
- [WHO — Glucose Indicator Metadata](https://www.who.int/data/gho/indicator-metadata-registry/imr-details/2380)
- [CDC — Diabetes Risk Factors](https://www.cdc.gov/diabetes/basics/risk-factors.html)

---

## 👤 Author

**Shamsul Alam**
- GitHub: [@shamsulalam1114](https://github.com/shamsulalam1114)

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
