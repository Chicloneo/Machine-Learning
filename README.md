# Machine Learning

Study of machine learning methods, implemented with [scikit-learn](https://scikit-learn.org/). The repository is organized into projects that introduce model development, preprocessing, and evaluation.

[![Scikit-learn](https://img.shields.io/badge/-scikit--learn-%23F7931E?logo=scikit-learn&logoColor=white)](#)

## Projects

### 1. [Introduction](./1-Introduction/Introduction/)

Supervised learning workflows, including feature and target selection, data leakage, data splitting, and cross-validation.

Key scikit-learn methods: `train_test_split`, `cross_val_score`, and `DecisionTreeClassifier`.

### 2. [Linear Regression](./2-Linear%20Regression/Linear-Regression/)

Covers simple and multiple linear regression for house-price prediction, including ordinary least squares (OLS), train/test evaluation, and regression metrics.

Key scikit-learn methods: `LinearRegression`, `train_test_split`, `mean_absolute_error`, `mean_squared_error`, and `r2_score`.

### 3. [KNN, Decision Trees, and Random Forests](./3-KNN,%20Decision%20Trees,%20Random%20Forest/Trees/)

Applies regression models to apartment-rent prediction. Covers __numerical__ and __categorical__ preprocessing, pipelines, and hyperparameter search.

Key scikit-learn methods: `KNeighborsRegressor`, `DecisionTreeRegressor`, `RandomForestRegressor`, `ColumnTransformer`, `Pipeline`, `StandardScaler`, `OneHotEncoder` and `OrdinalEncoder`.

### 4. [Logistic Regression](./4-Logistic%20Regression/Logistic-Regression/)

Introduces binary logistic regression, probability estimation, gradient descent, and the relationship between model scores and classification decisions.

Key scikit-learn methods: `LogisticRegression`, `train_test_split`, and `StandardScaler`.

### 5. [Classification Metrics](./5-Classification%20metrics/Metrics/)

Covers binary classification evaluation and the link from model probabilities to decisions. Includes bank-marketing and credit-card-default case studies.

Key topics: the confusion matrix, precision, recall, F1 score, ROC and precision-recall curves, probability thresholds, and cross-validation.

### 6. [Dimensionality Reduction](./6-Dimensionality%20Reduction/Dimensionality-Reduction/)

Studies unsupervised dimensionality reduction on a handwritten-digit document-processing example.

### 7. [Time Series](./7-Time%20Series/Time-Series/)

Introduces time-series forecasting through a simulated monthly-demand case study. Covers lagged observations, ARIMA, forecast evaluation, and forecasting the next 12 months.

### 8. [Summary](./8-Summary/Summary/)

Consolidates the main supervised-learning workflow with scikit-learn: problem setup, data splitting, cross-validation, preprocessing, model fitting, tuning, and evaluation.

### [Hands-On](./Hands-On/Hands-On/)

Exercises following _Hands-On Machine Learning with Scikit-Learn, Keras and TensorFlow_ by Aurélien Géron.

### [Proofs](./Proofs/)

Author-written mathematical proofs and notes on ordinary least squares, convexity, sigmoid classification, and extrema of real functions.
