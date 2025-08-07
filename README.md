# 🔍 Hyperparameter Tuning for Churn Prediction

## 📌 Project Overview

Proyek ini bertujuan untuk meningkatkan **akurasi prediksi churn pelanggan** dengan menerapkan teknik **Hyperparameter Tuning** pada beberapa model klasifikasi. Prediksi churn sangat penting bagi perusahaan untuk mempertahankan pelanggan dan mengurangi biaya akuisisi.

## 🧾 Dataset

Dataset berisi informasi terkait pelanggan, termasuk:

- Informasi demografis dan perilaku pelanggan
- Label target: **Churn** (1 = churn, 0 = tidak churn)

## 🧪 Metodologi

1. **Exploratory Data Analysis (EDA)** *(opsional dalam notebook ini)*

2. **Preprocessing**:
   - Menangani data imbalance dengan **SMOTE (Synthetic Minority Oversampling Technique)**
   - Feature scaling (jika diperlukan)
   - Pembagian data menjadi **fitur (X)** dan **target (y)**

3. **Modeling & Tuning**:
   Model yang diuji:
   - **Random Forest**
   - **Logistic Regression**
   - **XGBoost**
   - **LightGBM**

   Proses tuning:
   - Menggunakan **GridSearchCV** dengan 5-fold **Stratified K-Fold Cross Validation**
   - Parameter yang diuji untuk tiap model berbeda (misalnya: `n_estimators`, `max_depth`, `C`, `learning_rate`, dll.)

4. **Evaluation**:
   - Metrik evaluasi:
     - **Accuracy**
     - **Precision, Recall, F1-score**
     - **Confusion Matrix**

   - Menampilkan hasil performa sebelum dan sesudah tuning

## ⚙️ Tools & Libraries

- `scikit-learn` (Pipeline, SMOTE, GridSearchCV, metrics)
- `xgboost`, `lightgbm`
- `pandas`, `numpy`
- `matplotlib`, `seaborn`

## 📈 Hasil & Insight

- **Hyperparameter tuning** meningkatkan akurasi dan f1-score dibanding default setting.
- Model dengan performa terbaik setelah tuning dapat diidentifikasi berdasarkan metrik seperti recall atau f1-score (tergantung prioritas bisnis).
- **SMOTE** berhasil mengatasi ketidakseimbangan data, menghasilkan model yang lebih sensitif terhadap kelas minoritas (churn).
