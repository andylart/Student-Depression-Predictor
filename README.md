# Student Depression Predictor 🧠

A machine learning model that predicts depression risk in students 
based on lifestyle and stress indicators — built as a proof-of-concept 
for early mental health detection among youth.

## Project Overview
This project uses XGBoost to classify depression risk in students using 
behavioural and contextual features. It is part of a broader initiative 
to develop culturally adapted mental health screening tools for Ghanaian youth.

## Dataset
- **Source:** Student Mental Health Dataset (Kaggle)
- **Size:** ~27,000 students
- **Target variable:** Depression (1 = Depressed, 0 = Not Depressed)

## Key Findings
- **Academic Pressure** is the strongest predictor of depression (~49% feature importance)
- **Financial Stress** is the second most important factor (~19%)
- **Dietary Habits, Age, and Work/Study Hours** also contribute meaningfully
- Suicidal Ideation was excluded intentionally — it is a symptom, not an early indicator

## Model Performance
| Model | Accuracy | Depression Recall |
|---|---|---|
| Random Forest | 82% | 86% |
| XGBoost | 78% | 79% |

> XGBoost was selected as the final model for its more balanced 
> performance across both classes without relying on suicidal ideation.

## Features Used
- Academic Pressure
- Financial Stress
- Work/Study Hours
- Study Satisfaction
- Dietary Habits
- Sleep Duration
- Age
- Family History of Mental Illness
- Degree (Class 12)

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn, XGBoost
- Matplotlib, Seaborn
- Jupyter Notebook

## Next Steps
- Collect locally relevant data from Ghanaian youth
- Adapt features to reflect Ghanaian cultural and socioeconomic context
- Build a lightweight screening interface for NGO field use

## Author
**Andrew Lartey**  
Co-founder, Grow With Grit   
[GitHub](https://github.com/andylart)
