# 🧬 Cancer Gene Expression Analysis & ML Classification

> Classifying malignant vs. normal tissue using gene expression profiles and machine learning — achieving **96%+ accuracy** with AUC-ROC of **0.997**

---

## 📌 Overview

This project applies machine learning to **gene expression data** to distinguish cancerous tissue from normal tissue. It mirrors real-world bioinformatics workflows used in cancer research — from raw data preprocessing and dimensionality reduction (PCA) to multi-model ML benchmarking and biological feature interpretation.

**Dataset:** Breast Cancer Wisconsin (UCI Repository via `sklearn`)  
**Samples:** 569 patient records | **Features:** 30 gene-level measurements  
**Classes:** Malignant (212) vs. Normal/Benign (357)

---

## 🎯 Key Results

| Model | CV Accuracy | Test Accuracy | AUC-ROC |
|---|---|---|---|
| **Random Forest** | **97.19%** | **96.49%** | **0.9965** |
| Gradient Boosting | 96.66% | 96.49% | 0.9972 |
| SVM (RBF kernel) | 97.01% | 97.37% | 0.9970 |
| Logistic Regression | 95.78% | 97.37% | 0.9979 |

> ✅ Best performing model: **SVM / Logistic Regression** with AUC-ROC ≈ **0.997**

---

## 🔬 Biological Significance

The top predictive features identified by Random Forest align with known cancer biomarkers:
- **Worst concave points** — reflects nuclear irregularity in malignant cells
- **Mean concave points** — associated with membrane deformation in tumors
- **Worst perimeter / radius** — larger nuclei are hallmarks of cancer progression

PCA shows clear **linear separability** between cancer and normal samples in just 2 principal components — indicating strong gene expression signal.

---

## 📊 Visualizations

| Figure | Description |
|---|---|
| `01_dataset_overview.png` | Class distribution + feature KDE plots |
| `02_correlation_heatmap.png` | Pearson correlation across all 30 gene features |
| `03_pca_analysis.png` | PCA scatter (PC1 vs PC2) + scree plot |
| `04_model_performance.png` | ROC curves (all models) + confusion matrix |
| `05_feature_importance.png` | Top 15 features by Random Forest importance |

---

## 🗂️ Project Structure

```
cancer-gene-expression/
│
├── notebooks/
│   └── cancer_gene_expression_analysis.ipynb   # Full analysis notebook
│
├── src/
│   └── analysis.py                              # Standalone Python script
│
├── figures/                                     # Generated plots
├── results/
│   └── model_comparison.csv                     # Model metrics summary
│
├── requirements.txt
└── README.md
```

---

## ⚙️ How to Run

### Option 1 — Jupyter Notebook (Recommended)
```bash
git clone https://github.com/yourusername/cancer-gene-expression.git
cd cancer-gene-expression

pip install -r requirements.txt
jupyter notebook notebooks/cancer_gene_expression_analysis.ipynb
```

### Option 2 — Python Script
```bash
pip install -r requirements.txt
python src/analysis.py
```

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10 |
| ML | scikit-learn (RF, GBM, SVM, LR) |
| Data | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Dimensionality Reduction | PCA (sklearn) |
| Evaluation | 5-fold Stratified CV, ROC-AUC |

---

## 📚 Methods

1. **Data Loading** — Breast Cancer Wisconsin dataset (real clinical measurements)
2. **Preprocessing** — StandardScaler normalization for zero-mean, unit-variance
3. **EDA** — Class distribution, KDE plots, Pearson correlation heatmap
4. **PCA** — 10-component analysis; visualized PC1 vs PC2 separation
5. **Model Training** — 4 ML algorithms with 5-fold stratified cross-validation
6. **Evaluation** — Accuracy, AUC-ROC, confusion matrix, classification report
7. **Feature Importance** — Random Forest Gini importance + biological interpretation

---

## 👤 Author

**Mayank Vaishnav**  
M.Sc. Bioinformatics — Graphic Era University, Dehradun  
📧 Mayankva8619@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/your-profile)

---

## 📄 License

MIT License — feel free to use and adapt with attribution.
