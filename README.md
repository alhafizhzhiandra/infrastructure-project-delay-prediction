Infrastructure Project Monitoring & Delay Risk Pipeline

An automated Python pipeline to clean raw project tracking exports, calculate contract delays, and flag early schedule risks before contract deadlines expire.

Problem

Tracking dozens of multi-region infrastructure projects manually through spreadsheet exports is time-consuming and prone to errors—especially when filtering out test entries, completed projects, and calculating schedule deviations one by one.

What This Script Does

1. Data Cleaning: Removes [Dummy]/test rows, filters out completed projects (100% realization), and standardizes date and percentage formats.
2. Delay & Deviation Tracking: Computes overdue contract days and progress variance (Actual - Planned) to prioritize follow-up evaluations.
3. Early Delay Risk Estimation: Calculates each project's daily progress rate (Actual % / Days Elapsed) to estimate remaining completion days and flag projects likely to miss their deadline.

Tech Stack

• Language: Python 3 (Pandas, NumPy)
• Visualization: Tableau Public
• Environment: Google Colab

Repository Files

• Project_Monitoring_Delay_Prediction.ipynb — Main notebook containing the cleaning, feature engineering, and risk classification logic.
• dummy_projects_export.xlsx — Anonymized raw export dataset used as pipeline input.
• Hasil_Analisis_Portofolio.xlsx — Cleaned output dataset ready for Tableau visualization.

Data Privacy Note

All datasets in this repository have been anonymized and numerically transformed. No confidential company data is included.
Zhiandra Alhafizh Muhshi — Data Science Undergraduate
