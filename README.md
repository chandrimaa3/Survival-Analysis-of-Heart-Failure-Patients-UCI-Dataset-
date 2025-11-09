# 🫀 Survival Analysis of Heart Failure Patients (UCI Dataset)
## 📘 Project Overview

This project performs an in-depth survival analysis on a real-world clinical dataset of patients with heart failure. The primary objective is to identify key factors affecting patient survival time and estimate survival probabilities using various statistical models. The dataset, obtained from the UCI Machine Learning Repository, contains medical records of 299 patients who experienced heart failure.

Through this project, I aimed to apply statistical and machine learning techniques used in biostatistics and clinical data analysis, such as the Kaplan–Meier estimator, Cox Proportional Hazards Model, and Log-rank tests.

## 🎯 Objectives

+ To estimate the survival probability of heart failure patients over time.

+ To identify key prognostic factors influencing mortality (e.g., age, anaemia, ejection fraction, serum creatinine).

+ To compare survival curves between different patient subgroups.

+ To interpret model results in a clinical and public health context.

## 🧩 Dataset Information

Source: UCI Machine Learning Repository – Heart Failure Clinical Records Dataset

+ Number of Observations: 299
+ Number of Variables: 13

| Variable                 | Description                                               |
| ------------------------ | --------------------------------------------------------- |
| age                      | Age of the patient (years)                                |
| anaemia                  | Decrease of red blood cells or hemoglobin (boolean)       |
| creatinine_phosphokinase | Level of CPK enzyme (mcg/L)                               |
| diabetes                 | If the patient has diabetes (boolean)                     |
| ejection_fraction        | Percentage of blood leaving the heart at each contraction |
| high_blood_pressure      | If the patient has hypertension (boolean)                 |
| platelets                | Platelets count (kiloplatelets/mL)                        |
| serum_creatinine         | Level of serum creatinine (mg/dL)                         |
| serum_sodium             | Level of serum sodium (mEq/L)                             |
| sex                      | Male (1) / Female (0)                                     |
| smoking                  | Whether the patient smokes (boolean)                      |
| time                     | Follow-up period (days)                                   |
| DEATH_EVENT              | Death occurrence (1 = Yes, 0 = No)                        |

## ⚙️ Methodology
1. Data Preprocessing

   + Handled missing and inconsistent values.
   + Encoded categorical variables where necessary.
   + Verified data integrity and structure.

2. Exploratory Data Analysis (EDA)

   + Summary statistics and variable distributions.
   + Correlation heatmaps and pairwise relationships.
   + Survival event distribution visualizations.

3. Survival Modeling

   + Kaplan–Meier Estimator for estimating survival functions.
   + Log-Rank Test to compare survival between subgroups.
   + Cox Proportional Hazards Model to assess covariate effects on survival.
   + Validation of proportional hazards assumption.

4. Visualization

   + Survival and hazard plots using matplotlib and lifelines.
   + Forest plots for hazard ratios.
   + Interpretation of risk factors.

<img width="846" height="547" alt="image" src="https://github.com/user-attachments/assets/f7e8e34f-d556-41e4-9c25-4ef0c7d81168" />

## 🧠 Key Findings

+ Age, serum creatinine, and ejection fraction significantly influence survival.
+ Patients with low ejection fraction and high serum creatinine have higher mortality risk.
+ Cox model confirms that increasing age and renal dysfunction are strong predictors of death among heart failure patients.

## 🧰 Tools and Libraries

+ Language: Python

+ Main Libraries:

     - pandas, numpy – data manipulation
     - lifelines – survival analysis
     - matplotlib, seaborn – visualization
     - scikit-learn – model validation and preprocessing

## 📊 Results Summary
| Predictor         | Hazard Ratio (HR) | Interpretation                                   |
| ----------------- | ----------------- | ------------------------------------------------ |
| Age               | HR > 1            | Higher age increases death risk                  |
| Ejection Fraction | HR < 1            | Higher EF is protective                          |
| Serum Creatinine  | HR > 1            | Renal dysfunction increases risk                 |
| Anaemia           | HR > 1            | Slightly higher risk, but not always significant |

## 🧾 Conclusion

This study demonstrates how survival analysis methods can be applied to clinical datasets to extract meaningful insights about disease progression and patient prognosis. The results align with existing medical literature, confirming that older age, reduced ejection fraction, and elevated serum creatinine are associated with poorer outcomes in heart failure patients.

The analysis highlights the importance of early detection and clinical monitoring of high-risk individuals and showcases the utility of statistical tools in real-world healthcare decision-making.

## 📚 References

+ UCI Machine Learning Repository: Heart Failure Clinical Records Dataset
+ Kleinbaum, D. G., & Klein, M. (2012). Survival Analysis: A Self-Learning Text.
+ Python lifelines Documentation: https://lifelines.readthedocs.io/

## 👩‍🎓 Author

Chandrima Hazra
MSc in Statistics | Data Analyst | Biostatistics Enthusiast
📍 Bangalore, India
📧 chandrima.hazra2003@gmail.com
