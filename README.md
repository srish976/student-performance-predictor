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

- (Write 2-3 sentences in your own words, for example what surprised you in the data.)

## Tech

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Google Colab
