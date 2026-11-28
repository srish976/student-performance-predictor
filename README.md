# Student Performance Predictor

Predicts students' final maths grade (G3, out of 20) from earlier grades and lifestyle/background factors.

Full analysis: see `student_performance.ipynb` in this repository.

## Dataset

UCI Student Performance dataset (student-mat.csv): 395 students, 33 columns, no missing values. Credit: Cortez & Silva (2008), UCI Machine Learning Repository.

## Approach

1. Explored the data: grade distribution and correlations with G3.
2. Found 38 students with a final grade of 0, all with 0 recorded absences, which suggests they may have left the course.
3. Compared Linear Regression, Decision Tree and Random Forest, with and without the zero-grade students.
4. Checked reliability with 5-fold cross-validation.

## Results

| Model | Single split R2 | 5-fold mean R2 |
|---|---|---|
| Linear Regression | 0.780 | 0.808 |
| Decision Tree | 0.794 | 0.706 |
| Random Forest | 0.856 | 0.837 |

Using lifestyle features only (no earlier grades), R2 was just 0.11.

## Charts

![Predicted vs actual](predicted_vs_actual.png)

![Feature importance](feature_importance.png)

## Key findings

- Earlier grades (especially G2) are by far the strongest predictors.
- Lifestyle factors alone explain little (R2 about 0.11).
- Random Forest was best overall; a single Decision Tree was unstable.
- The model struggles with students who score 0 in the final.

## Limitations

- Small dataset (395 students).
- Predictions rely heavily on G1/G2, so they say little about early intervention.
- Zero-grade students are hard to predict.

## What I learned

## What I learned

- Checking the data before modelling matters. 38 students had a final grade of 0 and 0 recorded absences, which confused the models, so I compared results with and without them.
- Earlier grades (G1 and G2) predicted the final grade much better than lifestyle factors alone: R2 was about 0.78 to 0.86 with them and only 0.11 without.
- A single train/test split can be misleading. The Decision Tree scored 0.794 on one split but only 0.706 under 5-fold cross-validation.
- Random Forest scored higher than Linear Regression when the zero-grade students were included.
- Next, I want to try encoding the text columns (such as school and internet access) and test how the model performs without G1 and G2.
## Tech

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Google Colab
