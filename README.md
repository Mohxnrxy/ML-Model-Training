# Machine Learning Model Training

A notebook comparing two supervised learning workflows on built-in scikit-learn datasets.

| Task | Dataset | Estimator | Evaluation |
| --- | --- | --- | --- |
| Regression | Diabetes | LinearRegression | RMSE, R² |
| Classification | Iris | LogisticRegression (max_iter=1000) | Accuracy, classification report |

Both experiments use an 80/20 train-test split with random_state=42. The notebook plots actual versus predicted regression targets and a scatter plot of Iris features colored by true class.

## Run locally

```bash
pip install jupyter pandas numpy matplotlib scikit-learn
jupyter notebook ML_Model_Training.ipynb
```

Run all cells to reproduce the metrics. The included dataset.csv is not required by this notebook, which loads its datasets directly from scikit-learn.

## Interpretation

The regression and classification metrics describe different tasks and should not be compared numerically as a ranking. Results use a single held-out split, not cross-validation. This is an educational experiment rather than a deployed prediction service.
