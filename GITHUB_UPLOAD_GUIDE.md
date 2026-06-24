# GitHub Pe Upload Kaise Kare — Step by Step

## Step 1: GitHub pe new repository banao
1. github.com pe jao → Login karo
2. Top-right "+" button → "New repository"
3. Name: `cancer-gene-expression`
4. Description: `Cancer vs Normal tissue classification using ML on gene expression data`
5. Public select karo
6. README add mat karo (already hai hamare paas)
7. "Create repository" click karo

## Step 2: Apne computer pe terminal kholo
```bash
# Project folder mein jao
cd cancer-gene-expression

# Git initialize karo
git init

# Saari files add karo
git add .

# First commit karo
git commit -m "Initial commit: Cancer gene expression ML analysis"

# GitHub se connect karo (apna username daal)
git remote add origin https://github.com/TERA_USERNAME/cancer-gene-expression.git

# Upload karo
git branch -M main
git push -u origin main
```

## Step 3: Repository ko attractive banao
1. Repository page pe jao
2. ⚙️ Settings → Topics mein add karo:
   - `bioinformatics`
   - `machine-learning`
   - `cancer-research`
   - `gene-expression`
   - `python`
   - `scikit-learn`

## Step 4: Notebook run karke figures generate karo
```bash
pip install -r requirements.txt
python src/analysis.py
# figures/ folder mein saari images aa jayengi

# Ab figures bhi GitHub pe push karo
git add figures/
git commit -m "Add generated analysis figures"
git push
```

## Tera Resume mein likho:
"Developed ML pipeline to classify cancer vs normal tissue from gene expression profiles; 
achieved 97% accuracy and AUC-ROC of 0.997 using Random Forest and SVM on 569 patient samples."
