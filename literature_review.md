# Literature Review: Cervical Cancer Risk Factors & Screening Prediction

### 1. Transfer Learning with Partial Observability Applied to Cervical Cancer Screening
* **Author(s) & Year:** Kelwin Fernandes, Jaime S. Cardoso, & Jessica C. Fernandes (2017)
* **Source Link:** https://www.semanticscholar.org/paper/Transfer-Learning-with-Partial-Observability-to-Fernandes-Cardoso/1c02438ba4dfa775399ba414508e9cd335b69012
* **Summary:** This paper introduces a transfer learning framework designed to predict individual cervical cancer risk and subjective image quality across different screening modalities when patient records are only partially observed. To handle missing clinical attributes and limited data across modalities, the authors propose a regularization strategy that encourages source and target models to share consistent feature coefficient signs. This approach directly informs our project by demonstrating how missing values in patient risk-factor records can be systematically modeled rather than discarded.
---

## 2. Evaluating Cervical Cancer Risk Using Machine Learning
* **Author(s) & Year:** Tugba Muhlise Okyay, Ibrahim Yilmaz, & Macit Koldas (2025)
* **Source Link:** https://hasekidergisi.com/article/10.4274/haseki.galenos.2025.35220
* **Summary:** This study evaluates multiple machine learning classifiers on the UCI cervical cancer risk factors dataset to improve early risk prediction from demographic, behavioral, and clinical records. To address severe class imbalance between healthy and diseased patients, the authors applied SMOTE before training models such as Random Forest, LightGBM, and XGBoost. While ensemble methods achieved up to 97% accuracy and ROC-AUC, cancer recall was lower at 0.80, underscoring that class-imbalance handling and recall-focused evaluation are critical to avoid missed diagnoses.

---

## 3. A Model for Predicting Cervical Cancer Using Machine Learning Algorithms
* **Author(s) & Year:** Naif Al Mudawi & Abdulwahab Alazeb (2022)
* **Source Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC9185380/
* **Summary:** This study proposes a machine learning pipeline to predict cervical cancer using the 858-patient UCI risk factors dataset alongside a 132-person awareness survey focused on HPV. The authors preprocessed the data by removing missing values and outliers and applying Principal Component Analysis (PCA) for dimensionality reduction before evaluating eight classifiers, including Random Forest, Decision Tree, Gradient Boosting, SVM, and XGBoost. Tree-based and boosting ensembles achieved the highest classification performance, demonstrating how dimensionality reduction and ensemble learning improve predictive accuracy on clinical risk records.

