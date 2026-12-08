# 🏎️ PITPULSE

### Formula 1 Race Strategy Analysis & Lap Time Prediction

\<p align="center">   \<strong>DATA SCIENCE · MACHINE LEARNING · MOTORSPORT ANALYTICS\</strong> \</p>

\<p align="center">   \<em>Analyze. Predict. Optimize. Win.\</em> \</p>

---

## 📌 Project Overview

**PITPULSE** is a Data Science project focused on understanding Formula 1 race performance through pit stop strategy analysis and lap time prediction.

The project explores how pit stops, tire stint progression, and race conditions influence driver performance. It also develops Machine Learning regression models to predict lap times using historical race information.

The main objective is to transform Formula 1 race data into meaningful insights that support a better understanding of race strategy and performance.

## 🎯 Research Questions

This project investigates four main questions:

1. How do lap times change before and after a pit stop?
2. How does pit stop duration relate to estimated time loss and positions lost?
3. How does tire stint age affect lap time performance?
4. How does Jeddah Corniche Circuit compare with other Formula 1 circuits?

## 📊 Dataset & Data Audit

The project integrates multiple Formula 1 datasets, including:

- Lap Times
- Pit Stops
- Race Results
- Drivers and Constructors
- Circuits
- Tire Stints
- Weather Information

**Dataset coverage and preparation:**

- 364,130 cleaned lap records.
- 12,783 recorded pit stops in the analysis scope.
- 8,835 pit stops with clean analysis windows.
- 357,537 model-ready lap records.
- Historical race information used for exploratory analysis and modeling.

A mandatory data audit was performed to examine missing values, duplicate records, data types, key integrity, outliers, and consistency across related tables.

## ⚙️ Data Cleaning & Preprocessing

The preprocessing pipeline included:

- Handling missing and invalid pit stop durations.
- Recovering 70 pit stop durations from available text values.
- Classifying normal stops, long delays, red-flag stops, and invalid records.
- Converting lap times and pit stop durations into seconds.
- Integrating race, driver, and pit stop information.
- Engineering features such as stint age, previous lap time, and pit stop indicators.
- Validating relationships and record consistency across datasets.

Unusual lap times were retained rather than automatically removed, allowing the analysis to account for race disruptions.

## 🔍 Exploratory Data Analysis

The analysis focuses on:

**Pit Stop Impact:** Comparing lap times before and after pit stops.

**Pit Stop Time Loss:** Investigating the relationship between pit stop duration and estimated time loss.

**Tire Stint Analysis:** Exploring how lap times change as the stint progresses.

**Circuit Comparison:** Examining performance patterns at Jeddah Corniche Circuit compared with other circuits.

One key finding from the clean pit stop windows was an average pace improvement of approximately 1.59 seconds after a pit stop.

## 🤖 Machine Learning & Lap Time Prediction

A regression-based prediction pipeline was developed to estimate the current lap time using information available before the lap was completed.

Three approaches were evaluated:

- Previous Lap Baseline
- Linear Regression
- HistGradientBoosting Regressor

**Feature Engineering:**

The model uses 14 features, including historical lap information, race progress, previous lap disruptions, and reference pace.

**Time-Based Data Split:**

| Dataset    | Seasons   | Lap Records |
| ---------- | --------- | ----------: |
| Training   | 2011–2022 |     264,401 |
| Validation | 2023      |      23,956 |
| Testing    | 2024–2026 |      69,180 |

The test seasons were kept separate from model training and validation to evaluate performance on later seasons.

## 📈 Model Evaluation

HistGradientBoosting achieved the lowest Mean Absolute Error among the evaluated models on the held-out test set.

**Test results (2024–2026):**

| Metric             | HistGradientBoosting |
| ------------------ | -------------------: |
| MAE – All Laps     |              5.172 s |
| RMSE – All Laps    |             72.164 s |
| R² – All Laps      |               -0.214 |
| MAE – Normal Laps  |              1.736 s |
| RMSE – Normal Laps |             14.281 s |
| R² – Normal Laps   |               -0.213 |

The model also predicted 88.9% of normal test laps within ±2 seconds.

The evaluation highlights the challenges of predicting race performance under changing conditions and the importance of further improving model robustness.

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Analysis:** pandas, NumPy
- **Machine Learning:** scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / Google Colab

## 📂 Project Structure

```text
PITPULSE/
│
├── README.md
├── docs/
│   └── images/
│       └── pitpulse-banner.png
├── notebooks/
│   └── F1_Pit_Stop_Prediction.ipynb
├── data/
│   └── README.md
└── requirements.txt
```

## 🚀 Getting Started

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd PITPULSE-F1-Data-Analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter Notebook or Google Colab.

**Note:** The notebook currently uses Google Drive to locate the project data and saved models. Update the data paths and provide the required dataset files before running it in a new environment.

## 👥 Project Team

Developed as part of the Data Science for Sports course.

## 💡 Project Goal

Turning Formula 1 race data into meaningful insights through data analysis and predictive modeling.

**ANALYZE. PREDICT. OPTIMIZE. WIN.**
