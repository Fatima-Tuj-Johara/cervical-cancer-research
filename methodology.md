# Methodology: Cervical Cancer Risk Classification

## 1. Overview & Objective
This project builds a supervised machine learning pipeline to predict cervical cancer risk indicators from patient demographic, behavioral, and medical history records (`cervical.csv`). The objective is to identify high-risk patients using clinical screening targets—specifically **Biopsy**, **Hinselmann**, **Schiller**, and **Citology**—while addressing severe class imbalance inherent in medical screening datasets.

---

## 2. Dataset Description
* **Source:** Cervical Cancer (Risk Factors) Dataset (originally collected at Hospital Universitario de Caracas, Venezuela).
* **Dimensions:** 838 patient records across 35 features (after removing initial missing-value rows and index artifacts).
* **Feature Categories:**
  * **Demographics & Lifestyle:** `Age`, `Number_of_sexual_partners`, `First_sexual_intercourse`, `Num_of_pregnancies`, `Smokes`, `Smokes_years`, `Smokes_packs_year`.
  * **Contraceptive & STD History:** `Hormonal_Contraceptives`, `Hormonal_Contraceptives_years`, `IUD`, `IUD_years`, `STDs`, `STDs_number`, specific STD indicators (e.g., HPV, HIV, Syphilis, Hepatitis B), and `STDs_Time_since_first_diagnosis` / `last_diagnosis`.
  * **Diagnostic & Target Variables:** `Dx_Cancer`, `Dx_CIN`, `Dx_HPV`, `Dx`, along with the four primary screening targets: `Hinselmann`, `Schiller`, `Citology`, and `Biopsy`.

---

## 3. Data Preprocessing & Cleaning
1. **Artifact Removal:** Dropped non-informative index columns (`Unnamed: 0`) generated during CSV export.
2. **Feature Separation:** Partitioned variables into continuous numerical features and binary/categorical indicator features (`x_features_categorical`) to apply appropriate scaling and encoding strategies.
3. **Missing Value & Type Handling:** Ensured all numeric and categorical columns were cast to consistent numerical types (`int`/`float`) prior to modeling.
4. **Train-Test Split:** Split the dataset into training and testing subsets using stratified sampling to preserve the minority class ratio in the unseen evaluation set.

---

## 4. Handling Class Imbalance
Medical screening datasets exhibit heavy skew toward negative (healthy) cases:
* **Technique:** Applied **SMOTE (Synthetic Minority Over-sampling Technique)** strictly on the training set after the train-test split to prevent data leakage.
* **Purpose:** Generates synthetic minority-class examples in feature space so classifiers learn decision boundaries for positive cancer risk cases rather than defaulting to the majority class.

---

## 5. Feature Selection & Dimensionality Reduction
* **Recursive Feature Elimination (RFE):** Used RFE with a tree-based estimator to iteratively rank features by importance and prune redundant or low-signal clinical variables.
* **Goal:** Reduce overfitting, improve model interpretability for clinical risk factors, and streamline training efficiency.

---

## 6. Model Development & Training
Multiple supervised classification algorithms were trained and compared to evaluate linear, distance-based, probabilistic, and ensemble performance:
1. **Baseline & Linear Models:** Logistic Regression, Support Vector Machines (SVM), K-Nearest Neighbors (KNN), Naive Bayes.
2. **Tree-Based & Ensemble Models:** Decision Tree Classifier, Random Forest Classifier, Gradient Boosting Classifier, AdaBoost / Extra Trees.
3. **Hyperparameter Tuning:** Optimized key model parameters (e.g., tree depth, number of estimators, regularization strength) using cross-validation on the training fold.

---

## 7. Evaluation Strategy
Because false negatives carry high clinical risk in cancer screening, accuracy alone is insufficient. Models were evaluated using:
* **Confusion Matrix:** Tracking True Positives (TP), False Positives (FP), True Negatives (TN), and False Negatives (FN).
* **Recall (Sensitivity):** Primary clinical metric to maximize detection of actual positive cases.
* **Precision & F1-Score:** Balancing false alarm rates against sensitivity.
* **ROC-AUC Score:** Measuring threshold-independent discriminatory power across positive and negative classes.

---

## 8. Reproducibility & Environment
* **Language:** Python 3.x
* **Core Libraries:** `pandas`, `numpy`, `scikit-learn`, `imbalanced-learn` (`SMOTE`), `matplotlib`, `seaborn`
* **Workflow:** Exploratory Data Analysis (EDA) $\rightarrow$ Train/Test Split $\rightarrow$ SMOTE Resampling $\rightarrow$ RFE Feature Selection $\rightarrow$ Model Training & Cross-Validation $\rightarrow$ Test Set Evaluation.
