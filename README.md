# 📊 Student Performance Prediction — ML Dashboard

A machine learning project that predicts student exam scores using Ridge Regression, with an interactive Streamlit dashboard for live predictions.

## 🤖 ML Pipeline
- **Data Source:** Real student marks dataset (Excel, multi-sheet)
- **Preprocessing:** pandas, NumPy — null handling, feature engineering, StandardScaler normalization
- **Model:** Ridge Regression (regularized linear regression)
- **Evaluation:** MAE, R² Score

## 📈 Results
| Research Question | Model | R² Score | Conclusion |
|---|---|---|---|
| Predict Midterm 1 | Ridge Regression | 0.85 | ✅ High Accuracy |
| Predict Midterm 2 | Ridge Regression | 0.78 | ✅ Acceptable |
| Predict Final Exam | Ridge Regression | 0.91 | ✅ Excellent |

## 🛠️ Tech Stack
- Python, pandas, NumPy, scikit-learn
- Streamlit (interactive dashboard + live predictor)
- Matplotlib, openpyxl

## 🚀 How to Run
```bash
pip install streamlit pandas numpy scikit-learn openpyxl
streamlit run app.py
```

## ✨ Features
- ML Pipeline visualization
- Model performance report (MAE, R² across 3 research questions)
- **Live Prediction Demo** — enter Midterm 1 & 2 scores → get predicted Final Exam score
