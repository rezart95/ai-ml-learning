# Machine learning with Python

| Folder | Contents |
|---|---|
| [`fundamentals/`](fundamentals/) | Regression, logistic regression, KNN, decision and regression trees, bagging, random forest, gradient boosting, LightGBM, bias and variance, cross-validation, GridSearchCV, confusion matrices, ROC curves, scaling, encoding, imputation, pipelines and column transformers |
| [`advanced/`](advanced/) | Neural networks in Keras (regression, binary and multiclass classification), forward and backward propagation, activation functions, dropout, early stopping, CNN, RNN, k-means, hierarchical clustering, DBSCAN, clustering metrics, PCA, feature engineering for dates and strings |
| [`projects/`](projects/) | End-to-end projects: drug classification, employee attrition (with a presentation), credit card fraud detection, SQLAlchemy with SQLite |
| [`datasets/`](datasets/) | The CSV files the notebooks use |

Some notebooks still load data from absolute paths on the machine they were written on. Point `read_csv` at `../datasets/<file>.csv` to run them. The fraud detection dataset (`creditcard.csv`) is not included because of its size; it is the Kaggle "Credit Card Fraud Detection" dataset.

Requirements: Python 3, Jupyter, numpy, pandas, scikit-learn, lightgbm, keras/tensorflow, matplotlib, seaborn.
