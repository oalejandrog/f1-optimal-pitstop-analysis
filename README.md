# Optimal Pit-Stop Prediction in Formula 1

This project explores how **machine learning** can predict the **optimal time for pit stops** in Formula 1 races using historical data from 1950–2024.  
It aims to identify when a driver’s performance degradation justifies a pit stop that maximizes post-pit recovery and overall race efficiency.

---

## Objective

To develop a predictive model that determines the best moment for a pit stop using telemetry and race data, demonstrating how data-driven strategy can support engineering decisions in motorsport.

---

## Dataset

Data come from the [Formula 1 World Championship (1950–2024) dataset](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020).  
It includes four main components:

- **Lap Times:** per-lap durations and race progress  
- **Pit Stops:** lap number and pit duration  
- **Races:** circuit metadata and race year  
- **Drivers:** demographic data such as age and nationality  

Each record represents a driver-lap enriched with context.

---

## Feature Engineering

New features were created to capture race dynamics:

- `lap_progress` → position within the race  
- `lap_time_ms_diff` → difference from the previous lap  
- `pit_duration_ms` → time spent in the pit lane  
- `driver_age` → derived from race year and birth year  

The target variable `is_optimal_pit` identifies pit stops that resulted in strong post-pit performance.

---

## Modeling

Several supervised learning algorithms were tested, including:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  
- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)

Data were split into training and testing sets with balanced classes.  
Models were evaluated with standard metrics such as **ROC-AUC**, **Precision–Recall**, **F1-score**, and **Accuracy**.

---

## Model Interpretation

Model explainability was achieved using **SHAP (SHapley Additive exPlanations)** to identify the most influential features affecting pit-stop decisions.  
In general:
- **Lap Time Difference** and **Pit Duration** had the greatest impact.  
- **Lap Progress** and **Driver Age** played minor roles.  

---

## Key Insights

- Lap degradation patterns are strong indicators of when to pit.  
- Short, consistent pit durations lead to better outcomes.  
- Optimal timing varies per race; no fixed lap window guarantees success.

---

## Limitations & Future Work

- Contextual factors (weather, tire type, traffic) not yet included.  
- Each pit stop treated independently; sequential dependency not modeled.  
- Future improvements may include:
  - Integrating tire and weather telemetry  
  - Balancing data via resampling techniques  
  - Applying sequence-based models like **LSTM** or **Temporal XGBoost**

---

## Conclusion

Machine-learning ensembles—especially **Random Forest** and **XGBoost**—can effectively predict optimal pit-stop timing with interpretable insights.  
This approach provides a scalable framework for **data-informed race strategy optimization** in Formula 1.

---

## References

- [Formula 1 World Championship (1950–2024) – Kaggle Dataset](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)  