# 🔐 Détection d'Intrusion Réseau Basée sur l'Intelligence Artificielle

> Projet académique — IA for Intrusion Detection | 2024/2025

## 👥 Équipe
| Nom | 
|-----|
| Aymen Gharbi |
| Safa Marzouk |
| Salma Maraoui |

---

## 📊 Dataset — TII-SSRC-23

| Caractéristique | Valeur |
|----------------|--------|
| Source | Technology Innovation Institute (SSRC) |
| Année | 2023 |
| Lignes totales | 8 656 767 |
| Après nettoyage | 7 252 154 |
| Features utilisées | 79 |
| Classes | 32 (6 bénignes + 26 attaques) |

## 🔗 Dataset

Le dataset TII-SSRC-23 est disponible sur Kaggle :

👉 [TII-SSRC-23 sur Kaggle](https://www.kaggle.com/datasets/daniaherzalla/tii-ssrc-23)

> ⚠️ Le dataset fait ~5 GB — à télécharger directement depuis Kaggle

---

## 🗂️ Structure du projet
```
├── IDS.ipynb                       # Notebook principal
├── IDS_IA_Presentation.pptx        # Présentation PowerPoint
├── benign_vs_malicious.png         # Graphique bénin vs malveillant
├── camembert_benin_malveillant.png # Proportion bénin vs malveillant
├── distribution_categories.png     # Distribution par catégorie
├── subtype_distribution.png        # Distribution par sous-type
├── comparaison_modeles.png         # Comparaison RF vs XGBoost
├── precision_recall.png            # Precision vs Recall par classe
├── top10_features.png              # Top 10 features importantes
└── courbe_apprentissage.png        # Courbe d'apprentissage
```

---

## ⚙️ Pipeline

### 1. Préprocessing
- Suppression des colonnes inutiles (Flow ID, IP, Port, Timestamp)
- Suppression des doublons : 8.6M → 7.25M lignes
- Encodage LabelEncoder (32 classes → 0 à 31)
- Normalisation StandardScaler + OneHotEncoder
- Train/Test Split stratifié (80% / 20%)

### 2. Modèles entraînés

#### 🌲 Random Forest
```python
RandomForestClassifier(n_estimators=100, random_state=42, n_jobs=-1)
```

#### ⚡ XGBoost
```python
XGBClassifier(n_estimators=300, max_depth=6, learning_rate=0.1,
              subsample=0.8, colsample_bytree=0.8, tree_method='hist')
```

---

## 📈 Résultats

| Modèle | Accuracy | F1 Macro | Durée |
|--------|----------|----------|-------|
| 🌲 Random Forest | **99.73%** | **93.30%** | ~22 min |
| ⚡ XGBoost | **99.79%** | **90.18%** | ~60 min |

> 🏆 **Random Forest** est le meilleur modèle global (F1 Macro 93.30%)

---

## 📊 Visualisations

### Distribution Bénin vs Malveillant
![Bénin vs Malveillant](camembert_benin_malveillant.png)

### Distribution des attaques par catégorie
![Distribution catégories](distribution_categories.png)

### Comparaison Random Forest vs XGBoost
![Comparaison](comparaison_modeles.png)

### Top 10 Features importantes
![Top 10 Features](top10_features.png)

### Courbe d'apprentissage
![Courbe apprentissage](courbe_apprentissage.png)

---

## 🚀 Comment utiliser

### 1. Télécharger le dataset
👉 [TII-SSRC-23 sur Kaggle](https://www.kaggle.com/datasets/daniaherzalla/tii-ssrc-23)

Placer le fichier `data.csv` dans un dossier `csv/`

### 2. Installer les dépendances
```bash
pip install pandas numpy scikit-learn matplotlib seaborn xgboost joblib
```

### 3. Lancer le notebook
```bash
jupyter notebook IDS.ipynb
```

---

## 🛠️ Technologies utilisées

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0-red)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-yellow)