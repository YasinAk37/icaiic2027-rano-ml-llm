# Machine Learning Model Specifications (20 Classifiers)

This document lists all 20 conventional machine learning classifiers configured in our study, along with their libraries, feature scaling, class-balancing strategies, and key hyperparameters. A structured tabular version is available in [`ml_models.csv`](./ml_models.csv).

No trained weights, predictions, or evaluation metrics are included in this repository.

## Baseline Reference

All machine learning classifiers were compared against a **persistence baseline**, which assumes that the binary RANO progression label at the next recorded follow-up remains unchanged from the immediately preceding visit:

$$\hat{y}_t = y_{t-1}$$

## Leakage Prevention & Reproducibility

- **In-fold fitting:** All feature scalers (`StandardScaler`, `RobustScaler`) and dynamic class-balancing weights (`scale_pos_weight` for XGBoost, computed as `N_neg / N_pos`) were fitted strictly on the training partition within each split.
- **Random seeds:** Every stochastic model was evaluated with five fixed random seeds: `299`, `42`, `101`, `2026`, and `777`.
- **ML model used in the ML-assisted LLM setting:** Model **16 — AdaBoost (Decision Stumps)** supplied the predicted class, PD probability, and 2.5th–97.5th percentile variability interval across the five runs to the ML-assisted LLM prompts.

## Model Inventory

| ID | Model Name | Family | Library | Scaling | Class Balancing | Key Hyperparameters |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | Logistic Regression (L2) | Linear | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=0.5`, `penalty='l2'`, `max_iter=1000` |
| 02 | Logistic Regression (L1 - Lasso) | Linear | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=0.4`, `penalty='l1'`, `solver='liblinear'`, `max_iter=1000` |
| 03 | Logistic Regression (ElasticNet) | Linear | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=0.5`, `penalty='elasticnet'`, `solver='saga'`, `l1_ratio=0.5`, `max_iter=1500` |
| 04 | Calibrated Ridge Classifier | Linear | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `RidgeClassifier(alpha=2.0)`, `CalibratedClassifierCV(cv=3)` |
| 05 | SVM (Linear Kernel) | Kernel (SVM) | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=0.3`, `kernel='linear'`, `probability=True` |
| 06 | SVM (RBF Kernel) | Kernel (SVM) | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=1.0`, `kernel='rbf'`, `gamma='scale'`, `probability=True` |
| 07 | SVM (Polynomial Kernel) | Kernel (SVM) | scikit-learn | `StandardScaler` | `class_weight='balanced'` | `C=0.8`, `kernel='poly'`, `degree=2`, `probability=True` |
| 08 | Gaussian Naive Bayes (Amato Baseline) | Probabilistic | scikit-learn | `StandardScaler` | None | `var_smoothing=1e-2` |
| 09 | k-NN (k=7, Distance Weighted) | Instance-based | scikit-learn | `StandardScaler` | None | `n_neighbors=7`, `weights='distance'`, `metric='minkowski'`, `p=2` |
| 10 | Linear Discriminant Analysis (LDA) | Linear / Discriminant | scikit-learn | `StandardScaler` | None | `solver='lsqr'`, `shrinkage='auto'` |
| 11 | Decision Tree (Pruned CART) | Tree-based | scikit-learn | None | `class_weight='balanced'` | `max_depth=4`, `min_samples_leaf=8` |
| 12 | Random Forest (Balanced) | Ensemble (Bagging) | scikit-learn | None | `class_weight='balanced'` | `n_estimators=300`, `max_depth=5`, `min_samples_leaf=3` |
| 13 | Random Forest (Balanced Subsample) | Ensemble (Bagging) | scikit-learn | None | `class_weight='balanced_subsample'` | `n_estimators=300`, `max_depth=6`, `min_samples_leaf=2` |
| 14 | Extra Trees (Extremely Randomized) | Ensemble (Bagging) | scikit-learn | None | `class_weight='balanced'` | `n_estimators=300`, `max_depth=5`, `min_samples_leaf=2` |
| 15 | Bagging Classifier (Subspace) | Ensemble (Bagging) | scikit-learn | None | Base tree `class_weight='balanced'` | `DecisionTreeClassifier(max_depth=5)`, `n_estimators=150`, `max_samples=0.8`, `max_features=0.8` |
| 16 | AdaBoost (Decision Stumps) | Ensemble (Boosting) | scikit-learn | None | Base tree `class_weight='balanced'` | `DecisionTreeClassifier(max_depth=2)`, `n_estimators=100`, `learning_rate=0.05` |
| 17 | XGBoost Classifier | Ensemble (Boosting) | XGBoost | None | `scale_pos_weight=N_neg/N_pos` (in-fold) | `n_estimators=150`, `max_depth=3`, `learning_rate=0.04`, `subsample=0.8`, `colsample_bytree=0.8`, `eval_metric='logloss'` |
| 18 | LightGBM Classifier | Ensemble (Boosting) | LightGBM | None | `class_weight='balanced'` | `n_estimators=150`, `max_depth=4`, `num_leaves=12`, `learning_rate=0.04`, `subsample=0.8`, `colsample_bytree=0.8` |
| 19 | Neural Network (MLP 64x32) | Neural Network | scikit-learn | `RobustScaler` | None | `hidden_layer_sizes=(64, 32)`, `activation='relu'`, `alpha=0.5`, `learning_rate_init=0.003`, `early_stopping=True`, `max_iter=500` |
| 20 | Soft Voting Ensemble (ET + LogReg + RF) | Ensemble (Voting) | scikit-learn | `StandardScaler` (LogReg only) | Per-estimator balanced weights | `voting='soft'`, `weights=[0.40, 0.35, 0.25]`; ET(300, `max_depth=5`, `min_samples_leaf=2`), LogReg(`C=0.5`, `max_iter=1000`), RF(300, `max_depth=5`, `min_samples_leaf=2`, `balanced_subsample`) |
