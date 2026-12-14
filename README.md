# Formula 1 Race Pace Prediction — Supervised Machine Learning Regression Project

## Project Overview
This project investigates the prediction of **Formula 1 Fastest Race Lap Speed (`fastestLapSpeed`, km/h)**—a continuous numerical measure of race pace—across the modern Pirelli/DRS/Pit-Stop era (**2011–2026**, with 2006–2010 used strictly as a warm-up history window) using relational World Championship data.

## Dataset
- **Source:** Formula 1 World Championship (1950–2026) Relational Dataset (Ergast Motor Racing Data / Kaggle).
- **Location:** `./data/` (14 relational CSV tables, including `results.csv`, `races.csv`, `qualifying.csv`, `pit_stops.csv`, `circuits.csv`, `drivers.csv`, `constructors.csv`, `driver_standings.csv`, `constructor_standings.csv`, and `status.csv`).
- **Study Scope:** 2011–2024 seasons (**5,722** valid driver-race observations across **288 Grands Prix**, **74 drivers**, **22 constructors**, and **35 circuits** after removing 258 entries lacking a recorded fastest lap speed due to Lap-1 retirements or DNS).

## Repository Structure
```text
formula1_ml_project/
├── data/                              # 14 raw Formula 1 CSV tables
├── Formula1_Race_Pace_ML_Project.ipynb# Executed Jupyter Notebook (headings, summaries, code & inline plots)
├── Formula1_Race_Pace_ML_Project.py   # Standalone Python script version with section headers & summaries
├── src/
│   ├── __init__.py
│   ├── data_preprocessing.py          # Relational joins, cleaning, leak-free chronological features
│   ├── eda.py                         # EDA summary statistics and Figures 1-3
│   └── train_evaluate.py              # 5-fold CV, RFE, GridSearchCV, temporal 2024 holdout, Figures 4-6
├── outputs/
│   ├── figures/                       # High-DPI PNG charts (fig1..fig6)
│   ├── Formula1_Race_Pace_ML_Report.docx
│   ├── Formula1_Race_Pace_Presentation.pptx
│   ├── full_project_results.json      # Complete observed metrics & metadata
│   ├── model_comparison_summary.csv
│   ├── rfe_feature_ranking.csv
│   ├── best_model_feature_importances.csv
│   └── worst_prediction_errors.csv
├── main.py                            # End-to-end modular ML pipeline runner
├── build_notebook.py                  # Generator for the Jupyter Notebook
├── generate_report.py                 # Generates the academic Word report (.docx)
├── generate_ppt.py                    # Generates the 16:9 PowerPoint deck (.pptx)
├── requirements.txt                   # Python dependencies
└── README.md
```

## How to Run
1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Run the end-to-end ML pipeline (preprocessing, EDA, 5-fold CV, RFE, GridSearchCV, plots):**
   ```bash
   python main.py
   ```
